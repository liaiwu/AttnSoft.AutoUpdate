# 调研结论：「下载停滞超时」与「net461 取消异常归一」的成熟设计对照

> 调研日期：2026-10-18。依据 [HANDOVER-stall-cancel-research.md](HANDOVER-stall-cancel-research.md) 第 0 节执行。
> **纯调研，未因调研结论改动任何源码。**（本轮唯一的代码改动是把停滞超时默认值 30000 → 20000，
> 那是用户直接下的指令，与本调研无关，实测结果见第 7 节。）
>
> 行号来源分两档，可信度不同，已逐处标注：
> - **【亲验】** 本人 `gh api .../contents` base64 解码后逐行数得：CKAN、QuickLook、N_m3u8DL-CLI、以及本仓库自身代码。
> - **【代理】** 由子代理解码计数，本人未复核：bezzad、AutoUpdater.NET、NetSparkle、velopack、Onova、Polly、Azure。

---

## 0. 结论速览

| 我们的偏离 | 对照结论 | 一句话 |
|---|---|---|
| **D1 · net6+ 半边**（每次 read 挂 linked CTS + `CancelAfter`） | **与主流一致** | bezzad/Downloader 逐行同构，且它多一层 `Register(stream.Close)` 兜底 |
| **D1 · net461 半边**（进度看门狗 + `CancelAsync`） | **取巧，但前提有误** | 看门狗确实无先例；可「WebClient 不透出响应流」这个前提是**错的**——CKAN 用 `OpenReadAsync` + 覆写 `OnOpenReadCompleted` 就拿到了流 |
| **D1 · 停滞抛 `TimeoutException`** | **与所有人不同，且是好事** |  surveyed 项目无一抛 `TimeoutException`（bezzad 抛 `TaskCanceledException`、Polly 抛 `TimeoutRejectedException`）。我们两条通道都在**类型层面**把「停滞」和「人为取消」分开，比 bezzad 更清楚 |
| **D2 · 按 `ct.IsCancellationRequested` 归一** | **与标准答案同构** | 判据和 dotnet/runtime / Azure SDK 的 `CancellationHelper` 一致；NetSparkle 也这么干 |

**本轮最重要的新发现**：`KSP-CKAN/CKAN`（2681★，2026-10-01 仍在推）是一个**留在 `WebClient` 上、同时解决了停滞和取消**的活样本。它推翻了交接文档 D1 里「`WebClient` 又不透出响应流，包一层 Stream 得连 `WebResponse` 一起包，代价太大」这个前提。详见 2.2。

---

## 1. 横向排序表

star / 推送时间均为 2026-10-18 用 `gh` 实测（`gh search repos --json stargazersCount,pushedAt,isArchived`）。
注意 `gh api repos/...` 返回 snake_case，`gh search --json` 返回 camelCase，混用会得到 `null`。

### 1.1 自动更新类

| 梯队 | 仓库 | ⭐ | 最近推送 | archived | 与本次调研的关系 |
|---|---|---|---|---|---|
| T1 | `ravibpatel/AutoUpdater.NET` | 3537 | 2026-07-28 | 否 | net4x + `WebClient` 的现实对照（**完全不做超时**） |
| T1 | `velopack/velopack` | 2393 | 2026-10-17 | 否 | net472 上改用 `HttpClient` 的对照 |
| T2 | `NetSparkleUpdater/NetSparkle` | 836 | 2026-10-13 | 否 | net462 + `HttpClient` + 取消归一，**D2 主参考** |
| T2 | `GeneralLibrary/GeneralUpdate` | 826 | 2026-10-07 | 否 | 本仓库的上游。用户指示本轮**不读** |
| T2 | `Tyrrrz/Onova` | 565 | 2026-10-09 | 否 | 现代 `HttpClient` 极简实现（响应体无保护） |
| T2 | `WELL-E/AutoUpdater` | 549 | 2026-07-24 | 否 | 未精读 |
| — | `Squirrel/Squirrel.Windows` | 7987 | **2024-07-24** | 否 | **停更 2 年+，未精读**，不作「成熟设计」依据 |

> 交接文档里的 `niansheng666/GeneralUpdate`、`VelopCC/Velop`、`NetSparkle/NetSparkle`、
> `rndusr/AutoUpdater.NET` 全是旧地址（404 或已改名），上表是核实后的现址。

### 1.2 纯下载库 / 超时语义

| 梯队 | 仓库 | ⭐ | 最近推送 | 关系 |
|---|---|---|---|---|
| T0 | `App-vNext/Polly` | 14246 | 2026-10-16 | 超时语义（Optimistic/Pessimistic）参考 |
| **T0** | **`nilaoda/N_m3u8DL-CLI`** | **16150** | **2023-06-03** | 停更。`WebClient` 子类化加超时的实例 |
| **T0** | **`QL-Win/QuickLook`** | **25368** | **2026-10-14** | `WebClientEx`＝`GetWebRequest` 覆写加超时的**标准范式**，活跃 |
| T1 | `bezzad/Downloader` | 1720 | 2026-10-18 | **D1 最对口**：唯一真正给响应体上停滞超时的 |
| **T1** | **`KSP-CKAN/CKAN`** | **2681** | **2026-10-01** | **本轮新发现，D1-net461 与 D2 的最佳样本** |
| T2 | `minio/minio-dotnet` | 683 | 2026-05-04 | 未精读 |
| — | `Azure/azure-sdk-for-net` | 未列入筛选 | — | `CancellationHelper`＝取消归一的标准答案（源自 dotnet/runtime） |

**加粗三项是交接文档候选表里没有的**，由代码搜索（`gh search code 'override WebRequest GetWebRequest'`）捞出。
其中 CKAN 是本次价值最高的样本：它和我们的场景几乎同构（下大文件包 → 校验 → 安装），且**至今仍在 .NET Framework 上用 `WebClient`**。

---

## 2. 逐项目做法

### 2.1 bezzad/Downloader —— D1 的现代 .NET 正解【代理】

`HttpClient` + `ResponseHeadersRead`，所以它面对的是**同一个坑**：`HttpClient.Timeout` 不覆盖响应体
（`src/Downloader/SocketClient.cs:603-608`）。

停滞超时的实现与我们 net6+ 半边**逐行同构**——每轮 `while` 新建 linked CTS + `CancelAfter`，`using` 即弃：

```csharp
// src/Downloader/ChunkDownloader.cs:181-195
while (readSize > 0 && Chunk.CanWrite)
{
    cancelToken.ThrowIfCancellationRequested();
    byte[] buffer = ArrayPool<byte>.Shared.Rent(_configuration.BufferBlockSize);
    try
    {
        using CancellationTokenSource innerCts = CancellationTokenSource.CreateLinkedTokenSource(cancelToken);
        innerToken = innerCts.Token;
        innerCts.CancelAfter(Chunk.Timeout);
        await using (innerToken.Value.Register(stream.Close))
        {
            readSize = await stream.ReadAsync(buffer, innerToken.Value).ConfigureAwait(false);
        }
```

它比我们多一层兜底：`innerToken.Register(stream.Close)`（`:191`）计时到点**直接关流**强制打断 socket 读；
外层还有 `cancelToken.Register(stream.Close)`（`:180`，注释写明 "it doesn't work on .NetFramework"）。

两个超时语义**明确区分**，且文档直言哪个才是护响应体的：

```csharp
// src/Downloader/DownloadConfiguration.cs:180-198
/// ... a per-read deadline, not a connection
/// timeout: it only fires when an individual block read stalls for longer than this. The default
/// is deliberately generous (5 s) ...
public int BlockTimeout { ... } = 5000;

// :200-213
public int HttpClientTimeout { ... } = 100 * 1000;   // 即 HttpClient.Timeout
```

停滞失败的异常（先判用户取消，再判停滞计时器）：

```csharp
// src/Downloader/ChunkDownloader.cs:231-242
catch (ObjectDisposedException exp) // When closing stream manually
{
    cancelToken.ThrowIfCancellationRequested();          // 用户取消优先 → OCE
    if (innerToken?.IsCancellationRequested == true)     // 停滞到点
        throw new TaskCanceledException($"ReadAsync of the chunk {Chunk.Id} stream has been timed out", exp);
    throw;
}
```

**限制**：只 target `net8.0;net9.0;net10.0;net11.0`，**不含 .NET Framework**。是 D1 现代半边的参考，不是 net461 的参考。

### 2.2 KSP-CKAN/CKAN —— 留在 WebClient 上解决两个问题【亲验】

> 这一节是本轮调研最有价值的部分，也是交接文档 D1 前提被推翻的地方。

CKAN 有两个 `WebClient` 子类，分工清楚：

**(a) `Core/Net/RedirectingTimeoutWebClient.cs`——元数据/API 用，只设 `Timeout`**

```csharp
// :28-30
public RedirectingTimeoutWebClient(string userAgent,
                                   int    timeout  = 100000,   // 100s
                                   string mimeType = "")
// :52-58
var request = base.GetWebRequest(address);
if (request is HttpWebRequest hwr)
{
    hwr.AllowAutoRedirect = false;
    hwr.Timeout           = timeout;
}
```

**(b) `Core/Net/ResumingWebClient.cs`——大文件用，停滞 + 取消都管**

关键在**它不走 `DownloadFileAsync`，而走 `OpenReadAsync`**（`:63`、`:74`），于是响应流归它自己管：

```csharp
// Core/Net/ResumingWebClient.cs:146-148, 152
protected override void OnOpenReadCompleted(OpenReadCompletedEventArgs e)
{
    base.OnOpenReadCompleted(e);
    ...
    using (var netStream = e.Result)          // ← 响应流直接到手
```

拿到流之后**直接设流的读超时**（`:173-177`）：

```csharp
// file:// URLs don't support timeouts
if (netStream.CanTimeout)
{
    log.DebugFormat("Default stream read timeout is {0}", netStream.ReadTimeout);
    netStream.ReadTimeout = timeoutMs;        // timeoutMs = 30 * 1000（:239）
}
```

它自己在 `OnOpenReadCompleted` 里做**同步**拷贝（`Core/Extensions/IOExtensions.cs:87` 是 `src.Read(...)`
而非 `ReadAsync`）——**这正是 `ReadTimeout` 能生效的原因**。交接文档实测的是「`ReadWriteTimeout` 不约束
`WebClient` 的**异步**读」，CKAN 压根不让 `WebClient` 参与体读取，绕开了该结论的适用范围。

取消用 `CancellationTokenSource` 桥（`:179` 建、`:191` 清），对外暴露一个非虚的替代方法：

```csharp
// Core/Net/ResumingWebClient.cs:89-104
/// CancelAsync isn't virtual, so we make another function
public void CancelAsyncOverridden()
{
    if (cancelTokenSrc != null)
        cancelTokenSrc?.Cancel();      // 已进入流拷贝 → 走 token
    else
        CancelAsync();                 // 还在连接/响应头阶段 → 退回原生
}
```

异常归一（`:193-203`）——分两类，取消单独报 `cancelled=true`：

```csharp
catch (OperationCanceledException exc)
{
    log.Debug("Cancellation token threw, sending cancel completion");
    OnDownloadFileCompleted(new AsyncCompletedEventArgs(exc, true, e.UserState));   // cancelled = true
    return;
}
catch (Exception exc)
{
    OnDownloadFileCompleted(new AsyncCompletedEventArgs(exc, false, e.UserState));  // cancelled = false
    return;
}
```

**两个容易读错的地方**：

1. `ToStream` 传的 `TimeSpan.FromSeconds(5)`（`:225`）**不是停滞判定**，是进度合成器。
   `IOExtensions.cs:66` 的注释写得很明白："Sometimes a server just freezes and times out, send extra updates if requested"，
   `:76-80` 的 `timer.Elapsed` 只做 `progress.Report(total)`，**不取消**。真正的停滞保护是 `ReadTimeout` + 同步 `Read`。
2. `ReadWriteTimeout` 只在**续传路径**上设（`:109-113`，条件 `bytesToSkip > 0`），不是每次都设。

**CKAN 的短板（对我们有用）**：取消是 `IOExtensions.cs:96` 的 `cancelToken.ThrowIfCancellationRequested()`，
**只在两次 read 之间检查**。若某次 `Read` 正阻塞，取消要等到 `ReadTimeout`（30s）触发才脱身。
我们的看门狗走 `CancelAsync()`，能打断阻塞中的读——**这一点我们比 CKAN 强**。

### 2.3 QL-Win/QuickLook —— `WebClient` 加超时的标准范式【亲验】

25368★、2026-10-14 仍在推。`QuickLook/Controls/WebClientEx.cs` 全文 68 行，就是社区公认的那招：

```csharp
// QuickLook/Controls/WebClientEx.cs:24, 44, 46-53
public class WebClientEx : WebClient
{
    public int Timeout { get; set; }
    protected override WebRequest GetWebRequest(Uri address)
    {
        var request = base.GetWebRequest(address);
        request.Timeout = Timeout;
        return request;
    }
```

三个事实值得记：

- **只设 `request.Timeout`，不设 `ReadWriteTimeout`**（`:50`）。默认 60s（`:35`）。
- 用它的是**同步 `DownloadData`**（`:55-67`），整包进内存。`Timeout` 同样不覆盖响应体——
  25k★ 的活跃项目也没堵停滞这个洞，说明这不是我们多虑，而是普遍没做。
- 静态构造里**全局设 `ServicePointManager.SecurityProtocol = Tls12`**（`:28-32`，`#if NETFRAMEWORK`，
  注释指向 issue #1577）。这正是我们本轮**刻意没做**的污染宿主做法——它印证了那条路确实有人走，
  也印证了它是「全局生效」的。

同类范式（都是 `GetWebRequest` 覆写）：`arkypita/LaserGRBL`（1664★）`LaserGRBL/Telegram.cs`
`w.Timeout = 5000`；`nwoolls/MultiMiner`（994★）`ApiWebClient.cs` 注释 "default is 100s - far too long for our API calls"。
**注意这些全是小 API 请求，不是大文件下载**——`Timeout` 对它们够用，对升级包不够用。

### 2.4 nilaoda/N_m3u8DL-CLI —— 停更，但留了个反面证据【亲验】

16150★，**2023-06-03 停更**（已被 N_m3u8DL-RE 取代），只作参考。

`N_m3u8DL-CLI/Downloader.cs` 里那个 `WebClient` 子类（同时设 `Timeout` 和 `ReadWriteTimeout`）
**整段是被注释掉的**；真正生效的是 `Global.cs` 里对 `HttpWebRequest` 直接设两个值：

```csharp
// N_m3u8DL-CLI/Global.cs
req.Timeout = timeOut;
req.ReadWriteTimeout = timeOut; //重要
```

即：**它绕开了 `WebClient`，直接在 `HttpWebRequest` 上设**——和 CKAN「不让 `WebClient` 管体读取」是同一方向的解法。

### 2.5 ravibpatel/AutoUpdater.NET —— net4x 事实标准，但完全不做超时【代理】

`MyWebClient : WebClient` 只重写 `GetWebResponse` 抓重定向 URI，**不设任何超时**；
全仓 C# 搜 `Timeout` / `ReadWriteTimeout` **零命中**。既无停滞也无总时长。

取消是 `WebClient.CancelAsync()`（窗体关闭触发），**全仓无 `CancellationToken`**。
它判取消的方式很省事——用事件参数自带的标志位，压根不碰异常类型：

```csharp
// AutoUpdater.NET/DownloadUpdateDialog.cs:94-106
private void WebClientOnDownloadFileCompleted(object sender, AsyncCompletedEventArgs asyncCompletedEventArgs)
{
    if (asyncCompletedEventArgs.Cancelled)
        return;                       // 取消 = 标志位为真，直接返回，不看异常
    try
    {
        if (asyncCompletedEventArgs.Error != null)
            throw asyncCompletedEventArgs.Error;
```

⇒ **D2 的「取消异常类型不稳定」在它这里不存在**，因为它用的是 `WebClient` 原生事件模型
（`DownloadFileCompleted` 带 `Cancelled` 布尔），而不是 TAP 包装（`DownloadFileTaskAsync`）。
我们用 TAP，才会撞出那三种异常。这是 D2 的一条「绕开而非解决」路线。

### 2.6 NetSparkleUpdater/NetSparkle —— D2 的同构样本【代理】

net462 起就在所有 TFM 上用 `HttpClient`（`UPGRADING.md:26-27` 记录了从 `WebClient` 迁移）。
`ResponseHeadersRead` + 手写读循环，token 直传 `ReadAsync`
（`src/NetSparkle/Downloaders/WebFileDownloader.cs:214-215, 249-262`）。
**响应体无停滞超时**；下载用的 `HttpClient` 没设 `Timeout`（只有探文件名的 HEAD 设 30s，`:334`）。

取消三管齐下（`:307-324`）：`_cts?.Cancel()` + `_fileStream?.Close()` + `_httpClient?.CancelPendingRequests()`。

**归一逻辑与我们同构**（`:266-293`）——catch 一切，只看 token 标志：

```csharp
catch (Exception e)
{
    IsDownloading = false;
    if (downloadCts != null && downloadCts.IsCancellationRequested)
    {
        // canceling closes the file and the request, which makes the in-flight read/write throw;
        // that isn't a download error, so report it as a cancellation (like LocalFileDownloader does)
        DownloadFileCompleted?.Invoke(this, new AsyncCompletedEventArgs(null, true, null));   // 归一为取消
    }
    else
        DownloadFileCompleted?.Invoke(this, new AsyncCompletedEventArgs(e, false, null));
}
```

旁证：`ServerCertificateCustomValidationCallback not available on .NET 4.6.2 (first available in 4.7.1)`（`:118`）
——net461 换 `HttpClient` 时要留意的 handler 能力差异。

### 2.7 velopack / Onova —— 响应体都没保护【代理】

- **velopack**（net472 在内）：`HttpClientFileDownloader.cs:81-98` 是 `ResponseHeadersRead` + 手写循环 +
  `cancelToken` 直传；超时只有 `client.Timeout = TimeSpan.FromMinutes(timeout)`（`:142`），
  分钟级**总时长**语义，`ResponseHeadersRead` 下同样不覆盖体 ⇒ **形同虚设**。
- **Onova**：`WebPackageResolver.cs:93-102` 同样是 `ResponseHeadersRead` + 流拷贝，
  `Http.cs` 的 `HttpClient` **连 `Timeout` 都没设**（默认 100s）。响应体零保护。

⇒ 这两个是「现代、干净、但不管停滞」的代表。说明我们做停滞超时**不是过度设计**。

### 2.8 Polly / Azure —— 语义与归一的标准答案【代理】

**Polly** 把「超时是否依赖被调方配合」讲得最透：

```csharp
// src/Polly/Timeout/TimeoutStrategy.cs:6-18
public enum TimeoutStrategy
{
    Optimistic,    // 依赖 cooperative cancellation
    Pessimistic    // 不信任被调方会认 token，仍保证按时返回
}
```

`docs/strategies/timeout.md`：
- `:14` 超时**包裹 incoming token**；若原 token 被取消则**透明放行，不抛 `TimeoutRejectedException`**。
- `:17` "It is crucial that the user's callback respects the cancellation token. If it does not, the callback will continue executing…"
- `:213` "If the cancellation token is not correctly respected, **the timeout is unnecessarily delayed**."

`:213` 那句正是我们探针看到的「服务端停滞 115s → 下载 115.0s 才结束」的教科书描述。
Polly 属「专用异常」流派（`TimeoutRejectedException`），和我们对停滞抛 `TimeoutException` 是同一取向。

**Azure SDK** 是 D2 归一的标准答案，且**代码直接来自 dotnet/runtime**：

```csharp
// sdk/core/Azure.Core/src/Shared/CancellationHelper.cs:14 注明是 runtime 的拷贝
// :24-25
internal static bool ShouldWrapInOperationCanceledException(Exception exception, CancellationToken cancellationToken) =>
    !(exception is OperationCanceledException) && cancellationToken.IsCancellationRequested;

// :33-38
internal static Exception CreateOperationCanceledException(...) =>
    new TaskCanceledException(message ?? s_cancellationMessage, innerException, cancellationToken);

// sdk/core/Azure.Core/src/Pipeline/HttpClientTransport.cs:266-269
catch (OperationCanceledException e) when (CancellationHelper.ShouldWrapInOperationCanceledException(e, message.CancellationToken))
{
    throw CancellationHelper.CreateOperationCanceledException(e, message.CancellationToken);
}
```

另外 Azure **故意把 `HttpClient.Timeout` 关掉**，交给管道层（`:293-297`）：

```csharp
return new HttpClient(httpMessageHandler)
{
    // Timeouts are handled by the pipeline
    Timeout = Timeout.InfiniteTimeSpan,
};
```

---

## 3. Q1–Q7 逐条回答

### Q1 成熟库怎么给「响应体」上超时？有没有成惯例的写法？

**没有统一惯例，实际分三条路，且走第一条的是极少数：**

| 路线 | 代表 | 做法 |
|---|---|---|
| ① per-read linked CTS + `CancelAfter` | **bezzad**（唯一） | 与我们 net6+ 同构，外加 `Register(stream.Close)` 兜底 |
| ② 拿到流自己同步拷 + `Stream.ReadTimeout` | **CKAN**（`WebClient` 上）、N_m3u8DL-CLI（`HttpWebRequest` 上） | 绕开「异步读不受 `ReadWriteTimeout` 约束」 |
| ③ 不做 | Onova、velopack、NetSparkle、AutoUpdater.NET、QuickLook | 只靠 `HttpClient.Timeout` / `WebRequest.Timeout`，`ResponseHeadersRead` 下不覆盖体 |

**没有任何项目用 `Stream.ReadTimeout` 配异步读**；CKAN 用它是因为它**同步**读（`IOExtensions.cs:87`）。
这与交接文档实测的「`ReadWriteTimeout` 不约束 `WebClient` 异步读」同源——超时只对同步读兑现。

### Q2 区分「停滞超时」和「总时长上限」吗？只做一个做哪个？

bezzad 两个都做且明确区分（`BlockTimeout` 5s per-read / `HttpClientTimeout` 100s），
文档直言前者是 "a per-read deadline, not a connection timeout"。

**但从「谁能真正护住响应体」看，停滞超时才是有效的那个**——`ResponseHeadersRead` 下总时长根本不覆盖体。
velopack 只做了总时长（分钟级），因此形同虚设；Azure 干脆把 `HttpClient.Timeout` 设成 `InfiniteTimeSpan`。

⇒ **我们「只做停滞、不做总时长」的取舍站得住**，且理由与 bezzad 文档一致。

### Q3 停滞失败对外抛什么异常类型？

两派，**且我们自成第三派**：

| 派别 | 代表 | 停滞时抛 | 人为取消时抛 |
|---|---|---|---|
| OCE 家族 | bezzad、Azure/dotnet-runtime | `TaskCanceledException` | `OperationCanceledException` |
| 专用异常 | Polly | `TimeoutRejectedException` | 原 token 透明放行 |
| **BCL 专用类型** | **我们（两条通道）** | **`TimeoutException`** | `OperationCanceledException` |

我们 net6+ 的判据（`HttpClientDownloader.cs:101`）：`ex is OperationCanceledException && !ct.IsCancellationRequested`
⇒ 是停滞而非人为取消 ⇒ 包成 `TimeoutException`（`:103`）。net461 同构（`WebClientDownloader.cs:74-79`，用 `stalled` 标志）。
**2026-10-18 实测两个 TFM 停滞均报 `TimeoutException`**（见第 7 节）。

> ⚠️ 修正：子代理初稿称「我们 net6+ 停滞抛 OCE 家族」，**错**——它是从机制推的，没读我们的 catch。
> 实际是 `TimeoutException`。这条修正使我们在 Q3 上从「与主流一致」变成「与所有人不同」。

### Q4 有没有项目用「进度看门狗 + Cancel」？

**未找到先例**（这是「未找到」级别结论，非全生态普查）。但**原因和子代理初稿给的不同**，需要更正：

- 子代理认为「net4x 要护体的库都改用 HttpClient 了，所以不需要看门狗」。**CKAN 是反例**：
  它 2026 年仍在 `WebClient` 上，也不用看门狗——它用 `OpenReadAsync` 拿流 + 同步读 + `ReadTimeout`。
- 所以准确表述是：**看门狗不是唯一可行的 `WebClient` 解法，甚至不是首选解法**。
  CKAN 证明了「留在 `WebClient` + 自己管流」这条路可行，代价约 100 行、只用公开的可覆写点。

**但看门狗有一个 CKAN 没有的优点**：`CancelAsync()` 能打断**阻塞中的** `Read`；
CKAN 的 `ThrowIfCancellationRequested` 只在两次 read 之间检查，取消最坏要等一个 `ReadTimeout`（30s）。

### Q5 成熟库在 .NET Framework 上支持 `CancellationToken` 吗？怎么桥？

三种桥法，按干净程度排：

1. **net4x 也上 `HttpClient`**，token 原生生效 —— NetSparkle（net462）、velopack（net472）、Onova（netstandard2.0）。
2. **留在 `WebClient`，自己管流 + 自建 CTS** —— CKAN：`cancelTokenSrc` 在流拷贝开始时建（`:179`），
   `CancelAsyncOverridden()` 在「已进拷贝」走 token、「还在连接阶段」退回 `CancelAsync()`（`:92-104`）。
3. **不支持 CT，只有 `CancelAsync()`** —— AutoUpdater.NET（UI 驱动取消）。

我们是第 4 种：`ct.Register(() => client.CancelAsync())`（`WebClientDownloader.cs:41`）——把 token 转译成 `CancelAsync`。
比 CKAN 简单，代价是异常类型不稳定（即 D2）。

### Q6 有没有人也遇到「取消异常类型不统一」，怎么处理的？

**有，且都选归一，没人靠文档写清「可能抛这几种」。** 判据一律是 **token 标志，而非异常类型**：

| 项目 | 判据 | 归一成 |
|---|---|---|
| dotnet/runtime / Azure | `!(ex is OCE) && ct.IsCancellationRequested` | `TaskCanceledException`（OCE 子类） |
| NetSparkle | `downloadCts.IsCancellationRequested` | `AsyncCompletedEventArgs(null, **true**, null)` |
| CKAN | `catch (OperationCanceledException)` | `AsyncCompletedEventArgs(exc, **true**, null)` |
| **我们** | `ct.IsCancellationRequested`（`WebClientDownloader.cs:86`） | `OperationCanceledException` |
| AutoUpdater.NET | 不处理——用 `Cancelled` 标志位，压根不产生异常 | — |

**与 Azure 的一处细微差别**（子代理初稿说「效果等价」，措辞需收紧，此处按代码实况改写）：
Azure 有 `!(exception is OperationCanceledException)` 前置条件，**不会把已是 OCE 的异常再套一层**；
我们 `:86-92` 无此前置条件，会把 `TaskCanceledException` 也包进新的 `OperationCanceledException`（多一层 inner）。
对外 `catch (OperationCanceledException)` 都能接住，**行为等价，异常树深度不同**。

另外我们的 catch 顺序和 Azure 不同且是**必要的**：先判停滞（`:74`）再判取消（`:86`），
因为看门狗也会触发 `CancelAsync`，若先判 `ct.IsCancellationRequested` 就会把停滞误报成取消。
（注：看门狗路径下 `ct.IsCancellationRequested` 本就为假，但 `stalled` 标志让语义显式化。）

### Q7 有没有更干净的桥接方式（net461 直接改用 `HttpClient`）？代价？

**是主流，且 D2 会直接消失**：NetSparkle（net462）、velopack（net472）、Onova（netstandard2.0）都在 .NET Framework 上用 `HttpClient`。
取消走 TAP，`CancellationToken` 原生生效，不会冒出那三种不稳定异常。

代价（读到的事实，非推测）：

1. **旧 4.6.x 的 handler 能力缺失** —— NetSparkle 记 `ServerCertificateCustomValidationCallback not available on .NET 4.6.2 (first available in 4.7.1)`。
   ⚠️ 对我们**尤其相关**：我们两条通道都靠 `ServerCertificateCustomValidationCallback = (…) => true` 放开证书校验
   （`HttpClientDownloader.cs:49`）。net461 换 `HttpClient` 后这个回调**可能不可用**，
   得退回 `ServicePointManager.ServerCertificateValidationCallback`——**那是全局的，会污染宿主**，
   正是本轮刻意避开的（QuickLook 就是这么干的，见 2.3）。**这条是换 HttpClient 的真正拦路虎，必须实测。**
2. **不解决 D1** —— `HttpClient.Timeout` 在 `ResponseHeadersRead` 下仍不覆盖响应体。
   Onova/velopack/NetSparkle 都因此没有体保护。换 API 之后**停滞超时要另做**（可复用 net6+ 那套 per-read CTS）。
3. TLS 默认协议差异 —— 本轮已按「客户宿主 ≥4.6」定略，见记忆 `project_tls_default`。

---

## 4. 对照小结

### D1 响应体停滞超时

| 维度 | 我们 | 成熟设计 | 结论 |
|---|---|---|---|
| net6+ 机制 | 每次 read 新建 linked CTS + `CancelAfter`，用完即弃 | bezzad 逐行同构，多一层 `Register(stream.Close)` | **一致** |
| stall vs total | 只做 stall | bezzad 文档证明 stall 才是护体的那个；多数库两者皆无 | **一致，且比 Onova/velopack/NetSparkle 完整** |
| net461 机制 | 进度看门狗 + `CancelAsync` | 无先例；CKAN 用「拿流 + 同步读 + `ReadTimeout`」；AutoUpdater 完全不做 | **取巧，但前提「WebClient 不透出响应流」是错的** |
| 停滞能否打断阻塞中的读 | **能**（`CancelAsync`） | CKAN **不能**（要等 `ReadTimeout`） | **我们更优** |
| 停滞抛的异常 | `TimeoutException`（两 TFM 一致） | bezzad `TaskCanceledException`；Polly `TimeoutRejectedException`；**无人抛 `TimeoutException`** | **独此一家，但取向与 Polly 同类，语义更清楚** |

### D2 net461 取消异常归一

| 维度 | 我们 | 成熟设计 | 结论 |
|---|---|---|---|
| 归一判据 | `ct.IsCancellationRequested` | dotnet/runtime/Azure、NetSparkle 同一判据 | **与标准答案同构** |
| 归一目标类型 | `OperationCanceledException` | Azure 用 `TaskCanceledException`（OCE 子类） | 等价（`catch (OCE)` 都能接） |
| 是否二次包装 | 会（无 `is OCE` 前置） | Azure 有前置，不二次包装 | **行为等价，异常树多一层** |
| 是否存在更省事路线 | — | AutoUpdater 用 `WebClient` 事件模型的 `Cancelled` 标志，压根不产生需归一的异常 | **存在，但要求放弃 TAP** |

---

## 5. 我们的实现该不该改（选项与代价，**未动代码，待用户定**）

> 本节只列选项和代价，不代表已改。按用户全局约定，改代码前须其点头。

### 选项 A —— 什么都不改
调研结论是「D1 net6+ 半边与主流同构、D2 与 dotnet/runtime 标准答案同构」，两处偏离都站得住。
唯一被推翻的是**理由的措辞**（「WebClient 不透出响应流」不准确），不是实现本身错误。
代价：net461 的看门狗仍是无先例的自研件，后续维护没人能参照。

### 选项 B —— 只改文档措辞，代码不动
把 `WebClientDownloader.cs:42-44` 的注释和 `HANDOVER-download-tls-timeout.md` 4.2 的说法改成准确的：
「`WebClient.DownloadFileTaskAsync` 自己管体读取，`ReadWriteTimeout` 实测不约束其异步读；
CKAN 靠 `OpenReadAsync` 自管流规避，我们选看门狗是取更少的代码」。
代价：几乎为零。**这是本次调研的最低必要产出。**

### 选项 C —— net461 照 CKAN 重写（拿流 + 同步读 + `ReadTimeout`）
收益：停滞机制从「无先例的看门狗」变成「有 2681★ 活样本背书的做法」；
D2 大幅消失（不再让 `CancelAsync` 参与体读取，异常自然稳定）。
代价：约 100 行；**同步读要占一个线程**（CKAN 在 `OnOpenReadCompleted` 里同步拷，本就非 UI 线程）；
**会失去「打断阻塞读」的能力**（CKAN 的短板），取消最坏延迟一个 `ReadTimeout`；
`OnDownloadProgressChanged` 的线程语义会变（本仓库已于 2026-10-18 全库加 `ConfigureAwait(false)`，
交接文档原坑 3「约定不加」的说法同时作废，见 HANDOVER-download-tls-timeout.md 5.2）。

### 选项 D —— net461 换 `HttpClient`（Q7 的主流路线）
收益：D2 彻底消失；两 TFM 代码统一，per-read CTS 一套通吃。
代价：**可能踩证书回调那一条**（net461 上 `ServerCertificateCustomValidationCallback` 或不可用
⇒ 退回全局 `ServicePointManager` ⇒ 污染宿主，与本轮「对宿主零侵略」的实测结论冲突）。
**选这条必须先做 net461 回调可用性探针**，不能凭 NetSparkle 那句 4.6.2 的注释下结论。

### 选项 E —— 给 net6+ 补 `Register(stream.Close)` 兜底
bezzad 比我们多这一层（`ChunkDownloader.cs:191`）。
收益：计时到点立刻关流，不等 `ReadAsync` 自己返回，停滞判定更干脆。
代价：一行 `using (readCts.Token.Register(contentStream.Close))`。**改动最小、收益确定的一条。**

> 我的倾向（仅供参考，不是结论）：**B + E** 是低成本高确定性的；C/D 属于「有成熟样本但会引入新短板」，
> 值不值取决于用户是否在意「net461 停滞机制无先例」这一点。

---

## 6. 证据强度与未覆盖范围（实事求是）

**可信**：
- 本仓库自身行为：全部实测（第 7 节）。
- CKAN / QuickLook / N_m3u8DL-CLI：本人解码读码，行号亲验。
- 所有 star / 推送时间 / archived：`gh` 实测。

**较弱，需留意**：
1. bezzad、AutoUpdater.NET、NetSparkle、velopack、Onova、Polly、Azure 的**行号由子代理计数，本人未复核**。
   结论方向可信，具体行号若要引用到代码注释里，建议再核一次。
2. Q4「无人用进度看门狗」是**未找到**，不是**证明不存在**。搜索面为本文精读的 8 个仓库 + 若干 `gh search code` 命中。
3. `GeneralUpdate`（本仓库上游）**按用户指示未读**。它的下载器怎么写，仍是空白。
4. `Squirrel.Windows`（7987★）停更 2 年+，未精读。
5. `minio-dotnet`、`WELL-E/AutoUpdater` 未精读。

---

## 7. 本轮实测：停滞超时默认值 30000 → 20000

用户 2026-10-18 指示「timeout 设为 20s 就行」。改动 3 处代码 + 3 处活文档：

| 文件 | 改动 |
|---|---|
| `UpdateContext.cs:95` | `= 30_000` → `= 20_000`（含 `:92` 注释） |
| `HttpClientDownloader.cs:31` | 同上 |
| `WebClientDownloader.cs:27` | 同上 |
| `AttnSoft.AutoUpdate.csproj:30` | `PackageReleaseNotes` 默认值说明 |
| `README.md:165` | v4.0.0 更新日志 |
| `docs/PROJECT_ANALYSIS.md:495` | 3.8 下载层 |

`docs/active/` 下的 HANDOVER / progress / plan 是**历史记录**，未改。

**探针改动**（用户指示：探针保留、不进版本库）：`_probe/Program.cs` 与 `_probe461/Program.cs`
各加一个哨兵——传 `-1` 即不给 `DownloadStallTimeoutMs` 赋值，从而验到**类型默认值**（原探针总是显式赋值，测不到默认值）。

**实测结果（2026-10-18）**：

| 项 | 结果 |
|---|---|
| 核心库 Rebuild（4 TFM） | **135 警告 0 错误** ＝ 基线 |
| net10 停滞·默认值 | 服务端停滞 30s → **20.0s** 报 `TimeoutException: 下载停滞：连续 20000 毫秒未收到数据，已中止。`，半包已清理 |
| net461 停滞·显式 8000 | **8.0s** 报 `TimeoutException`，判定「提前结束（未被服务端关连接拖着）」，半包已清理 |
| net461 停滞·默认值 | **20.0s** 报 `TimeoutException: …连续 20000 毫秒…`，判定「提前结束」，半包已清理 |
| net461 取消（3 轮） | 3/3 均 3.0s 报 `TaskCanceledException`，`是 OperationCanceledException 的子类=True` |
| net461 事件双触发回归 | 404 场景 `OnDownloadException=1`（恰好一次） |
| 对宿主零侵略回归 | 组件跑过后裸 `HttpWebRequest` 仍失败；全局 `ServicePointManager.ServerCertificateValidationCallback = null`（未被污染） |

> 探针日志里 M2 / M3 两行打 `[失败]` 是 `Try()` 的**命名约定**（用例名本身写的是「应失败」「应仍失败＝不外泄」），
> 不是回归——M2 的 `OnDownloadException=1` 与 M3 的「裸请求仍失败 + 全局回调仍 null」都正是期望结果。
