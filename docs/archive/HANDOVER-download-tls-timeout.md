# 交接：下载层改造（https 不校验服务器证书 + 停滞超时 + 事件语义）

> **✅ 本档任务已于 2026-10-18 全部完成并实测通过**（第 6 节验收表 1–9 步全 ✅，第 10 步未做）。
> 后续调研任务另见 **[HANDOVER-stall-cancel-research.md](HANDOVER-stall-cancel-research.md)** ——
> 把实现中偏离原设计的两处（响应体停滞超时、net461 取消异常归一）拿去和成熟开源项目对照。
> 本档保留作为「现状事实 + 实测台账」的参考，尤其第 2 节与第 7 节的坑仍然有效。

> 创建：2026-10-18。上一会话结束时**未写任何代码**，本文档是开工的唯一依据。
> 配套阅读：`docs/active/plan.md`（全局待办）、`docs/active/findings.md`（审计证据）、
> `docs/LOGGING.md`（改日志相关前）。

---

## 0. 一句话目标

**让 https 能正常下载到文件** —— 两条下载通道（`HttpClient` / `WebClient`）都不再校验服务器
证书，与取版本信息通道口径一致。顺带修掉同一批文件里的下载停滞挂死问题。

> **2026-10-18 用户已定，范围大幅缩小**：原话「这个我也不太懂，我就是想从 https 能正常下载到
> 文件即可」。⇒ **不做任何证书配置项**，不做指纹 pin，不做 mTLS。
> 本文档早先设计的 `ServerCertFile` / `ServerCertThumbprints` / `ServerCertValidator`
> 一套**全部作废**，第 3 节已按新范围重写。

> **2026-10-18 第 6 节第 1 步已实测完成，且推翻本文一处核心假设**：
> 2.1 / 2.3 / 2.4 三条**全部复现成立**；但 **3.3.1 整块作废** ——
> `HttpWebRequest` 与 `ServicePoint` 在 net461 上**都没有** `SecurityProtocol` 属性（反射 dump 确认，
> 照原文写直接 CS1061）。用户已确认客户宿主都 ≥4.6 / 现代 .NET，实测这种宿主默认就带 TLS 1.2，
> ⇒ **TLS 协议版本这块一行代码都不写**。详见 3.3.1 与「实测台账」。
> 探针留在 `_probe/`（net10.0）与 `_probe461/`（net461），验收阶段复用，**收尾要删**。

---

## 1. 开工前要确认的事（1.1、1.2 均已定，无待决项）

### 1.1 「加载证书」指哪种 —— **已定：都不是，不做证书配置**

用户 2026-10-18 答复：「这个我也不太懂，我就是想从 https 能正常下载到文件即可。」

⇒ 需求收敛成一句话：**服务端证书是什么样子都别拦住下载。**
不需要 `ServerCertFile`、不需要指纹 pin、不需要 mTLS、不需要任何新配置项。

**为什么这样不降低安全性（跟用户讲清这点，别当安全隐患报）**：
版本信息通道（`UpdateContextExtensions.cs:29`、`:77`）**早就** `=> true` 完全不校验。
能中间人攻击下载通道的人，同样能改版本 JSON —— 他既能换成恶意包，也能同时换上恶意包的合法
`Hash`。所以给下载通道加校验**挡不住任何人**，只会挡住「用自签证书的 https 服务器」这种合法用法。
真正的信任根仍然是包/清单签名（本次不做，见第 9 节）。

**若将来真要收紧**：方向是「自签 + SHA-256 指纹 pin」（不需要 CA、不需要域名、不需要装根证书），
届时再引入配置项。现在不做。

### 1.2 停滞超时的默认值 —— **已定：30s，且不做总时长上限**

用户 2026-10-18 选定：
- **停滞超时 30s**，配置项 `DownloadStallTimeoutMs`，`0` = 关闭；
- **不做总时长上限**（慢链路下大包会被误杀）。

落点：`UpdateContext.DownloadStallTimeoutMs`（消费者唯一能碰到的地方 —— `FileDownloader`
由 `DownloadMiddleware` 内部 new，消费者从不构造它，只挂在 `FileDownloader` 上等于设不了）
+ `FileDownloader.DownloadStallTimeoutMs`，由 `DownloadMiddleware` 从 context 复制过去。
形状照 `UpdateContext.UpgradName` 那种「普通属性 + 默认值」。

---

## 2. 现状事实（先读这张表，否则会改错地方）

### 2.1 证书校验现状是**不对称**的 —— 这是本次需求的真正痛点

| 通道 | 位置 | 有没有回调 | 实际行为 |
|------|------|-----------|---------|
| 取版本信息（OSS） | `UpdateContextExtensions.cs:27-30` | `ServerCertificateCustomValidationCallback = (a,b,c,d) => true` | **完全不校验** |
| 取版本信息（WebApi） | `UpdateContextExtensions.cs:75-78` | 同上 | **完全不校验** |
| 取版本信息（net461 分支） | `UpdateContextExtensions.cs:41`、`:92` 的 `WebClient` | **无** | 走系统默认 → **校验** |
| **下载升级包**（net6/8/10） | `Common/Download/HttpClientDownloader.cs:32` `new HttpClient()` | **无** | 走系统默认 → **校验** |
| **下载升级包**（net461） | `Common/Download/WebClientDownloader.cs:27` `new WebClient()` | **无** | 走系统默认 → **校验** |

**推论（重要）**：用自签证书的 https 服务器，今天会**取版本信息成功、下载失败**
（`The SSL connection could not be established`），升级卡死在下载步。
所以「未配置证书则不校验」不是放松安全性，是**修掉这个断链**。跟用户讲清楚这点。

> ✅ **2.1 已实测，表格成立**（2026-10-18，`_probe` / `_probe461`，自签 `CN=localhost` 证书、
> 链不可验证、内存 `SslStream` 服务端）：
> - net10.0 同一个自签 https 服务：组件取版本信息 `GetVersionInfoFromOss` **成功**（拿到 9.9.9），
>   组件下载包 `FileDownloader.DownloadFileAsync` **失败**
>   `HttpRequestException → AuthenticationException: ... UntrustedRoot`。
> - net461：组件 `FileDownloader` 同样**失败**
>   `WebException: 未能为 SSL/TLS 安全通道建立信任关系 → AuthenticationException: 远程证书无效`。
> - 对照组：裸 `HttpClient`（默认校验）失败、加 `=> true` 成功 ⇒ 差异确实只在证书回调。
>
> 顺带一个探针坑：自签证书喂 `SslStream` 服务端时**不能用 `X509KeyStorageFlags.EphemeralKeySet`**，
> Windows SChannel 报 `platform does not support ephemeral keys`；导出 PFX 再用
> `X509CertificateLoader.LoadPkcs12(..., Exportable)` 载入才行。

### 2.2 既有 TLS 决策（不要推翻）

- `=> true` 这个宽松默认是**用户明确决定**，不是疏漏（见长期记忆 `project-tls-default`）。
  理由：实际部署就是 `http://`、常常只有 IP，用户不接受为此引入证书管理。
- 已落地的「打警告」：`UpdateContextExtensions.cs:116 WarnIfInsecureTransport`，
  挂在 **URL scheme** 上而非回调里（回调在 `http://` 下永不执行，挂那里等于永远不响）。
  只在取版本信息时调用，**下载包时不调用** —— 本次要不要补，见 3.4。
- 真正的信任根是**包/清单签名**，本次不做，别在文档里把它说成已解决。

### 2.3 下载停滞会永久挂死（**已实测**）

探针：`TcpListener` 构造响应 `Content-Length: 1000`，发 300 字节后不发也不关连接，停滞 120s。

```
[服务端] 已发 300/1000 字节，开始停滞 120s（不发也不关）
[下载]  120.0s 结束：HttpIOException
        The response ended prematurely, with at least 700 additional bytes expected.
进度事件 1 次，最大 progress = 30
落盘：已清理
```

结束于 **120.0s**（= 服务端关连接的时刻），**不是 `HttpClient.Timeout` 默认的 100s**。
⇒ `HttpCompletionOption.ResponseHeadersRead` 下 **`Timeout` 不覆盖响应体读取**。
对端只要不关连接（半死进程、静默丢包的防火墙），下载就永远挂着：不报错、不超时、主程序不启动。

顺带确认的正确行为：半包被 `TryDeletePartial` 清掉了，进度停在 30 没超 100。

> ✅ **2026-10-18 重测，且做了区分性设计**：上一轮的停滞时长（120s）虽然 > 100s，但本轮用
> **115s** 重跑，结果仍是下载在 **115.0s** 结束（= 服务端关连接的时刻），**不是 100s**。
> ⇒ 「`Timeout` 不覆盖响应体」不是巧合，**已确认**。半包照旧被清掉、进度停在 30。

### 2.4 net461 失败时 `OnDownloadException` 双触发（**已实测确认**）

`WebClientDownloader.cs`：`:37` 在 `DownloadFileCompleted` 里 invoke 一次，
`DownloadFileTaskAsync` 抛出的异常又在 `:53` 的 catch 里 invoke 一次。
消费者弹错误框会弹两遍。`HttpClientDownloader` 无此问题（它只在 catch 里 invoke）。

> ✅ 2026-10-18 实测：net461 下让下载失败（自签 https），事件计数器打出
> **`OnDownloadException=2  OnDownloadCompleted=0`** —— 双触发成立，不是推测。

### 2.5 已收口、**不要重复处理**的下载层问题

D-1 失败不再被吞（`DownloadMiddleware.cs:34-44`）、D-2 签名 URL 的 query 文件名
（`DownloadMiddleware.cs:51 ResolvePackageName`）、D-4 半包清理、缓冲区 64KB。
D-3「实发超过 `Content-Length`」**已判为需求不成立并关闭**，别重提（理由见 `plan.md`）。

---

## 3. 设计（已按新范围收敛：**零配置项**）

### 3.1 行为矩阵（两条下载通道 + 两条取版本信息通道，四个 TFM 全部一致）

| URL scheme | 行为 | 日志 |
|---|---|---|
| `http` | 无 TLS 概念，照常下载 | Warning（沿用 `WarnIfInsecureTransport` 现有措辞） |
| `https` | **不校验服务器证书，必须正常下载到文件** | Warning：下载已禁用证书校验、可被伪造 |

本质是把取版本信息通道**已有**的 `=> true` 语义补到两条下载通道上。
**证书这块不新增配置项、不新增文件。**（停滞超时要新增一个 `DownloadStallTimeoutMs`，
且必须碰 `UpdateContext` 才设得了 —— 见 1.2 与 4.3，别把这句当覆盖它。）

### 3.2 net6/8/10（`HttpClientDownloader.cs:32`）

```csharp
new HttpClient(new HttpClientHandler
{
    ServerCertificateCustomValidationCallback = (a, b, c, d) => true
})
```

与 `UpdateContextExtensions.cs:27-30` 同形，照抄即可。注意 `HttpClientHandler` 要 `using` 掉。

### 3.3 net461（`WebClientDownloader.cs:27`）—— 这就是「派生 WebClient」的理由

**绝对不能用 `ServicePointManager.ServerCertificateValidationCallback`** —— 那是**进程级全局**，
会污染宿主进程和其他组件，与本组件「对宿主无侵略性」的既有原则冲突（同 `Trace.AutoFlush` 那次）。

正确做法：派生一个 `WebClient`，覆写 `GetWebRequest(Uri)`，在**实例级**设回调：

```csharp
class UpgradeWebClient : WebClient
{
    protected override WebRequest GetWebRequest(Uri address)
    {
        if (base.GetWebRequest(address) is HttpWebRequest req)
        {
            req.ServerCertificateValidationCallback = delegate { return true; }; // 实例级，.NET 4.5+
            req.Timeout = ...; req.ReadWriteTimeout = ...;                       // 见第 4 节
        }
        return req;
    }
}
```

`HttpWebRequest.ServerCertificateValidationCallback`（实例属性，非静态）在 .NET Framework 4.5+ 存在，
本项目最低 4.6.1。

> ✅ **侵略性已实测排除**（`_probe461`，同进程顺序跑，每个测试换新端口拿新 ServicePoint）：
> - N2 裸 `HttpWebRequest` + 实例级回调 → **成功**
> - N3 紧接着、同进程、不设回调 → **仍失败**（`未能为 SSL/TLS 安全通道建立信任关系`）
> - 全程 `ServicePointManager.ServerCertificateValidationCallback` 始终 **`null`**
> - N8 派生 `WebClient` 覆写 `GetWebRequest`：`base.GetWebRequest()` 返回的确实是
>   `HttpWebRequest`，设上回调后自签 https 下载 **成功、200000 字节、SHA256 一致**，
>   跑完全程全局回调仍 `null`
>
> ⇒ **3.3 的派生 `UpgradeWebClient` 设计成立，可以放心写。**

同一份 `UpgradeWebClient` 也用在 `UpdateContextExtensions.cs:41`、`:92` 两处 net461 取版本信息上，
让四个通道真正统一。

### 3.3.1 ~~net461 还要设 TLS 协议版本~~ —— **整块作废，一行都不写**

**本节原文的核心假设是错的。** 原文写「`HttpWebRequest` 有实例级 `SecurityProtocol` 属性，
直接设在派生类里」，照抄直接 **CS1061** —— net461 上 `HttpWebRequest` 和 `ServicePoint`
**都没有** `SecurityProtocol` 属性。反射 dump（`_probe461`，DeclaredOnly 实例属性）：

```
HttpWebRequest 自有实例级 Protocol/Cert 属性: ClientCertificates, ProtocolVersion, ServerCertificateValidationCallback
ServicePoint   自有实例级 Protocol/Cert 属性: ProtocolVersion(只读), Certificate(只读), ClientCertificate(只读)
WebRequest     自有实例级 Protocol/Cert 属性: 无
```

⇒ **net461 上不存在任何实例级 TLS 协议开关。** 原兜底表的三档里，第 1 档（`req.SecurityProtocol`）
不存在；第 2 档（`WebRequestHandler`）同样没有协议属性，只有证书回调是实例级的；
只剩第 3 档全局 `ServicePointManager.SecurityProtocol` —— 也就是「污染宿主 vs 下不动」二选一。

**但用户已确认客户宿主都 ≥4.6 / 现代 .NET，实测这条路根本不用走**：

| 实测 | 结果 |
|---|---|
| net461 进程默认 `ServicePointManager.SecurityProtocol` | `Tls, Tls11, Tls12, Tls13`（**含 TLS 1.2**） |
| N4：默认协议 + 什么都不设，打「只接受 TLS 1.2」的服务端 | **成功** |
| N5：把进程默认压成 `Ssl3 \| Tls`（模拟 target ≤4.5.2 的宿主） | **握手失败**（`调用 SSPI 失败` / `远程方已关闭传输流`）——问题真实存在，但只在 ≤4.5.2 宿主 |
| N6：同 N5 + 试设实例级协议 | **救不回来**，属性不存在 |

⇒ **≥4.6 宿主默认就带 TLS 1.2，本包不需要任何 TLS 协议代码。**
若将来真有 ≤4.5.2 的客户报「https 下不动」，唯一出路是全局
`ServicePointManager.SecurityProtocol`（只在 https 时设、`try/finally` 还原、防并发互踩），
**那是破坏「对宿主无侵略性」原则的决定，必须重新问用户**，别照本节旧文写。

> 原文关于 `AttnSoft.HttpHelper` 的调研结论保留一句备查：它用
> `ServicePointManager.SecurityProtocol = Ssl3|Tls|0x300|0xC00` **全局**设
> （`HttpHelper1.9.cs:309-340` 的 `SetCer()`），因为全局一定生效，代价是污染宿主。
> 那是它做的取舍，不是它写错了 —— 也正因为 net461 没有实例级开关，它别无选择。

**现代目标（net6/8/10）从来不用管**：`HttpClient` 走系统 SChannel 默认，强加密默认启用。

#### 原文判断正确的部分（别一起丢掉）

默认 TLS 版本**由宿主应用的 target framework 决定，不是组件的 net461** —— 这个判断是对的，
N5/N6 正是它的体现。仓库内宿主（`WinFormUpdate` v4.6.1、`ConsoleUpdate` net10.0、
`Examples`/`Test` net6/net8）也都 ≥4.6。错的是「所以能用实例级修」这半步。

### 3.4 警告

今天 `WarnIfInsecureTransport` 只在取版本信息时调用。补到下载通道时**别重复刷屏**
（一次升级会打两条几乎相同的 Warning）。建议：取版本信息处保持原样，下载处只在 `https` 时
打一条更具体的（「下载已禁用证书校验」）。措辞定了同步进 `docs/LOGGING.md`。

---

## 4. 停滞超时（与 TLS 同一批文件，一起做）

### 4.1 net6/8/10（`HttpClientDownloader`）

`HttpClient.Timeout` 覆盖不到响应体（2.3 已实测），必须自己上 token：

```csharp
using var stall = new CancellationTokenSource(TimeSpan.FromMilliseconds(stallMs));
...
await contentStream.ReadAsync(buffer.AsMemory(), stall.Token);
// 每收到数据就 Reset 计时器（CancellationTokenSource 不能 Reset，
// 用 linked CTS + 每次 Read 前重建，或手写 Stopwatch 判定后 cancel）
```

实现细节自己定，**验收标准只有一个**：把 2.3 那个探针的服务端停滞时间改成 10 分钟，
下载必须在停滞 30s 后失败并清理半包，而不是等 10 分钟。

### 4.2 net461 —— **`ReadWriteTimeout` 实测不成立，已改用进度看门狗**

原设想在 `GetWebRequest` 里设 `HttpWebRequest.ReadWriteTimeout`。**实测否决**：
服务端停滞 60s 不关连接、`ReadWriteTimeout` 设 8s，下载仍**等满 60.0s** 才结束。
⇒ 它约束不了 `WebClient` 内部的异步读。

「派生类里自己包一层带超时的 Stream」这条也走不通 —— `WebClient` 不透出响应流，
要包得连 `WebResponse` 一起包一层（`GetWebResponse` 覆写 + 全量转发），代价太大。

**实际做法**：`FileDownloader` 里挂一个 `Timer` 看门狗，每次 `DownloadProgressChanged`
重新上弦，到点就 `CancelAsync()`；用 `stalled` 标记区分「停滞」与「消费者主动取消」，
前者换算成 `TimeoutException`。下载**一开始就上一次弦**，否则「连上就一句话不说」的服务端照样挂死。
实测：8s 配置 → 8.0s 报 `TimeoutException`，半包已清理。

⚠️ 顺带一个实测到的坑：net461 上 `CancelAsync()` 撞出来的异常类型**不稳定**，
同一份代码三次跑出 `TaskCanceledException` / `WebException(RequestCanceled)` /
`WebException(在 WebClient 请求期间发生异常)` 三种。按 `WebExceptionStatus` 归一不可靠，
最终改成「只要 `ct.IsCancellationRequested` 就统一换算成 `OperationCanceledException`」，
与 net6+ 通道对齐。

### 4.3 配置项 —— **已定**

`public int DownloadStallTimeoutMs { get; set; } = 30_000;`（`0` = 关闭），**不做总时长上限**。
落点见 1.2：`UpdateContext` + `FileDownloader` 各一个，`DownloadMiddleware` 负责复制。

---

## 5. 同一批文件里的另外两件事

### 5.1 `OnDownloadException` 双触发（2.4）—— **已定：按方案 A 修**

用户 2026-10-18 选定 **A**：`DownloadFileCompleted` 里只在成功时 invoke `OnDownloadCompleted`，
失败（含取消）全部交给 catch 通知。与 `HttpClientDownloader` 现有形状一致，两条通道统一。

⚠️ 这是 **public 事件语义的破坏性变更**，必须写进 4.0.0 发布说明（`PackageReleaseNotes` + README）：
net461 下失败时 `OnDownloadException` 由 2 次变 1 次；`e.Cancelled` 分支原来在事件里发
`OperationCanceledException`，改由 catch 发（异常类型可能不同，消费者若按类型分支要提醒）。

### 5.2 ✅ 已加 `ConfigureAwait(false)` + 入口 `Task.Run`（2026-10-18，**推翻本节旧说法**）

**旧说法作废**。原文写「不加 `ConfigureAwait(false)` 是事实上的特性，WinForms 消费者可以在
`OnDownloadProgressChanged` 里直接碰 UI 控件」——去查了实际代码，**没有任何消费者依赖这条隐式契约**：
随包示例 `WinFormUpdate/FmUpdate.cs:154-161`、`Examples/WinAppClient/FmUpdate.cs:143`
和库自带的 `AttnSoft.AutoUpdate/UI/WinForm/FmUpdate.cs:147-150` **全都带 `InvokeRequired` 保护**；
`Test/WinAppClient/Form1.cs` 与 `ConsoleUpdate` 的回调只 `Console.WriteLine`。

**现状态**（用户定的目标：库全程异步、不阻塞宿主线程）：
核心库 29 处 `await` 全部加 `.ConfigureAwait(false)`；`UpdateApp.StartUpdateAsync` 用 `Task.Run`
把整条管道交棒线程池。两者都要——`ConfigureAwait(false)` 管「库内部任何 await 不主动要求回宿主上下文」
（不管从哪个入口进来都成立，含 `FmUpdate.ShowUpdateInfo` 那条绕过 `StartUpdateAsync` 直接
`next.Invoke` 进管道的路）；`Task.Run` 管「宿主线程连第一个 await 之前那一段都不跑」。

**破坏性变更，必须进 4.0.0 发布说明**：`OnDownloadProgressChanged` / `OnDownloadCompleted` /
`OnDownloadException` / `OnUpdateException` 今后在**线程池线程**触发，消费者须自行
`InvokeRequired` / `Invoke` 归位。

实测（探针里装一个冒充 UI 线程的 `SynchronizationContext`，数它被 `Post` 几次）：

| 场景 | Post 次数 |
|---|---|
| net10 下载 | 0 |
| net461 直接 await | **12** ← `WebClient` 内部 `AsyncOperation` 自己投递，`ConfigureAwait(false)` 管不到 |
| net461 经 `Task.Run` | 0 |

⇒ 这就是为什么 net461 **必须**有 `Task.Run`，光加 `ConfigureAwait(false)` 不够。

### 5.3 `CancellationToken`

`DownloadFileAsync(string url, string filePath)` 加可选参数
`CancellationToken ct = default` —— 源码兼容，不破坏现有调用。与 4.1 的 stall token 用
`CreateLinkedTokenSource` 合并。

---

## 6. 实施顺序与验收（每步都要实测，不接受「编译通过就算好」）

| # | 步骤 | 验收 |
|---|------|------|
| 1 | ✅ **已完成**（2026-10-18）复现 2.1 的不对称与 2.3 的挂死 | 三条全部复现，另把 2.4 也实测了。证据在 2.1/2.3/2.4 的 ✅ 块。**顺带推翻 3.3.1** |
| 2 | ✅ `HttpClientDownloader` 加 `HttpClientHandler` + `=> true` | A4 **成功**：200000 字节、SHA256 一致、`Completed=1 Exception=0`。B1/B2 用**过期 + 域名不匹配**的证书也成功。对照组 A1（裸 `HttpClient`）仍失败 `UntrustedRoot` |
| 3 | ✅ 派生 `UpgradeWebClient` 接 net461 下载 | M1 **成功**（200000 字节、SHA256 一致、`Completed=1 Exception=0`）；M3：组件跑过后裸 `HttpWebRequest` **仍失败**，全局回调全程 `null` |
| 4 | ✅ 两处 net461 取版本信息也换用 `UpgradeWebClient` | 四个通道对自签 https 全部成功 |
| ~~4b~~ | ~~net461 设实例级 `req.SecurityProtocol`~~ | **作废** —— 该属性在 net461 不存在（3.3.1）。改验「net461 对只接受 TLS 1.2 的服务端**不设任何东西就能下载成功**」：✅ M1 在 TLS1.2-only 服务端成功 |
| 5 | ✅ 警告补到下载通道（不重复刷屏） | 探针挂 Trace 监听器数过：https 下 4 条（取版本信息 2 + 下载 2），下载那条措辞与取版本信息那条不同义（包可替换 vs 证书可伪造） |
| 6 | ✅ 停滞超时（两个 TFM） | net10：默认 30s → **30.0s** 报 `TimeoutException`；配 5000 → 5.1s。net461：配 8000 → **8.0s**（`ReadWriteTimeout` 不成立，改看门狗，见 4.2）。两边半包都清理 |
| 7 | ✅ 事件语义（方案 A） | M2 打 404：`OnDownloadException=1  OnDownloadCompleted=0`（改前实测 =2） |
| 8 | ✅ 回归 | 核心库 4 TFM Rebuild **135 警告 0 错误**（=基线）；sln **11 警告 0 错误**；两份 `Upgrade.exe` 已重新生成并覆盖，嵌入后哈希与构建产物一致 |
| 9 | ✅ 文档 | `PROJECT_ANALYSIS.md` 3.8 下载层重写（含行号）+ 3.3.4；`LOGGING.md` 新增「传输安全警告」；README v4.0.0 更新日志 + 4.6.1 注意事项加 target ≥4.6 那条；csproj `PackageReleaseNotes` |
| 10 | ⏳ **未做** | 删 `_probe/` 与 `_probe461/`；**git commit**（至今零提交，见第 9 节） |

**第 8 步的「重新生成嵌入 exe」不能漏** —— 上一轮就差点让修复停在源码层，
消费者拿到的还是旧 exe。

---

## 7. 已知坑（本项目踩过或已确认的）

1. **`AttnSoft.Upgrade.csproj` 的 `<Compile Include>` Link 列表**（`:29-45`）：
   新增文件若被 Link 列表里的文件引用，**必须同步加 Link**，否则 Upgrade.exe 编译失败。
   好消息：两个下载器和 `UpdateContextExtensions` **都不在** Link 列表里，
   本包又不新增文件，所以**不需要动 Link 列表**。若中途改主意要抽公共文件，回来重看这条。
2. **`#if !HAS_MEL` 不要改成 `#if NETFRAMEWORK`** —— 实测会 CS0266，TFM 常量区分不了项目。
3. **目录跳过两条都是设计**，别当 bug 顺手改：完整路径匹配（「`_skipDirectorys` 高于安装路径」）、
   `GetAllFiles` 仅第一层。
4. **`Path.GetExtension(".patch")` 返回 `".patch"` 不是空串** —— 直觉会错，涉及就实测。
5. **探针目录删不掉**：`rm -rf` 报 `Device or resource busy` → 先 `dotnet build-server shutdown`，
   目录空了再 `rmdir`。
6. **`sed` 改源文件做实验会还原失败**，要改就整体重写。

---

## 8. 环境与命令

```bash
# 核心库 / 解决方案（.NET Framework 项目是 SDK 风格，dotnet build 可用）
dotnet build AttnSoft.AutoUpdate -t:Rebuild
dotnet build AttnSoft.AutoUpdate.sln

# 重新生成嵌入的两份 Upgrade.exe
export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/Installer"
dotnet publish AttnSoft.Upgrade -c Release -r win-x64 -f net10.0
#   → AttnSoft.Upgrade/bin/Release/net10.0/win-x64/publish/Upgrade.exe  覆盖 Upgrade/AOT/Upgrade.exe
dotnet build AttnSoft.Upgrade -c Release -f net461
#   → AttnSoft.Upgrade/bin/Release/net461/Upgrade.exe                   覆盖 Upgrade/Framework/Upgrade.exe
#   同目录的 Newtonsoft.Json.dll 不要嵌入
```

基线：核心库 Rebuild **135 警告 0 错误**，Upgrade **92 警告 0 错误**（2026-10-18 实测值）。

**探针已就位**（2026-10-18 建的，**收尾要删**，别混进提交）：

```bash
# net10.0 探针：自签 https 服务（内存 SslStream，无需管理员/证书存储）+ 停滞探针
dotnet build _probe/_probe.csproj -v q --nologo
dotnet run --project _probe/_probe.csproj --no-build              # 四条通道对自签 https
dotnet run --project _probe/_probe.csproj --no-build -- stall 115 # 停滞探针（>100s 才有区分力）
dotnet run --project _probe/_probe.csproj --no-build -- cert _probe/probe.pfx  # 导出 PFX 给 net461 用

# net461 探针：证书回调外泄检查 + TLS 协议默认值 + 事件双触发计数
dotnet build _probe461/_probe461.csproj -v q --nologo
./_probe461/bin/Debug/net461/probe461.exe "E:/APP/AttnSoft/AttnSoft.AutoUpdate/_probe/probe.pfx"
```

两个探针都是 `ProjectReference` 核心库的临时目录，**不在 `.sln` 里**，所以
`dotnet build AttnSoft.AutoUpdate.sln` 不会带上它们。删的时候 `bin/obj` 若删不掉，
先 `dotnet build-server shutdown`（见第 7 节坑 5）。

net461 探针要直接跑 `bin/Debug/net461/probe461.exe`（机器上的 .NET Framework 4.8.1 能跑 4.6.1 产物），
`dotnet run` 对 net461 不可靠。

---

## 9. 挂账（本次不做，但别丢）

- `upgrade-reliability-overhaul`：`Dirty:98-99` 同名错配（损坏级，三道兜底全失效）、
  `Rollback:213` 未剥 `.patch` 导致回滚整体失效（**未实测**）。分析在 `findings.md` 九个小节。
- `review-p0-2` 空 `Hash` 即拒（破坏性，等用户定口径）
- `review-p0-6` `HandleDeleteList` 哈希提到循环外（纯性能）
- `delete-hash-case` 删除清单哈希大小写不一致（新发现）
- `skipdir-backup-leaf`（实测无危害，倾向不动）
- **git commit**：至今零提交。本轮又加了 `_probe/`、`_probe461/` 两个临时探针目录（**提交前要删**，
  或至少确认不进 `.sln`），以及 `docs/active/` 三件套本身
- **≤4.5.2 宿主的 https 下载**：本轮按「客户宿主都 ≥4.6」决定不处理，README 已写明限制。
  若真有此类客户报障，唯一出路是全局 `ServicePointManager.SecurityProtocol`（污染宿主），
  **必须重新问用户**
- **包/清单签名**：真正的信任根，仍未做。证书校验放开后这条更不能再当成「已解决」
