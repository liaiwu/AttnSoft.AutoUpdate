# 交接：取版本信息改走下载通道 + 代码审查修掉的三处

> 创建：2026-10-19。本档记的是**这一天**做的事：先对 `git` 之后的全部改动做多维审查，
> 修掉其中三处；再把「取版本信息」从独立的 `WebClient`/`HttpClient` 代码，改成与下载升级包
> 同一套通道实现（路 B）。**收尾时踩到一个真实回归并已修好，但有两处断言/文档未跟上——见第 5 节。**
>
> 与既有的 [HANDOVER-download-tls-timeout.md](HANDOVER-download-tls-timeout.md)、
> [HANDOVER-async-host-thread.md](HANDOVER-async-host-thread.md) 并列，互不覆盖。

---

## 0. 用户原话与推进过程

审查阶段（用户一句话发起）：

> 「代码审查下git之后的变更」

逐条批准修复：

> 「好,按方案B 改吧」 —— 下载层三个消费者回调单独包 try/catch
> 「1,处理下吧」 —— `OnDownloadException` 也收进 `NotifyDownloadException`
> 「方案A」 —— `UpdateLog.Write` 包 try/catch，兜底走 Trace

重构阶段（用户逐步收紧方向，**每一步都推翻了我的建议**）：

> 「取版本理论上也是下载个文件.为什么不能和下载包共用下载逻辑?」
> 「B吧,不要焦急,按部就班一点一点改」
> 「DownloadStallTimeoutMs 我们设置的这个20s 是下载的总时长吗?」
> 「我们去测量总时长干啥?有个DownloadStallTimeoutMs 控制不就行了?」
> —— ⇒ **不新增 `VersionInfoTimeoutMs`，复用 `DownloadStallTimeoutMs`**
> 「A」 —— 取版本信息失败不再自己 catch（**这条后来被证明是错的，见第 4 节**）

收尾（用户报障）：

> 「上述修改有问题,无法下载到版本信息」
> 「仍然不行,不是走的WebApi」
> 「.net461下调用GetVersionInfoFromOss」
> 「没有写日志」 / 「Console 也没有输出」
> 「你自己测」
> —— 最后用户贴出宿主代码（`AttnSoft.WinStart`）与 config，据此确诊

---

## 1. 用户宿主的关键上下文（下个会话必须知道）

宿主是 **`AttnSoft.WinStart`**（基于 ICSharpCode SharpDevelop，**net461**），不在本仓库里。它的取版本信息写法是：

```csharp
context.OnGetUpdateVersionInfo = async (context) =>
{
    string jsonname = string.IsNullOrEmpty(appkey) ? "version.json" : $"{appkey}.json";
    context.UpdateUrl = "http://update.attnsoft.com/WinStart/" + jsonname;
    var verInfos = await UpdateContextExtensions.GetVersionInfoFromOss(context);
    if (verInfos != null) { /* 有更新则 return */ }
    // ↓ 兜底：config 里的 UpdateUrl
    string updateUrl = ConfigurationManager.AppSettings["UpdateUrl"];
    if (!string.IsNullOrEmpty(updateUrl)) { context.UpdateUrl = updateUrl; verInfos = await GetVersionInfoFromOss(context); }
    return verInfos;
};
```

- **第一个 URL 实测就是 404**（`curl http://update.attnsoft.com/WinStart/version.json` → 404），这是**预期路径**。
- 兜底 URL：`<add key="UpdateUrl" value="http://<内网更新服务>/HtOtcVersion.json"/>`（内网，我这边不可达）。
- ⇒ **宿主依赖「取版本信息失败返回 `null`（不抛）」来做两级 URL 兜底。** 这是硬契约，别再动。
- 他的 `OnUpdateException` handler 是**注释掉的** → 任何异常都会静默消失，症状就是「什么都没发生」。

---

## 2. 已完成并实测通过的改动

### 2.1 代码审查修掉的三处（均已验证）

| # | 问题 | 改法 | 位置 |
|---|---|---|---|
| 1 | 消费者回调抛异常被当成下载失败 → **删掉已下载完整的包** + 中止升级 | 三个消费者回调（进度/完成/异常）各自包 try/catch，失败只记 `UpdateLog.Warning` | `HttpClientDownloader.cs`、`WebClientDownloader.cs` |
| 2 | `OnDownloadException` 在 catch 里裸调 → 宿主抛异常会掩盖真实下载异常、跳过清理 | 5 处调用点统一走私有方法 `NotifyDownloadException(Exception)`（每文件一份） | 同上两文件 |
| 3 | 自定义 `UpdateLog.Sink` 抛异常会中断升级（库内 38 个调用点，其中 13 个在 catch/finally 内） | `UpdateLog.Write` 包 try/catch，兜底 `System.Diagnostics.Trace.WriteLine($"{CategoryPrefix}日志输出失败（{level}）：…")`，不走 Sink 故不递归 | `Log/UpdateLog.cs:64` |

### 2.2 取版本信息改走下载通道（路 B）

- `FileDownloader` 新增（两个 TFM 各一份）：
  - `GetDataAsync(string url, CancellationToken ct = default) → Task<byte[]>`
  - `PostDataAsync(string url, byte[] body, string contentType, string? acceptHeader = null, CancellationToken ct = default)`
  - net6+ 私有实现 `SendForDataAsync`：`HttpClient` + **默认 `ResponseContentRead`** + `Timeout = DownloadStallTimeoutMs`；超时换算 `TimeoutException("取数据超时：N 毫秒内未完成。")`
  - net461 私有实现 `RunWatchedAsync`：`UpgradeWebClient` + **一次性 `Timer` + `CancelAsync`**；同样归一成 `TimeoutException`，取消归一成 `OperationCanceledException`
  - **两个方法都不 invoke 任何消费者事件**（写死在方法内，不靠「记得用独立实例」）
- `UpdateContextExtensions.cs`：`GetVersionInfoFromOss` / `GetVersionInfoFroWebApi` 的四个分支全部改走上面两个方法，只剩 URL、POST body 和 JSON 反序列化的 `#if` 差异；新增私有 `CreateDownloader(UpdateContext)`（把 `context.DownloadStallTimeoutMs` 传进去）；删掉了不再需要的 `using System.Net` 与 `using System.Net.Http`。
- **没有新增配置项**——超时复用 `UpdateContext.DownloadStallTimeoutMs`（默认 20000，`0` = 关闭）。

### 2.3 文档已改

- `README.md:127-135` 支持框架表：从「.NET Core 2.0、3.1 / .NET 5 to last version」改成实际的 `net461 / net6.0 / net8.0 / net10.0`，并补一句「不在其中的框架安装会报 `NU1202`」。
- `docs/REVIEW_FIX_LIST.md:138` P2-23 → `✅ 已修复（2026-10-19…）`
- `docs/REVIEW_COMPARISON_2026-05_vs_2026-10.md:121` A-1/M-3 → 追加「**2026-10-19 已解决**：`AttnSoft.Upgrade.csproj:5` 现为 `<TargetFrameworks>net461;net10.0</TargetFrameworks>`」

---

## 3. 实测事实（都跑过，别再当推断用）

探针工装见第 6 节。

| 编号 | 事实 | 影响 |
|---|---|---|
| **F1** | net461 `WebClient.DownloadDataTaskAsync` **会触发** `DownloadProgressChanged`（200 KB 分块慢发收到 11 次） | 我原先判断「不触发、必须落盘」是**错的**。net461 取数据不必落盘 |
| **F2** | 停滞的 DataTask 能被一次性 `Timer` + `CancelAsync` 中止：3010 ms 返回 `WebException: 请求已被取消` | net461 取消机制可用 |
| **F3** | net6+ `ResponseHeadersRead` + `ReadAsStringAsync`：设 `Timeout=3s` 仍等满 **20014 ms**，`HttpRequestException: Error while copying content to a stream.` | 旧写法确实不受 `Timeout` 约束 |
| **F4** | 改用默认 `ResponseContentRead`（`GetStringAsync`）+ `Timeout=3s` → **3002 ms** 返回 `TaskCanceledException: …due to the configured HttpClient.Timeout` | net6+ 不必自己挂 per-read 计时 |
| — | `http://update.attnsoft.com/demo/v1/version.json` → 200，取到 3 条；`http://update.attnsoft.com/WinStart/version.json` → **404** | 用户的两级兜底是真实路径 |
| — | 在带 `SynchronizationContext` 的线程上 `.Result`/`.Wait()` 调 `GetVersionInfoFromOss` → **DEADLOCK**；**裸 `WebClient.DownloadDataTaskAsync(...).Result` 同样 DEADLOCK** | BCL 固有（net461 `AsyncOperation` 捕获宿主上下文），**不是本次引入**。`StartUpdateAsync` 包 `Task.Run` 正是为绕开它 |
| — | 「慢但正常」的服务器（25 s 才响应）现在会在 20 s 被判死 → 返回 null → 走宿主兜底 | 新增超时把「慢」变成「失败」；net461 此前**完全没有超时**。停滞/总时长口径都一样，别在这上面纠结 |
| **F10** | net461 复现宿主完整写法（第一个 URL 404 → null → 兜底 URL → 完整管道）：`found=1 errs=0` | 用户报障场景已恢复 |
| **F11** | net461 第一个 URL **挂死**（发完头不吐 body、不关连接），`DownloadStallTimeoutMs=1500` → **1503 ms** 超时 → null → 兜底成功 `found=1 errs=0` | 挂死不再卡住宿主，且能走兜底——**这是改造前做不到的**（net461 无超时会永久挂住） |

---

## 4. 收尾踩到的真实回归（已修，但要看懂为什么）

**方案 A（去掉 net461 的 try/catch、让异常冒泡）是错的**，我当时的假设「没人依赖返回 null 语义」被用户自己的代码推翻。

因果链：第一个 URL 404 → 改动前 net461 `catch` → `return null` → 宿主判空 → 走内网兜底 → 成功；改动后 `EnsureSuccessStatusCode()` 抛 `HttpRequestException` → 无人接 → 冒到 `StartUpdateAsync` → 触发 `OnUpdateException`（宿主 handler 已注释）→ **静默失败，兜底分支根本没执行**。

**最终语义（现在的代码）**：两个 `GetVersionInfo*` 都 `catch` → `UpdateLog.Error("取版本信息失败", ex)` → **`return null`**，且 **catch 里不触发 `OnUpdateException`**。一次同时满足三件事：

1. 宿主的 null 兜底恢复可用；
2. 超时照样生效（`TimeoutException` 被接住 → null → 走兜底）；
3. 之前那个「net461 取版本信息失败触发**两次** `OnUpdateException`」也修掉了——`CheckUpdateMiddleware.cs:26-30` 的 null 分支会触发一次，catch 里不再触发。

**未决的取舍**：`OnUpdateException` 现在拿到的是中间件那句笼统的 `Failed to retrieve version information from server!`，真实异常（404 / 超时）只在日志里。要把真实异常传出去，得挂到 `UpdateContext` 上给中间件用——**多一个字段，用户还没定**。

---

## 5. 待办（按优先级，下个会话从这里接）

1. **`_probe_cb` 场景 7 现在 FAIL**——不是回归，是语义变更的必然结果：端到端停滞场景下 `OnUpdateException` 拿到的是笼统 `Exception`，不再是 `TimeoutException`。断言 `lastErr is TimeoutException` 要改成「恰好 1 次 + 非空」；**或者**按第 4 节那个未决取舍把真实异常挂到 context 传出去（更对，但要用户点头）。
2. ~~**`charset=utf-8` 缺失（我引入的差异，未修）**~~ **已修（2026-10-19 同日第二场，见 [HANDOVER-host-no-update-and-debts.md](HANDOVER-host-no-update-and-debts.md) 第 1 节）**：原 net6+ 用 `new StringContent(postData, Encoding.UTF8, "application/json")` → `Content-Type: application/json; charset=utf-8`；我改成 `ByteArrayContent` + `TryAddWithoutValidation("Content-Type","application/json")` → **没有 charset**。用户走的是 OSS GET 所以没受影响，但 WebApi 方式（`UseWebApi()`）的服务端若按精确 media type 匹配会 415。修法：调用处把 contentType 写成 `"application/json; charset=utf-8"`。
3. **README 更新日志未写**。建议两条：①新增「取版本信息改走与下载升级包同一套通道实现、受 `DownloadStallTimeoutMs` 约束，此前完全没有超时」；②修复「net461 取版本信息失败时 `OnUpdateException` 触发两次 —— 现在恰好一次」。
4. ~~net461 端到端未单独测~~ **已补测（2026-10-19）**：F7 真实服务器完整管道、F10 两级 URL 兜底、F11 挂死→超时→兜底，三个 net461 端到端场景全 PASS。见第 3 节。
5. **代码审查清单剩余项**（都还没动）：
   - ~~**问题 1（最严重）**：随包 WinForms 示例在新线程模型下会崩~~ **已修（2026-10-19 同日第二场，改法是 UI 调度器归位而非加守卫——句柄未创建时 `InvokeRequired` 返回 false，守卫拦不住；见 [HANDOVER-host-no-update-and-debts.md](HANDOVER-host-no-update-and-debts.md) 第 1 节）**：——`Examples/WinAppClient/myUpdateApp.cs:31` 的 `OnFindNewVersion` handler 调 `FmUpdate.ShowUpdateInfo`（`FmUpdate.cs:84`）直接操作控件、无 `InvokeRequired`；而 `UpdateApp.cs:57` 的 `Task.Run` 让事件改在线程池线程触发。README:169 那句「随包示例早已这样做」**不实**，且 `OnFindNewVersion`/`OnBeforeInstall`/`OnUpdateCompleted` 不在破坏性变更的事件清单里。
   - **问题 5**：`FileUpdateLogger.cs:37` 用 `File.AppendAllText`（`FileShare.Read`），与 `Upgrade.exe`（`AttnSoft.Upgrade/Program.cs:41` 固定写 `{安装}\upgrade_logs\upgrade.log`）并发写同一文件时，后开的进程拿 `IOException` 被 `:41` 吞掉 → 升级窗口内的日志静默丢失。
   - **问题 6**：net461 下载看门狗窄竞态（`WebClientDownloader.cs:47` Timer 可能在数据已到达、进度回调尚未 Reset 时触发）。
   - **既有**：`ProcessHelper.cs:29`/`:62` 的 `mainModule.StartsWith(appPath)` 前缀未锚定 → `C:\Program Files\Foo` 会误杀 `C:\Program Files\FooBar\tool.exe`；`UpdateContextExtensions.cs` 的 JSON 手工插值不转义（`AppSecretKey` 含 `"` 或 `\` 就生成畸形 JSON）。
   - `ConsoleUpdate/ConsoleUpdate.csproj:12` 钉 NuGet `AttnSoft.AutoUpdate 3.3.4`、本地 `ProjectReference` 被注释 → 该示例编译的是旧库，本次改动对它完全不生效（**用户报障时如果跑的是它，会得出错误结论**）。
6. **`docs/PROJECT_ANALYSIS.md:853` 仍过时**（写「当前目标为 `net461; net6.0; net6.0-windows; net10.0`」）。用户指示：**等提交后重新分析**（跑 project-analyzer 增量），别手改。

---

## 6. 探针工装（保留、不进版本库）

三个都是未跟踪目录，`.gitignore` 里**没有** `_probe` 条目——靠不 `git add` 保证。

| 目录 | TFM | 覆盖内容 |
|---|---|---|
| `_probe_cb/` | net10 | 场景1 消费者回调抛异常不毁下载；场景2 停滞下载；场景3 自定义 sink 抛异常；场景4/5 = F3/F4 事实核实；场景6 `GetDataAsync`/`PostDataAsync`（GET/POST 回显/停滞/事件不触发）；场景7 端到端停滞（**当前 FAIL，见第 5.1**）；场景8 真实服务器；场景9 慢服务器诊断；场景10 404 → null |
| `_probe_http461/` | net461 | F1 进度事件、F2 CancelAsync 中止停滞 DataTask、F5 取数据方法、F6 真实服务器、F7 完整管道、F8/F9 UI 上下文阻塞死锁对照、**F10 两级 URL 兜底、F11 挂死→超时→兜底** |
| `_probe461/` | net461 | 既有的 TLS/停滞/取消/线程归属探针 |

**跑法**：

```bash
dotnet run --project _probe_cb/_probe_cb.csproj -c Debug
dotnet build _probe_http461/_probe_http461.csproj -c Debug && ./_probe_http461/bin/Debug/net461/probehttp461.exe
"./_probe461/bin/Debug/net461/probe461.exe" "E:/APP/AttnSoft/AttnSoft.AutoUpdate/_probe/probe.pfx"
```

**坑**：
- `probe461.exe` **必须把 PFX 路径当第一个参数传**（密码 `probe`）。漏参数不报「缺参数」，只吐一句「由于 Exception.ToString() 失败，因此无法打印异常字符串」——看着像代码崩了。
- net461 exe 的中文输出在 Git Bash 里是乱码，新探针的关键输出请用 ASCII。
- `_probe461` 的 M2/M3/M4 显示 `[失败]` 是探针 `Try()`「func 抛出即标失败」的机械标记，其真实断言（事件计数恰好 1、落盘已清理、全局证书回调未被污染）都满足；M4 探针自己标注「预期失败」。
- 自建 TCP 服务端两个坑：写完响应立刻关 socket 会让 net461 `WebClient` 在 `SetResponse` 读到 RST（写完 `Sleep(400)` 再关）；`UploadDataTaskAsync` 带 `Expect: 100-continue`，body 在第二个 TCP 段，**必须按 `Content-Length` 读满**。

---

## 7. 这一轮的方法教训（写给下个会话的自己）

1. **别用「大概没人这么用」当设计依据。** 方案 A 就是因为没先问「有没有消费者依赖 `GetVersionInfo*` 返回 null」而引入真实回归。改公开方法的失败语义前，先要一个真实调用点。
2. **用户连续三次把方向往回收，每次都对**：不新增超时属性、不测总时长、共用下载逻辑。他按实际部署约束权衡，我偏向把机制做精细。
3. **报障时先要调用点，别盲测。** 我跑了 6 轮探针都没复现，用户贴出宿主代码后一步就确诊。
