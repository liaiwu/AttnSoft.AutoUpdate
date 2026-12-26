# 调研：net461 下载停滞超时的正确实现（B1 重构的依据）

> 创建：2026-10-20。起因是 [HANDOVER-host-no-update-and-debts.md](HANDOVER-host-no-update-and-debts.md) 第 4 节第 7 项
> 「net461 下载看门狗窄竞态」。本场从「打个小补丁」一路查到「实现方式本身就是错的」，
> 最终用户定 **B1：net461 放弃 `WebClient`，照 net6+ 侧对齐**。**尚未实施**，设计见第 7 节。
>
> 交接（本场做了什么、下一步第一件事）见 [HANDOVER-download-stall-refactor.md](HANDOVER-download-stall-refactor.md)。

---

## 1. 起点：交接文档里那条「窄竞态」

原文描述：`WebClientDownloader.cs:45-49` 的 Timer 可能在数据已到达、进度回调尚未 `ResetWatchdog` 时触发 → 误判停滞。窗口很窄，「改前先在探针里复现」。

当时的代码（**已改，见第 3 节**）：

```csharp
using (var watchdog = new Timer(_ =>
{
    Interlocked.Exchange(ref stalled, 1);
    try { client.CancelAsync(); } catch { }
}, null, Timeout.Infinite, Timeout.Infinite))
{
    client.DownloadProgressChanged += (s, e) =>
    {
        ResetWatchdog(watchdog, stallMs);   // ← 续命在这里，与 Timer 之间没有互斥
        ...
    };
    ResetWatchdog(watchdog, stallMs);
    await client.DownloadFileTaskAsync(new Uri(url), filePath).ConfigureAwait(false);
}
```

误判路径：Timer 先跑 → `stalled=1` + `CancelAsync()` → `catch` 里 `stalled == 1 && !ct.IsCancellationRequested` 成立 → 抛 `TimeoutException("下载停滞：连续 N 毫秒未收到数据，已中止。")`，而数据一直在流。

**范围**：只有 `DownloadFileAsync` 有。取版本信息走的 `RunWatchedAsync` 是**一次性总时限、不按进度重置**，没有这个竞态。

---

## 2. 复现：能复现，而且能放大

新建探针 `_probe_wd/`（net461，`ProjectReference` 核心库）。设计：自建 TCP 服务端按 `gapMs` 的节奏分块送 body，`gapMs` 略小于 `DownloadStallTimeoutMs`——**每一块都"应该"续命成功、每一块都"不该"被判停滞**。出现 `TimeoutException` 就是误判。

用法：`probewd [stallMs] [gapMs] [chunks] [rounds]`，每块 1024 B，`Connection: close`，写完 `Sleep(400)` 再关 socket（否则 net461 `WebClient` 在 `SetResponse` 读到 RST）。

**改前基线**：

| stallMs | gapMs | rounds | 完成 | **误判** | 误判率 |
|---|---|---|---|---|---|
| 300 | 270（差 10%） | 20 | 20 | **0** | 0% |
| 200 | 196（差 2%） | 30 | 27 | **3** | 10% |
| 200 | 198（差 1%） | 40 | 15 | **25** | 62% |
| 200 | 198（差 1%） | 40 | 10 | **30** | 75% |

结论：**竞态真实存在**，且 `gap → stall` 逼近时命中率飙升。交接文档说"窗口很窄"只对了一半——窄的是 `gap` 远小于 `stall` 的情形。

---

## 3. 第一个补丁（时间戳复核）——有效但不彻底

改法：Timer 触发时按「最近一次进度时间戳」复核，没真到时限就重新调度、不取消。

```csharp
long lastProgress = Stopwatch.GetTimestamp();
// 进度回调里：Interlocked.Exchange(ref lastProgress, Stopwatch.GetTimestamp());
// Timer 回调里：
long elapsedMs = (Stopwatch.GetTimestamp() - Interlocked.Read(ref lastProgress)) * 1000 / Stopwatch.Frequency;
if (elapsedMs < stallMs) { watchdog.Change(stallMs - (int)elapsedMs, Timeout.Infinite); return; }
Interlocked.Exchange(ref stalled, 1);
try { client.CancelAsync(); } catch { }
```

实现细节：Timer 回调要引用 `watchdog` 自己，所以 `using (var watchdog = new Timer(...))` 必须拆成「先声明、再赋值、再 `using`」；加了 `using System.Diagnostics;`。

**改后同参数实测**：

| stallMs | gapMs | rounds | 完成 | 误判 | 对比改前 |
|---|---|---|---|---|---|
| 300 | 270 | 20 | 20 | 0 | 持平 |
| 200 | 196 | 30 | 28 | **2** | 3 → 2 |
| 200 | 198 | 40 | 22 | **18** | 25/30 → 18/18 |
| 1000 | 995 | 20 | 19 | 1 | — |
| 2000 | 1990 | 15 | 14 | 1 | — |
| 5000 | 4990 | 8 | 7 | 1 | — |

**误判率从 62~75% 降到 45%，没有归零。**

---

## 4. 根因重新定性：不是竞态，是观测信号错了

为什么修不干净——`lastProgress` 的更新点还是 `DownloadProgressChanged`，而**进度事件经 `AsyncOperation` 投递，本身就有延迟**。数据在 t=198 到达，进度回调可能在 t=198+δ 才执行；Timer 在 t=200 触发时 `lastProgress` 还是上一块的时刻，`elapsed >= stallMs` 成立 → 判死。

也就是说：**`WebClient` 只给进度事件、不给"数据到达"信号，而「没有进度」不等于「没有数据」。** 拿进度事件当停滞判据，就永远修不到零。

**但实际风险很低**：误判只在「送数据节奏 ≈ 超时时限」时命中。默认 `DownloadStallTimeoutMs`（当时 20000，2026-10-20 续场已调到 30000），真实下载是连续 TCP 流、块间隔毫秒级，离时限差四个数量级——探针必须把时限压到 200ms 才逼得出来。

---

## 5. GitHub 调研（用户要求：找更权威更稳定的实现）

内置 `WebSearch` / `WebFetch` 在此环境不可用（见交接文档的坑），全程用 `gh` + `git/trees` 定位 + `contents` 取文件。

| 项目 | Stars | 最近推送 | 下载方式 | 停滞检测 |
|---|---|---|---|---|
| **Squirrel/Squirrel.Windows** | 7,987 | 2024-07-24（停更） | `WebClient.DownloadFileTaskAsync` | **完全没有** |
| **velopack/velopack** | 2,400 | 2026-10-19 | `HttpClient` + `ResponseHeadersRead` + 手动 `ReadAsync` 循环（80 KB 缓冲） | 无，只有 `HttpClient.Timeout` 总时限 |
| **GeneralLibrary/GeneralUpdate**（本组件上游） | 826 | 2026-10-18 | `HttpClient` + 手动 `ReadAsync` 循环（8 KB） | 无，只有 `cts.CancelAfter(30s)` 总时限 |
| **NuGet/NuGet.Client**（微软） | 821 | 2026-10-20 | `HttpClient` + 读流 | **有，每次 Read 独立计时** |

### 5.1 最关键的对比结论

**没有任何一个成熟实现用「`WebClient` 进度事件 + 看门狗」这个组合。** 用 `WebClient` 的那家（Squirrel）压根不做停滞检测；做停滞检测的只有 NuGet，而它的前提是**能拿到响应流**——也就是必须放弃 `WebClient`。这解释了第 3 节为什么修不到零。

### 5.2 Squirrel（`src/Squirrel/FileDownloader.cs`）

```csharp
using (var wc = _providedClient ?? Utility.CreateWebClient()) {
    var lastSignalled = DateTime.MinValue;
    wc.DownloadProgressChanged += (sender, args) => {
        var now = DateTime.Now;
        if (now - lastSignalled > TimeSpan.FromMilliseconds(500)) {   // 只做进度节流
            lastSignalled = now;
            progress(args.ProgressPercentage);
        }
    };
retry:
    try { await wc.DownloadFileTaskAsync(failedUrl ?? url, targetFile); progress(100); }
    catch (Exception) { /* URL 小写重试一次 */ }
}
```
无任何超时/停滞检测。

### 5.3 velopack（`src/lib-csharp/Sources/HttpClientFileDownloader.cs`）

```csharp
using var response = await client.GetAsync(requestUri, HttpCompletionOption.ResponseHeadersRead, cancelToken);
response.EnsureSuccessStatusCode();
var contentLength = response.Content.Headers.ContentLength;
using var download = await response.Content.ReadAsStreamAsync();
var buffer = new byte[81920];
while ((bytesRead = await download.ReadAsync(buffer, 0, buffer.Length, cancelToken)) != 0) {
    await destination.WriteAsync(buffer, 0, bytesRead);
    totalBytesRead += bytesRead;
    cancelToken.ThrowIfCancellationRequested();
    var curProgress = (int)((double)totalBytesRead / contentLength.Value * 100);
    if (curProgress - lastProgress >= 3) { lastProgress = curProgress; progress(curProgress); }   // 按 3% 节流
}
```
超时只有 `CreateHttpClient(headers, timeout)` → `HttpClient.Timeout`（总时限）。

### 5.4 上游 GeneralUpdate（`src/GeneralUpdate.Core/Download/Executors/HttpDownloadExecutor.cs`）

```csharp
using var cts = CancellationTokenSource.CreateLinkedTokenSource(token);
cts.CancelAfter(_timeout);                       // 默认 30s，一次性总时限，不重置
using var response = await _client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead, cts.Token);
...
while ((read = await source.ReadAsync(buffer, 0, buffer.Length, token)) > 0) {
    await dest.WriteAsync(buffer, 0, read, token);
    downloaded += read;
    // 每 250ms 自己报一次进度（节奏自己控，不靠事件投递）
}
```
还带 Range 断点续传（`enableResume`），本组件没有、也不在范围内。

### 5.5 NuGet 的停滞超时机制（唯一做了的）

`src/NuGet.Core/NuGet.Protocol/Utility/DownloadTimeoutStream.cs` —— 包装响应流，`ReadAsync` 每次独立计时，超时抛 `IOException`（内层 `TimeoutException`）；构造时还设 `networkStream.ReadTimeout`（覆盖同步读路径）。

`src/NuGet.Core/NuGet.Protocol/Utility/TimeoutUtility.cs` 全文核心：

```csharp
using (var timeoutTcs = new CancellationTokenSource())
using (var taskTcs = new CancellationTokenSource())
using (token.Register(() => taskTcs.Cancel()))
{
    var timeoutTask = Task.Delay(timeout, timeoutTcs.Token);
    var responseTask = getTask(taskTcs.Token);          // 真正的 ReadAsync
    if (timeoutTask == await Task.WhenAny(responseTask, timeoutTask).ConfigureAwait(false))
    {
        taskTcs.Cancel();
        throw new TimeoutException(timeoutMessage);
    }
    timeoutTcs.Cancel();
    return await responseTask.ConfigureAwait(false);
}
```

每次 Read 重新计时 → 是**停滞超时**而不是总时限。`Task.Delay` / `Task.WhenAny` 都是 .NET 4.5+，net461 可用。

---

## 6. 意外发现：本仓库 net6+ 侧已经是正确写法

`AttnSoft.AutoUpdate/Common/Download/HttpClientDownloader.cs:70-81`：

```csharp
while (true)
{
    if (stallMs > 0)
    {
        using CancellationTokenSource readCts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        readCts.CancelAfter(stallMs);
        bytesRead = await contentStream.ReadAsync(buffer.AsMemory(), readCts.Token).ConfigureAwait(false);
    }
    else
    {
        bytesRead = await contentStream.ReadAsync(buffer.AsMemory(), ct).ConfigureAwait(false);
    }
    if (bytesRead <= 0) break;
    ...
}
```

注释还写明了为什么每次新建 CTS：「CTS 不能 Reset，复用同一个配 Timer 会在『数据刚好到达』与『计时器已入队』之间互踩」——正是第 4 节那个问题的另一种表述。

**所以 B1 不需要引入 NuGet 的 `StartWithTimeout`，net461 照 net6+ 对齐即可**，顺带让两条通道口径真正统一。

---

## 7. 决策与 B1 设计

三个选项摊开后**用户选 B1**：

- **A** 保留第 3 节的时间戳补丁：误判降一半、不消除，多一层 Timer 自引用与时间戳状态。
- **B1（选定）** net461 放弃 `WebClient`，改 `HttpWebRequest` + 读流循环 + 每次 Read 挂停滞计时。
- **B2** 退到总时限（像 velopack / 上游）：改动最小，但 `DownloadStallTimeoutMs` 是 4.0.0 已写进 release notes 的公开 API，语义要变。

### 7.1 改动范围（只动一个文件）

`AttnSoft.AutoUpdate/Common/Download/WebClientDownloader.cs` 的 `#if NETFRAMEWORK` 分支。

**重写**
- `DownloadFileAsync`：`WebClient` + `Timer` 看门狗 → `HttpWebRequest` + `GetResponseStream()` + 读流循环，每次 Read 挂停滞计时
- `GetDataAsync` / `PostDataAsync`：合并成一个 `SendForDataAsync`（对齐 net6+ 命名），走 `HttpWebRequest` + 总时限

**删除**
- `RunWatchedAsync`（被 `SendForDataAsync` 取代）、`ResetWatchdog`、`UpgradeWebClient`（不再需要 `WebClient` 子类）

**保持不变（调用方零改动）**
- `DownloadFileAsync` / `GetDataAsync` / `PostDataAsync` 签名
- `DownloadStallTimeoutMs`
- `OnProgressChanged` / `OnDownloadException` / `OnDownloadCompleted`
- `NotifyDownloadException` / `IsHttps` / `TryDeletePartial`

**证书校验迁移**：从 `UpgradeWebClient.GetWebRequest` 里的 `httpRequest.ServerCertificateValidationCallback = delegate { return true; }` 直接搬到 `HttpWebRequest` 实例上——同样是实例级，那条「绝不用进程级 `ServicePointManager.ServerCertificateValidationCallback`，会污染宿主」的约束原样保住（`UpgradeWebClient` 的类注释里写得很清楚，删类时别把这段理由弄丢）。

### 7.2 已实测（2026-10-20 续场，`_probe_ra`）：token 打不断，必须用 `request.Abort()`

原先的假设**成立**：net461 上 `Stream.ReadAsync` 基类实现只在**开始前**检查 token，不会中断已经挂住的读。所以**照抄 net6+ 侧的 `ReadAsync(buffer, readCts.Token)` 在 net461 上停滞检测完全失效**——这是 B1 与 net6+ 唯一不能逐行对齐的地方。

实测见第 10 节。实现形状定为：

```csharp
using (var readCts = CancellationTokenSource.CreateLinkedTokenSource(ct))
{
    readCts.CancelAfter(stallMs);
    using (readCts.Token.Register(() => request.Abort()))
        bytesRead = await contentStream.ReadAsync(buffer, 0, buffer.Length, readCts.Token);
}
```

`Register` 那条是**必需**的，不是保险：token 只负责「到点触发」，真正把挂住的读打断的是 `Abort()`。

### 7.3 其他 net461 细节

- `Stream.ReadAsync(byte[], int, int, CancellationToken)` 可用；**`buffer.AsMemory()` 不可用**（.NET Core 2.1+），要用三参重载
- `CancellationTokenSource.CancelAfter` 是 .NET Framework **4.6** 引入的，net461 可用 ✅
- `HttpWebRequest` 对非 2xx 状态码直接抛 `WebException`，不需要手写 `EnsureSuccessStatusCode` 等价物
- `response.ContentLength`（`long`）取不到大小时是 `-1`，net6+ 侧对此抛 `InvalidDataException("Can't get the file size.")`，net461 要一致
- `GetResponseAsync` 走 Task，不经 `AsyncOperation` → 不会把续接投递回宿主 UI 线程（前提是所有 `await` 带 `ConfigureAwait(false)`）

### 7.4 顺带的收益（已核实 2026-10-20，原先的说法要修正）

原先写的是「换掉 `WebClient` 后 F8/F9 两个 DEADLOCK 都会变 PASS」——**只对了一半**。看探针代码才搞清楚：

- **F8**（走组件，在带同步上下文的线程上同步阻塞 `.Result`）：改前 DEADLOCK，**改后 PASS**（`finished = True count=3`）。这条是真收益——`WebClient` 异步经 `AsyncOperation` 往宿主 `SynchronizationContext` 投递续接，那个机制没了。
- **F9** 是**故意用裸 `WebClient`** 的对照组（探针注释：「判断上面那个死锁是本次改动引入的，还是 BCL 固有」）。它**仍然 DEADLOCK，而且就该 DEADLOCK**——它测的不是本组件。上一场把它和 F8 并列成「两个已知失败用例」是探针读错了，不是待修项。

---

## 8. 验证清单与实测结果（B1 已于 2026-10-20 实施，以下全是改后实测）

| 项 | 结果 |
|---|---|
| `_probe_wd` 停滞误判 | **四组参数全部 0 误判**：`200 198 15 40`（原实现 25~30/40、时间戳补丁 18/40）、`200 196 15 30`、`300 270 12 20`、`200 150 15 30` |
| `_probe_http461` | F5/F6/F7/F10/F11 **PASS**；**F8 由 DEADLOCK → PASS**；F9 仍 DEADLOCK（裸 `WebClient` 对照组，见 7.4）；F1/F2 是关于旧 `WebClient` 机制的信息性诊断，无 PASS/FAIL |
| `_probe_cb`（net10） | 场景 1/2/3/6/7/8/10 全 PASS，无回归 |
| `_probe_ct`（走真实 `SendForDataAsync`） | net461 与 net10 均 `CT seen = [application/json; charset=utf-8]` **PASS**，POST body 与返回值都对 |
| 编译 | 核心库四 TFM（`net461;net6.0;net8.0;net10.0`）**0 错误**、改动文件无新告警；`AttnSoft.Upgrade` net461 **0 错误 0 警告**；net10 AOT publish 成功（`publish/Upgrade.exe` 3.1 MB），IL3050 是 `DefaultJsonConvert` 既有告警 |
| `_probe461`（传 PFX） | M0/M1 自签 https 两条通道成功（200000 字节、SHA256 一致）；404 时 `OnDownloadException` 恰好 1 次、半成品已清理；**全局 `ServicePointManager.ServerCertificateValidationCallback` 仍为 null**（实例级校验没外泄）；停滞 8000ms→8.0s、默认→**30.0s** 报 `TimeoutException`；取消 3 次都是 `OperationCanceledException` 子类；`Post 调用次数 = 0`（未投递回宿主上下文）；M4 预期失败（net461 无实例级 TLS 解法）。M2/M3 的 `[失败]` 是探针 `Try()` 的机械标记，断言本身满足 |

**探针方法教训（`_probe_wd` 本身改了）**：改后第一次跑仍有 4/40 误判。根因不在客户端——服务端用 `Thread.Sleep(gapMs)` 送数据，Windows 默认时钟粒度约 15.6ms，`gap` 与 `stall` 只差 2ms 时**服务端自己就迟到**，客户端判停滞是对的。把服务端换成 `Stopwatch` 自旋精确节拍后归零。
**推论**：`gap` 与 `stall` 只差个位数毫秒时，`_probe_wd` 测不出客户端行为，先怀疑服务端节拍。

---

## 9. 本场遗留状态

- **第 3 节的时间戳补丁已经在磁盘上**（`WebClientDownloader.cs` 的 `DownloadFileAsync` 已改）。B1 会整段重写这个方法，那个补丁会被覆盖掉——**不用先回退**，但别把它当成"已修"。
- `_probe_wd/` 已建好可用，参数化，改后直接复跑对比。

---

## 10. 续场实测：`_probe_ra`（2026-10-20 第二场，7.2 那个风险点已验完）

探针 `_probe_ra/`（net461，**不引核心库**——测的是纯 BCL 行为，不进版本库）。服务端只发响应头、body 一个字节都不发且保持 socket 打开 = 真停滞；反向对照场景按 `gapMs` 正常送数据。客户端 `HttpWebRequest` + `GetResponseStream()`，每次读用 `Task.WhenAny(readTask, Task.Delay(hardMs))` 判「有没有被打断」。

```bash
dotnet build _probe_ra/_probe_ra.csproj -c Debug && ./_probe_ra/bin/Debug/net461/probera.exe [stallMs] [hardMs] [holdMs] [gapMs]
```

两组参数（`500 3000 6000 150` 与 `1000 4000 8000 300`）结果一致，下表取第一组：

分两个阶段各测一遍——**响应头阶段**（`GetResponseAsync`）和**响应体读阶段**（`ReadAsync`）。参数 `500 3000 6000 150`：

| 场景 | 阶段 | 中止手段 | 结果 |
|---|---|---|---|
| A `token-only` | 读 body | 只 `CancelAfter(stallMs)` | **STILL-PENDING**（3000ms）→ token 打不断 |
| B `token+abort` | 读 body | `CancelAfter` + `Token.Register(() => req.Abort())` | **501ms** `WebException Status=RequestCanceled` ✅ |
| C `rwtimeout` | 读 body（异步） | `req.ReadWriteTimeout = stallMs` | **STILL-PENDING** → 对 `ReadAsync` 不生效 |
| F `sync-rwto` | 读 body（同步） | 同上，但走 `stream.Read()` | **502ms** `WebException Status=Timeout: 操作已超时` → 只对同步读生效 |
| G `token+close` | 读 body | `Token.Register(() => stream.Close())` | 打断了，但 **1018ms**（不跟随 `stallMs`），抛 `IOException` |
| D / E / H `trickle` | 读 body | 分别用 C / A / B 三种机制 | 全部 `OK: reads=10 bytes=10240`，**零误判** |
| I `noheaders-timeout` | 取响应头 | `req.Timeout = stallMs` | **STILL-PENDING**（3012ms）→ `Timeout` 对 `GetResponseAsync` **不生效** |
| K `noheaders-token` | 取响应头 | 只 `CancelAfter(stallMs)` | **STILL-PENDING** → 同 A |
| J `noheaders-abort` | 取响应头 | `CancelAfter` + `Token.Register(() => req.Abort())` | 打断，`WebException Status=RequestCanceled` ✅ |
| L `404` | 取响应头 | 无 | `WebException Status=ProtocolError: 远程服务器返回错误: (404) 未找到。` |

第二组参数（`1000 4000 8000 300`）下 B 与 F 均变 **1002ms**、G 变 1502ms，其余同形——打断时刻精确跟随 `stallMs`，证明是 `CancelAfter` 驱动而非巧合。

**五条结论**

1. **B1 用 B/J 方案**：token 负责「到点触发」，`Abort()` 负责真正打断挂住的等，两者缺一不可。**两个阶段都要各自挂**——响应头阶段和每次读都要。
2. **net461 异步路径上 BCL 自带的超时全部无效**：`ReadWriteTimeout` 只约束同步读（C 不生效 / F 生效为证），`Timeout` 对 `GetResponseAsync` 也不生效（I，这是 .NET Framework 文档里写明的 `BeginGetResponse` 老毛病）。停滞检测只能自己实现，靠 `Abort()` 落地。顺带印证了 `WebClientDownloader.cs:45-47` 现有注释里「`HttpWebRequest.ReadWriteTimeout` 实测又约束不了它的异步读」那句是对的。
3. **`stream.Close()` 不可用**（G）：抛 `IOException`，与真实网络故障无法区分；且打断时刻不跟随 `stallMs`（500→1018ms、1000→1502ms）。
4. **H 是 B1 的关键反向对照**：换成「读流循环 + 每次 Read 挂计时」之后，第 2、3 节那种误判**归零**——正常 trickle 下载 10 次读全部正常完成，没有任何一次被误杀。
5. **非 2xx 不用自己判**（L）：`HttpWebRequest` 直接抛 `WebException Status=ProtocolError`，不需要 `EnsureSuccessStatusCode` 的等价物——RESEARCH 7.3 那条已核实。

**写代码时必须一起处理的代价**：外层 `ct`（消费者主动取消）也会走同一条 `Register` → `Abort()` → 抛 `WebException`，**不是** `OperationCanceledException`。所以 catch 里要保留现有的 `stalled == 1 && !ct.IsCancellationRequested` 标志来区分「停滞」与「人为取消」，并把 net461 现有的「`ct` 要求取消就统一换算成 `OperationCanceledException`」那段（`WebClientDownloader.cs:120-126`）原样保住——换掉 `WebClient` 之后异常种类变了，但这条跨目标框架的归一口径不能丢。
