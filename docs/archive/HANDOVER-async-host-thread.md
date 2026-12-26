# 交接：库改为「全程异步、不阻塞宿主线程」

> 创建：2026-10-18。本档记的是**这一天**做的异步改造，与
> [HANDOVER-download-tls-timeout.md](HANDOVER-download-tls-timeout.md)（TLS + 停滞超时）、
> [HANDOVER-stall-cancel-research.md](HANDOVER-stall-cancel-research.md)（开源对照调研）并列，互不覆盖。
> 调研结论落在 [findings-stall-cancel.md](findings-stall-cancel.md)。

---

## 0. 用户原话与目标

推进过程（按时间顺序，用户的判断逐步收紧）：

> 「UI 端会自己处理是否在UI线程( InvokeRequired / this.Invoke),无需本库(AutoUpdate)刻意保持UI线程.
> 如果非要保持UI线程,那全部用同步方法就行了.本库所有异步成多余的了」

> 「**我的要求就是本库(AttnSoft.AutoUpdate),要全程异步,不得阻碍宿主线程.**」

> 「评估下加.ConfigureAwait(false)的负面影响,没有的话就执行添加」

> 「如果采用方案1(StartUpdateAsync 包 Task.Run),上面说的 .ConfigureAwait(false) 就不用加了吧?」
> —— 我答「大部分对但不能省」，理由是库还有 `StartUpdateAsync` 之外的公开入口，用户接受：

> 「加吧,两个都要」

⇒ **目标**：库全程异步，宿主线程不被阻塞。手段＝`ConfigureAwait(false)`（管面）＋ 入口 `Task.Run`（管起点），**两者都要**。

收尾时另指了一处：「把那个要求写权限的修了吧」——指解压用 `FileAccess.ReadWrite` 打开只读 zip，已修，见第 1 节。

---

## 1. 已完成

### 1.1 代码（核心库，4 TFM 全生效）

| 文件 | 改动 |
|---|---|
| `UpdateApp.cs:50` | **`await Task.Run(() => Build().Invoke(Context)).ConfigureAwait(false)`** —— 入口交棒线程池，注释写了两个理由 |
| 核心库 12 个文件 | **29 处 `await` 全部加 `.ConfigureAwait(false)`**，`grep` 验证零遗漏 |
| `ZipCompressionStrategy.cs:155` | `FileAccess.ReadWrite` → **`FileAccess.Read`**（全仓仅此一处；紧邻的 `ZipArchiveMode.Read` 已说明该流只读） |
| `UpdateContext.cs:95`、`HttpClientDownloader.cs:31`、`WebClientDownloader.cs:27` | `DownloadStallTimeoutMs` 默认 **30_000 → 20_000**（用户当日指令「timeout 设为20s就行」） |

含 `await` 的 12 个文件及处数：`UpdateContextExtensions` 6、`HttpClientDownloader` 5、
`CheckUpdateMiddleware` 4、`ApplicationBuilder` 4、`UpgradMiddleware` 2、`DownloadMiddleware` 2、
`UpdateApp` 1、`HashCheckMiddleware` 1、`CompressMiddleware` 1、`CheckCompletionMiddleware` 1、
`BackupMiddleware` 1、`WebClientDownloader` 1。

> ⚠️ 我中途说过「28 处」，是加法算错，**实际 29 处**。

**不需要重新生成嵌入的 `Upgrade.exe`**：上述文件**没有一个**在 `AttnSoft.Upgrade.csproj:29-45`
的 `<Compile Include> Link` 列表里（已逐个比对）。`ZipCompressionStrategy.cs` 也不在。
git status 里那两个 exe 显示 M 是**上一轮**TLS 改造留下的，本轮未动。

### 1.2 文档（含清理与目标相悖的旧说法）

| 文件 | 改动 |
|---|---|
| `docs/active/HANDOVER-download-tls-timeout.md` §5.2 | **整节重写**。原「⚠️ 不要顺手加 `ConfigureAwait(false)`，这是事实上的特性」作废，改为记录现状态 + Post 实测表 |
| `docs/active/HANDOVER-stall-cancel-research.md` 坑 3 | 原「不要顺手加」标注作废；§6.1 调研任务标完成；§6.2 改为「探针保留、不进版本库，**别再按旧说法删**」 |
| `docs/active/plan.md` ④ | 原「不要顺手加」标注作废 |
| `docs/active/findings-stall-cancel.md` | 新建（开源对照调研交付物）；其中「我们约定不加 `ConfigureAwait(false)`」的措辞已改 |
| `README.md` | v4.0.0 加「库全程异步」条目 + **破坏性变更**说明；停滞默认值改 20000 |
| `AttnSoft.AutoUpdate.csproj` `PackageReleaseNotes` | 同上两段 |
| `docs/PROJECT_ANALYSIS.md` | 事件回调表下新增 **⚠️ 线程契约（4.0.0 起）** 说明块；3.8 停滞默认值改 20000 |
| `docs/REVIEW_FIX_LIST.md` | P3-4「缺少 ConfigureAwait(false)」→ ✅ 已修复 |

`.full-review/` 是评审快照，未改。**旁证**：`.full-review/02b-performance.md` 的 **H-7** 早就独立指出同一问题、
给了同一剂药（「库内所有 await 加 ConfigureAwait(false)…这是库代码的硬性要求」），并预言了
「宿主改用 `Task.Run` 发起 → `ChangProgress` 的 `Invoke` 反向阻塞线程池线程 → 真死锁」这条路径。

### 1.3 探针（用户指示：**保留、不进版本库**）

`_probe/`（net10.0）与 `_probe461/`（net461）新增：

- **`-1` 哨兵**（两边）：`DownloadStallTimeoutMs` 传 `-1` 即不赋值，用来验**类型默认值**。
  原探针总是显式赋值，**测不到默认值**。
- **`syncctx` 模式 / `M7_SyncCtx`**（两边）：装一个冒充 UI 线程的 `SynchronizationContext`，数它被 `Post` 几次。
  `Post` 转投线程池——否则在持有该上下文的线程上 `.Wait()` 会自锁。
- **`unzip` 模式**（net10）：解压只读 zip 的回归，**带反向对照**。
- `_probe461` 加了 `StartFullServer()`（完整发完包的服务端，区别于故意不发完的停滞服务端）与
  `using System.Threading.Tasks`。

---

## 2. 实测验收（2026-10-18，全部通过除注明外）

| 项 | 结果 |
|---|---|
| 核心库 Rebuild（4 TFM） | **135 警告 0 错误** ＝ 基线 |
| `AttnSoft.AutoUpdate.sln` | **146 警告 0 错误** ＝ 135（核心库）+ 11（其余项目），**无新增** |
| `ConfigureAwait` 覆盖 | `await` 29 处 / `ConfigureAwait(false)` 29 处，`grep` 无遗漏 |
| **net10 宿主线程归属** | `Post = 0`，进度与完成回调线程 ≠ 主线程、无上下文 ⇒ **通过** |
| **net461 直接 await** | `Post = 12` ⇒ **未通过**（见第 3 节 D-1） |
| **net461 经 `Task.Run`** | `Post = 0` ⇒ **通过**（证明入口交棒是 net461 的唯一廉价解） |
| 解压只读 zip | 对照组以 `ReadWrite` 打开 ⇒ 如预期抛 `UnauthorizedAccessException`；修复后 `Decompress` 成功，解出 2 文件、内容一致 ⇒ **通过** |
| 停滞超时·默认值 | net10 **20.0s** / net461 **20.0s** 报 `TimeoutException: …连续 20000 毫秒…`，半包清理 |
| 停滞超时·显式 8000 | net461 **8.0s**，判定「提前结束（未被服务端关连接拖着）」 |
| CancellationToken | net10 3.0s、net461 3/3 均报 `OperationCanceledException` 子类，半包清理 |
| 404 事件双触发 | net461 `OnDownloadException=1`（恰好一次） |
| 对宿主零侵略 | 组件跑过后裸 `HttpWebRequest` 仍失败；全局 `ServicePointManager.ServerCertificateValidationCallback` 全程 `null` |

> 探针日志里 M2 / M3 / M4 打 `[失败]` 是 `Try()` 的**命名约定**（用例名本身写「应失败」「应仍失败＝不外泄」），不是回归。

---

## 3. 两个必须知道的实测结论

### D-1 net461 光加 `ConfigureAwait(false)` **不够**

`WebClient` 内部用 `AsyncOperation` **自己**捕获并投递上下文，这发生在 `WebClient` 的代码里，
我们的 `ConfigureAwait(false)` 管不到它。实测 `Post` 12 次。

⇒ 这就是 `Task.Run` 必须存在的硬理由，不是「顺手加个保险」。
去掉 `StartUpdateAsync` 的 `Task.Run`，net461 在真 WinForms 宿主下**哈希与解压照旧回到 UI 线程执行**，界面照旧假死。

### D-2 `ConfigureAwait(false)` 不能被 `Task.Run` 取代

库的公开入口不止 `StartUpdateAsync`：

- **`FmUpdate.ShowUpdateInfo(ApplicationDelegate<UpdateContext> nextUpdate, ...)` 是 public**，
  库自带对话框就在按钮点击里 `next.Invoke(updateContext)`（`UI/WinForm/FmUpdate.cs:188`）
  **直接进管道**，完全绕过 `StartUpdateAsync`。
- 8 个中间件的 `InvokeAsync` 全 public；`FileDownloader.DownloadFileAsync`、
  `UpdateContextExtensions.GetVersionInfoFromOss` 也都是 public。

⇒ 两者分工：`ConfigureAwait(false)` 管「库内部任何 await 不主动要求回宿主上下文」（**面**，从哪进都成立）；
`Task.Run` 管「宿主线程连第一个 await 之前那一段都不跑」+ 让 `AsyncOperation` 捕获到 null（**起点**）。

### 破坏性变更（已写进 README + `PackageReleaseNotes`）

`OnDownloadProgressChanged` / `OnDownloadCompleted` / `OnDownloadException` / `OnUpdateException`
今后在**线程池线程**触发，不再回宿主 UI 线程。消费者须自行 `InvokeRequired` / `Invoke` 归位。

**仓内消费者全部已自我保护**（逐个查过）：`Examples/WinAppClient/FmUpdate.cs:143`、
`WinFormUpdate/FmUpdate.cs:154-161`、`WinFormUpdate/FmUpdate2.cs:145`、
`AttnSoft.AutoUpdate/UI/WinForm/FmUpdate.cs:147-150` 都有 `InvokeRequired`；
`Test/WinAppClient/Form1.cs:134-142` 与 `ConsoleUpdate` 的回调只 `Console.WriteLine`。
⇒ **仓内无一处被破坏**，但第三方若直接碰控件会抛跨线程异常。

---

## 4. 环境与命令

```bash
# 核心库 / 解决方案（基线：核心库 135 警告、sln 146 警告，均 0 错误）
dotnet build AttnSoft.AutoUpdate -t:Rebuild
dotnet build AttnSoft.AutoUpdate.sln

# 探针（保留，不进版本库；提交时别 git add）
dotnet build _probe/_probe.csproj -v q --nologo
dotnet run --project _probe/_probe.csproj --no-build -- syncctx        # 宿主线程归属
dotnet run --project _probe/_probe.csproj --no-build -- unzip          # 解压只读包回归
dotnet run --project _probe/_probe.csproj --no-build -- stall 30 -1    # 停滞·默认值(-1=不赋值)
dotnet run --project _probe/_probe.csproj --no-build -- cancel

dotnet build _probe461/_probe461.csproj -v q --nologo
./_probe461/bin/Debug/net461/probe461.exe "E:/APP/AttnSoft/AttnSoft.AutoUpdate/_probe/probe.pfx"
#   net461 探针必须直接跑 exe，dotnet run 对 net461 不可靠
```

本轮**未**重新生成嵌入 exe，因此不需要 `vswhere` 那条 PATH。若将来改动牵动 Link 列表文件，
见 HANDOVER-download-tls-timeout.md 第 8 节。

---

## 5. 已知坑（本轮新增/确认的）

1. **控制台探针测不出线程归属**。控制台 `SynchronizationContext.Current` 本就是 null，改前改后都在线程池，
   看不出差别。**必须装一个冒充 UI 的上下文**再测（见 `syncctx` / `M7_SyncCtx`）。
2. **判据是 `PostCount`，不是线程号**。测试用的假上下文 `Post` 转投线程池，所以「回调线程 ≠ 主线程」
   在投递发生时也成立，会误导。只有 `PostCount` 能区分。
3. **假上下文的 `Post` 必须转投线程池**，否则在持有它的线程上 `.Wait()` 直接自锁，探针挂住不出结果。
4. **探针自己的 `await` 也要 `ConfigureAwait(false)`**，否则那一次 `Post` 是探针造成的，会被误读成库的。
5. **`gh api` 返回 snake_case（`stargazers_count`），`gh search --json` 返回 camelCase，
   且 archived 字段叫 `isArchived`**。混用得到 `null` 而不报错——交接文档原来的 `archived` 就是这么错的。
6. 沿用上一轮：`#if !HAS_MEL` 不能改成 `#if NETFRAMEWORK`（CS0266）；删 `_probe*/bin|obj` 报
   `Device or resource busy` 先 `dotnet build-server shutdown`；Bash heredoc 写 C# 会被单引号打断，用 Write 工具。

---

## 6. 还挂着的事（按建议优先级）

1. **`CancellationToken` 是断的**——`UpdateContext` / `UpdateApp` 上**没有** CT 属性，
   `DownloadMiddleware.cs:37` 调用 `DownloadFileAsync` 时**不传** ct，而消费者从不自己 `new FileDownloader()`。
   ⇒ **真实消费者根本取消不了正在进行的下载**，上一轮做的「取消异常归一」在线上走不到，目前只有探针用得到。
   修法很小：`UpdateContext` 加 `CancellationToken` 属性 + `DownloadMiddleware` 传下去。
2. **哈希与解压仍无进度、无取消**。两者现在跑在线程池（不再卡 UI），但：
   `HashAlgorithmBase.cs:9-23` 是同步 `ComputeHash(Stream)`（流式读，内存没问题）；
   `ZipCompressionStrategy.Decompress`（`:132`）是同步逐 entry 循环。
   ⇒ 宿主界面在下载完到安装结束之间会停在 100% 不动；且即使打通 ct，这两处也取消不了。
3. **P0-6 哈希重算**：`DifferentialCore.cs:141` 的 `HandleDeleteList` 把哈希写在内层 lambda 里，
   每个本地文件被重算 K 次全文件 SHA256。`.full-review` 记的实测：30000 文件 / K=50 →
   读盘 39.06 GB、183.30 秒，占该场景 85%。**这才是哈希真正的窟窿**，本轮未碰，也未重新实测。
4. **`findings-stall-cancel.md` 第 5 节的 A–E 五个选项用户还没选**（D1 net461 看门狗 / D2 取消归一
   要不要照 CKAN 重写）。我的倾向是 **B + E**（改注释措辞 + 照 bezzad 补一行
   `readCts.Token.Register(contentStream.Close)` 兜底）。**改代码前必须先问用户。**
5. **git 至今零提交**。改动文件 20+、两份二进制 exe，外加未跟踪的 `docs/`、`Test/`、`WinFormUpdate/`、
   `ConsoleUpdate/`、`示例演示/`、`CLAUDE.md`、`NuGet.Config`、`.full-review/`、`imgs/` 等。
   **提交前要和用户一起定哪些进版本库**。`_probe*/` 按用户指示**不进**（建议写进 `.gitignore`）。
6. **net461 的解压路径本轮没单独跑过**。改的 `:155` 不在任何 `#if` 分支里、net461 编同一份代码、
   Win32 语义相同，但实事求是：只在 net10 上验过。
7. 小项（只报告，未动）：
   - `UI/WinForm/FmUpdate.cs` 的 `ChangProgress` / `DownloadComplet` **全仓无人调用**，是死代码。
   - `StorageManager.cs:72` 的 `$"generalupdate_{DateTime.Now:yyyy-MM-dd}_{name}"` 在非公历区域
     （th-TH / ar-SA / zh-TW）下年份数字会变；日志时间戳同理。纯命名/显示层面，既有问题。
   - `ProcessHelper.cs:34,67` 的 `WaitForExit(5000)` 现在落在线程池线程上，不再碰宿主；
     真要异步化 net461 得用 `Exited` + `TaskCompletionSource`（`WaitForExitAsync` 是 .NET 5+）。

---

## 7. 与用户协作的注意事项

- 全局 CLAUDE.md：**质疑/询问/问为什么/问怎么解决时只找原因给方案，未经批准不准改代码**；
  改文件前确认在 CWD 之下；实事求是不准说谎。
- 他的工程判断力很强、话少、决策快。本轮的两次关键推动都是他一句话说清的：
  「UI 端会自己处理 InvokeRequired，无需本库刻意保持 UI 线程」和「我的要求就是全程异步、不得阻碍宿主线程」。
  他提的是**契约归属**层面的判断（谁该负责什么），别在实现细节上绕。
- 他会**主动质疑「两个方案是不是重复了」**（问「包了 Task.Run 那 ConfigureAwait 是不是就不用加了」）。
  这种问题要**答机制、给反例**（`FmUpdate.ShowUpdateInfo` 那条绕过入口的路），不要只说「都要」。
- 他不懂 TLS/证书细节但判断力强，倾向把范围砍到最小。别过度设计。
- 探针目录他明确要**保留**且**不进版本库**——与旧交接文档「提交前要删」相反，已就地更正，**别再删**。
- 长期记忆：`user_decision_style.md`（要代价和出路不要说教）、`project_tls_default.md`、
  `project_logging_refactor.md`、`project_probe_assets.md`（探针去留）。
