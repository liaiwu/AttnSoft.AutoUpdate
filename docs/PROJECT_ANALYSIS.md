# AttnSoft.AutoUpdate 项目分析文档

> 版本: 4.0.0 | 最后更新: 2026-10-26 | 作者: LAW
>
> **分析范围**（实测行数）: `AttnSoft.AutoUpdate/` 3662 行 C#（55 文件）+ `AttnSoft.Upgrade/` 剔除 BZip2 移植后 1429 行（其中 `Differential/Binary/BinaryHandler.cs` 654 行）+ `Examples/` 1574 行（43 文件）= **6665 行**
>
> **未纳入**:
> - `AttnSoft.Upgrade/Differential/Binary/BZip2*.cs` 共 2829 行（`BZip2OutputStream` 1737、`BZip2InputStream` 895、`StrangeCRC` 99、`BZip2Constants` 84、`IChecksum` 14）—— libbzip2 的 C# 移植。只讲它在 patch 格式里的位置（§9），不逐行。
> - `Test/` 5426 行 —— 未跟踪的另一套宿主 + 服务端样例，与 `Examples/` 内容重叠，不是组件自身代码。
> - `_probes/` 2367 行 —— 已进 `.gitignore` 的验证工装。本文只在结论需要处引用其存在与跑法，不分析实现。
> - 不参与编译的死文件（`UI/WinForm/`、`Strategys/`、`Common/JsonContext/`、`Common/Object/`、`Examples/WinAppClient/Shared/`）—— 见 §12，只讲「为什么留着、为什么排除」。
>
> **深度档位**: 全貌（纳入 < 10K 行）—— 逐模块讲逻辑：入口、关键判断条件、数据在每一步怎么变、边界情况。
>
> 用法与配置项见 [README.md](../README.md)，变更历史见 [docs/CHANGELOG.md](CHANGELOG.md)，日志的六种接入方式见 [docs/LOGGING.md](LOGGING.md)。本文讲**当前实现了什么、内部逻辑怎么走的**。

---

## 1. 项目概览

**AttnSoft.AutoUpdate** 是一个 .NET 应用自动升级组件。宿主进程负责「取版本信息 → 下载 → 校验 → 解压」，然后把安装交给一个独立的 `Upgrade.exe` 进程去做，自己退出；`Upgrade.exe` 装完再把主程序拉回来。分成两个进程的根本原因是**主程序自己的文件不能在自己运行时被替换**。

### 1.1 结构地图

```
AttnSoft.AutoUpdate.sln
├── AttnSoft.AutoUpdate/        核心库（NuGet 包，多目标）
│   ├── UpdateApp.cs            入口，继承 ApplicationBuilder
│   ├── UpdateContext.cs        上下文：配置 + 事件字段 + DI 容器
│   ├── UpdateContextExtensions.cs   两条取版本通道（OSS / WebApi）
│   ├── VersionInfo.cs          版本清单契约
│   ├── Application/            中间件管道基础设施
│   ├── Middlewares/            8 个中间件
│   ├── Log/                    UpdateLog 门面 + 三个 sink + MEL shim
│   ├── Common/                 下载、压缩、哈希、文件、进程、JSON
│   └── Upgrade/{AOT,Framework}/Upgrade.exe   内嵌资源（两份预编译产物）
├── AttnSoft.Upgrade/           升级执行器（编译成 Upgrade.exe）
│   ├── Program.cs              进程入口
│   ├── UpgradApp.cs            安装主流程
│   ├── UpgradContext.cs        命令行参数 + newVersionInfo.json
│   ├── Differential/           bsdiff40 差分引擎
│   └── FileBasic/FileBusyRetry.cs   被锁文件重试
└── Examples/
    ├── WinAppClient/           WinForms 宿主（net6.0-windows，项目引用）
    ├── ConsoleUpdate/          控制台宿主（net10.0，NuGet 包引用 4.0.0）
    └── Server/                 ASP.NET Core 服务端样例（net8.0，不引用核心库）
```

**关键结构事实**：`AttnSoft.Upgrade` **不引用** `AttnSoft.AutoUpdate`。它通过 16 条 `<Compile Include>` 把核心库的源文件直接链进自己的编译单元（`AttnSoft.Upgrade/AttnSoft.Upgrade.csproj:29-45`），从而做到零外部依赖、可 AOT。详见 §4。

### 1.2 构建单元

| 项目 | 文件 | TargetFrameworks | 输出 | 可发布 |
|------|------|------------------|------|--------|
| AttnSoft.AutoUpdate | `AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj` | `net461;net6.0;net8.0;net10.0`（`:5`） | Library + NuGet 包 4.0.0 | 是 |
| AttnSoft.Upgrade | `AttnSoft.Upgrade/AttnSoft.Upgrade.csproj` | `net461;net10.0`（`:5`） | Exe，`AssemblyName=Upgrade` | 否（作为资源嵌入核心库） |
| Examples/WinAppClient | `Examples/WinAppClient/WinAppClient.csproj` | `net6.0-windows`（`:5`） | WinForms Exe | 否 |
| Examples/ConsoleUpdate | `Examples/ConsoleUpdate/ConsoleUpdate.csproj` | `net10.0`（`:5`） | Exe | 否 |
| Examples/Server | `Examples/Server/ServerSample.csproj` | `net8.0`，`Sdk.Web` | Web | 否 |

### 1.3 构建矩阵：四个 TFM 的差别在哪

核心库四个目标共用一份源码，差别全部来自条件编译与 csproj 条件项：

| 维度 | net461 | net6.0 | net8.0 / net10.0 |
|------|--------|--------|------------------|
| 下载器实现 | `WebClientDownloader.cs`（`#if NETFRAMEWORK`，`:8`） | `HttpClientDownloader.cs`（`#if !NETFRAMEWORK`，`:9`） | 同 net6.0 |
| JSON | Newtonsoft.Json 13.0.3 + 手写 `VersionConverter`（`DefaultJsonConvert.cs:2-47`） | System.Text.Json + 源生成 `JsonSerializerContext` | 同 net6.0 |
| `Microsoft.Extensions.*` 版本 | Abstractions **3.1.32**（`:78`） | **8.0.0**（`:91-93`） | **10.0.0**（`:96-98`） |
| DI 容器 | 手写 `ServiceCollection`（`ApplicationServiceCollection.cs:11-64`） | `Microsoft.Extensions.DependencyInjection` + `ActivatorUtilities`（`ApplicationBuilder.cs:141`） | 同 net6.0 |
| 内嵌 `Upgrade.exe` | `Upgrade/Framework/Upgrade.exe`（`:52-54`） | `Upgrade/AOT/Upgrade.exe`（`:55-57`） | 同 net6.0 |
| `OperatingSystem.IsWindows()` | 不可用（4.7.1+ 才有），直接 `return true`（`ProcessHelper.cs:162-170`） | 可用 | 可用 |
| `UpdateLogExtensions.UseMicrosoftLogging` | 不编译（`UpdateLogExtensions.cs:1` 是 `#if !NETFRAMEWORK`） | 可用 | 可用 |

**依赖版本为什么这么切**（三处都是踩出来的，csproj 注释里写明了）：

- `net461` 用 Abstractions **3.1.32** 而不是 8.x：`Abstractions 8.x 起最低只到 net462`，而本项目要 net461；3.1.32 走 netstandard2.0 资产且零依赖，`ILogger / ILoggerFactory / LogLevel / EventId` 的成员与 8.0.2 逐行相同（`AttnSoft.AutoUpdate.csproj:75-77`）。
- `net6.0` 用 **8.0.0** 而不是 10.0.0：`10.x 包族不带 net6.0 资产，会退化到 netstandard2.0 并报 "doesn't support net6.0"`；8.0.x 是仍带 net6.0 原生资产的最高版本（`:88-89`）。
- 四个目标**都**定义 `HAS_MEL`（`:84-86`），所以核心库一律用真 MEL 类型；`Log/MelShim.cs` 的兼容定义只编进零依赖的 `Upgrade.exe`。这条是 4.0.0 日志重构的核心约束，见 §7。

⚠️ 目标框架列表在 4.0.0 变了：现在是 `net461;net6.0;net8.0;net10.0`。旧版分析文档写的 `net6.0-windows` 已不存在（提交 `cbf2904 添加.net8.0支持`、`2740a77 移除netstandard2.0`）。**没有任何目标带 `-windows` 后缀**，所以 `TargetPlatformIdentifier` 全为空、`WINDOWS` 常量在四个目标上都不成立——历史上挂在 `#if WINDOWS` 里的 `Verb = "runas"` 提权代码从未编译进任何发布过的包，v4.0.0 删掉它是零行为变更。现在全仓 `#if WINDOWS` 零命中（已实测）。

---

## 2. 进程边界契约

这是整个组件最容易坏、也最容易被忽略的一层。**三个进程、两次交接、三种介质**。按「读者多快需要它」排在实现细节之前。

```
┌───────────────── 宿主进程（核心库在此运行）─────────────────┐
│ myUpdateApp.StartUpdate()                                    │
│   → UpdateApp.StartUpdateAsync()  → Task.Run(管道)           │
│                                                              │
│ ①CheckCompletion  命令行有 "AttnSoft.AutoUpdate.Successful"?  │
│                   → 触发 OnUpdateCompleted                    │
│ ②CheckUpdate      取版本信息 → 无新版本则 return（短路）      │
│ ③Backup           app-<ClientVersion>/ 全量备份              │
│ ④Download         升级包 → %TEMP%\generalupdate_<date>_main_temp\ │
│ ⑤HashCheck        SHA256 比对 VersionInfo.Hash               │
│ ⑥Decompress       解压 → %TEMP%\generalupdate_<date>_patchs\  │
│ ⑦Upgrad           从程序集资源释放 Upgrade.exe 到 AppPath     │
│ ⑧StartUpgrad      写 newVersionInfo.json → Process.Start     │
│                   → Environment.Exit(0)  ← 宿主在这里终止     │
└──────────────────────────────────────────────────────────────┘
                    │ 命令行 3 参数 + 一个 JSON 文件
                    ▼
┌───────────────── Upgrade.exe 进程 ───────────────────────────┐
│ Program.Main:  Category="Upgrade", MinimumLevel=Debug,       │
│                Sink=FileUpdateLogger(<安装目录>/upgrade_logs/)│
│ KillAllInDir(AppPath)  ← 杀掉应用目录所有进程（含宿主残留）   │
│ DifferentialCore.Dirty(app, patch, backup)  ← 差分安装        │
│ Version.json 落地（由 newVersionInfo.json 改名）              │
│ StartApp(true) → Process.Start(主程序, "AttnSoft...Successful")│
│ Clear(BackupPath)  ← 成功才清备份                             │
│ KillSelf() → Process.GetCurrentProcess().Kill()               │
└──────────────────────────────────────────────────────────────┘
                    │
                    ▼
        主程序重新启动，命令行带成功标记 → ① 触发 OnUpdateCompleted
```

### 2.1 三种交接介质

| 介质 | 写方 | 读方 | 内容 |
|------|------|------|------|
| 命令行 | `StartUpgradMiddleware.ExeUpdateAsync`（`:65-73`，经 `Utils.BuildArguments` 转义） | `UpgradContext` 构造器（`:19-47`） | `--appPath`、`--backupPath`、`--patchPath`，三个都必填，缺一个抛 `ArgumentNullException` |
| `<AppPath>/newVersionInfo.json` | `StartUpgradMiddleware:58-62`（序列化整个 `VersionInfo`） | `UpgradContext:49-66` | 版本信息 + `StartAppCmd` + 三张黑名单。不存在或为空即抛 |
| 命令行参数 `AttnSoft.AutoUpdate.Successful` | `UpgradApp.StartApp`（`:74`） | `CheckCompletionMiddleware.CheckIsCompletion`（`:28`） | 升级成功标记。缺它则 `OnUpdateCompleted` 永不触发 |

`Utils.BuildArguments` → `PasteArguments.AppendArgument`（`Common/Utils.cs:32-102`）是 Windows 命令行引号/反斜杠转义的完整实现（注释直接引了 MSVC 的解析规则），路径含空格或引号时靠它。

### 2.2 三条必须知道的语义

**一、`Environment.Exit(0)` 写在库代码里**（`StartUpgradMiddleware.cs:98`）。升级器一旦成功启动，宿主进程立刻终止，宿主没有机会做任何收尾。这意味着：`Upgrade.exe` 启动失败 → 宿主还活着，走 `OnUpdateException`；`Upgrade.exe` 启动成功后自己崩了 → 宿主已经没了，**只有 `Upgrade.exe` 能把主程序拉回来**。

**二、所以安装失败也要重启主程序**（`Program.cs:37-46`）。`catch` 里调 `upgradApp.StartApp(false)`：不带成功标记、不清备份（`UpgradApp.cs:83` 的 `if (!succeeded) return;` 把备份留给回滚）。唯一救不了的情况是 `new UpgradApp()` 本身构造失败——此时 `upgradApp` 为 null，而 `StartAppCmd` 只存在于 `newVersionInfo.json` 里，不知道该启动谁（`Program.cs:25` 注释）。

**三、成功日志必须排在 `KillSelf()` 之前**。`KillSelf` 是 `Process.Kill()`，缓冲区里未刷出的日志随之丢失。它原先写在 `StartApp(true)` 里、排在成功日志之前 ⇒ 成功日志永远落不了盘，「装成功了」和「装到一半崩了」在日志里只剩「Critical 在不在」这一条区别。现在 `KillSelf()` 被移到 `Program.cs:35`，排在 `UpdateLog.Information("Installation is complete.")` 之后（`:33-35` 注释记录了这件事）。

### 2.3 这条边界上的安全检查与已知缺口

- `StartAppCmd` 来自服务端 JSON，被 `StartUpgradMiddleware:47-56` 拦一道：含 `\`、`/` 或 `..` 即抛 `SecurityException`。所以它只能是纯文件名，不能带路径。
- **未修**（据 `docs/active/HANDOVER-4.0.0-pack-and-changelog.md` 待办 #7）：`Upgrade.exe` 被写进 `AppPath` 且全流程不删除，它的两个输入（命令行 + `newVersionInfo.json`）完全无认证。任何能写这两个文件的人即可让 `Upgrade.exe` 以宿主权限执行任意文件操作。本文只转述该待办的状态，未独立验证可利用性。

---

## 3. 中间件管道

**设计模式**: 仿 ASP.NET Core 的中间件管道（`Application/ApplicationBuilder.cs`）。

### 3.1 基础设施

**`ApplicationBuilder<TContext>`** — `Application/ApplicationBuilder.cs:22`

| 成员 | 说明 |
|------|------|
| `middlewares: List<Func<ApplicationDelegate<TContext>, ApplicationDelegate<TContext>>>` | 注册顺序 = 执行顺序 |
| `Build()` | **倒序组装**：`for (i = Count-1; i >= 0; i--) handler = middlewares[i](handler)`（`:70-73`），从 `fallbackHandler`（空 Task）往回包 |
| `Use<TMiddleware>()` | 从 DI 取实例后包进管道。net461 走 `GetService<TMiddleware>()`，net6+ 走 `ActivatorUtilities.GetServiceOrCreateInstance`（`:138-142`） |
| `When(predicate, ...)` | 条件分支，两个重载：直接给 handler，或给 `Action<ApplicationBuilder>` 建子管道（`:93-129`） |
| `New()` | 复制一个空管道供 `When` 建分支用（`:82-85`） |

**`IApplicationMiddleware<TContext>`** — `Application/IApplicationMiddleware.cs:9`，只有一个方法 `Task InvokeAsync(ApplicationDelegate<TContext> next, TContext context)`。

**短路语义**：中间件不调 `next(context)` 就是终止整条管道，且不算失败。管道里三处靠这个终止流程：`CheckUpdateMiddleware` 取不到版本信息（`:26-30`）或无新版本（`:32-36`）、`HashCheckMiddleware` 校验失败（`:22-26`）、`DownloadMiddleware` 下载失败（`:39-45`）。

### 3.2 八环顺序与职责

注册在 `UpdateApp.CreateBuilder`（`UpdateApp.cs:31-38`），实现在 `UpdateContext` 构造器里逐个 `AddSingleton`（`UpdateContext.cs:49-56`）：

| # | 接口 | 实现 | 职责 | 失败时 |
|---|------|------|------|--------|
| 1 | `ICheckCompletion` | `CheckCompletionMiddleware` | 扫命令行找成功标记，有则触发 `OnUpdateCompleted` | — |
| 2 | `ICheckUpdate` | `CheckUpdateMiddleware` | 调 `OnGetUpdateVersionInfo`（未设则默认走 OSS）→ `GetUpdateVersion` 挑版本 → 触发 `OnFindNewVersion` | null → `OnUpdateException` 并 return |
| 3 | `IBackup` | `BackupMiddleware` | 备份目录 = `AppPath/app-<ClientVersion>`；把 `UpdateVersion.SkipDirectorys` 加进黑名单；全量备份 | 未兜异常 |
| 4 | `IDownload` | `DownloadMiddleware` | 解析包名 → `FileDownloader.DownloadFileAsync` → 三个下载事件转发给 context | catch → `Error` + `OnUpdateException` + **return** |
| 5 | `IHashCheck` | `HashCheckMiddleware` | `Hash` 非空时算 SHA256 比对（大小写不敏感） | 不匹配 → `OnUpdateException` + return |
| 6 | `IDecompress` | `DecompressMiddleware` | 解压到 `StorageManager.GetTempDirectory()`（默认名 `patchs`） | 包文件不存在 → 抛 `FileNotFoundException` |
| 7 | `IUpgrad` | `UpgradMiddleware` | 释放内嵌 `Upgrade.exe` 到 `AppPath`；先杀残留同名进程 | catch → `Error` + **rethrow** |
| 8 | `IStartUpgrad` | `StartUpgradMiddleware` | `OnBeforeInstall` → 写 JSON → `Process.Start` → `Environment.Exit(0)` | 各分支 → `OnUpdateException` |

**第 4 环的 return 是承重的**（`DownloadMiddleware.cs:39-45`）：下载失败绝不能继续 `next`，否则半个升级包会被当成有效内容一路解压、安装下去。下载器自己已经删了半包（§6），这里再拦一层。

**第 7 环有回退分支**（`UpgradMiddleware.cs:55-82`）：内嵌资源取不到时（`GetManifestResourceStream` 返回 null），改从 `patchPath` 里按 `Upgrade` / `Upgrade.exe` / `Upgrade.dll` / `Upgrade.deps.json` / `Upgrade.runtimeconfig.json` 五个名字逐个搬。也就是**升级包可以自带升级器**，覆盖内嵌那份。

### 3.3 `OnFindNewVersion` 把 `next` 交给宿主

`CheckUpdateMiddleware:39-46`：

```csharp
if (context.OnFindNewVersion != null)
    await context.OnFindNewVersion(next, context);   // next 作为参数交给宿主
else
    await next(context);
```

`OnFindNewVersion` 的类型是 `Func<ApplicationDelegate<UpdateContext>, UpdateContext, Task>`（`UpdateContext.cs:24`）——**第一个参数 `next` 就是「继续往下装」的把手**。宿主可以：

- 直接 `await next(context)` → 自动升级；
- 把 `next` 存起来，等用户点「立即更新」再调 → 手动更新（`Examples/WinAppClient/FmUpdate.cs:86-87` 存、`:184-187` 调，见 §13）；
- 不调 → 本次升级作废。

这是「手动 vs 自动」的唯一机制，没有别的开关。

### 3.4 整条管道交棒线程池

`UpdateApp.StartUpdateAsync`（`:46-65`）用 `await Task.Run(() => Build().Invoke(Context)).ConfigureAwait(false)`。`:50-57` 的注释给了两个理由，并标明现在只剩一个还成立：

1. `async` 方法在第一个 `await` 之前必然同步跑在调用方线程上（CLR 语义），不包这层，管道开头那段还在宿主 UI 线程上；
2. ~~net461 的 `WebClient` 内部 `AsyncOperation` 会自己捕获上下文，在宿主 UI 线程上调用会把进度与完成投递回去（实测 Post 12 次）~~ —— 现已换成 `HttpWebRequest` + 全程 `ConfigureAwait(false)`，不再投递（实测 Post 0 次），**这一层现在只由理由 1 支撑**。

消费者的 `await` 仍回到他们自己的上下文，用法不变。异常在 `:60-64` 统一兜：`UpdateLog.Error` + `Context.OnUpdateException?.Invoke(ex)`。

---

## 4. Upgrade.exe 的构建：源码链接而非项目引用

`AttnSoft.Upgrade` 要满足两个约束：AOT 编译（`AttnSoft.Upgrade.csproj:15-17`，`PublishAot=true` 只对 net10.0）和零外部依赖。引用核心库会带进 `Microsoft.Extensions.*`、Newtonsoft、`System.Text.Json` 一整串，AOT 下裁剪麻烦且包体膨胀。做法是把需要的 16 个源文件直接链进来（`:29-45`）：

```
BlackListManager.cs   ComparisonResult.cs   FileNode.cs   StorageManager.cs
HashAlgorithmBase.cs  HashAlgorithmService.cs  Sha256HashAlgorithm.cs
DefaultJsonConvert.cs IJsonConvert.cs
VersionInfoJsonContext.cs（Link 自 JsonContent/）
JsonPropertyNameAttribute.cs
MelShim.cs  TraceUpdateLogger.cs  UpdateLog.cs  FileUpdateLogger.cs
ProcessHelper.cs
VersionInfo.cs
```

**由此产生的三个后果**：

1. **`MelShim.cs` 只在 Upgrade.exe 里生效**。Upgrade 的 csproj 不定义 `HAS_MEL`，所以 `#if !HAS_MEL`（`Log/MelShim.cs:1`）为真，它自带一份 `LogLevel` / `EventId` / `ILogger`；核心库四目标都定义了 `HAS_MEL`（核心库 csproj `:84-86`），用的是真 MEL 类型。宿主自己引 MEL 时不会撞名 CS0433——因为 shim 类型不在发布的包里（核心库 csproj `:82-83` 注释）。
2. **Upgrade.exe 需要自己补 `FileNodesJsonContext`**。`DifferentialCore.cs:3` 用 `using GeneralUpdate.Common.JsonContext;`、`:132` 用 `FileNodesJsonContext.Default.ListFileNode`，而核心库那份在 `Common/JsonContext/` 下被排除编译（§12），所以 Upgrade 自带 `AttnSoft.Upgrade/Objects/FileNodesJsonContext.cs`。
3. **改核心库这些文件会同时改两个产物**。`StorageManager`、`BlackListManager`、`ProcessHelper`、`FileNode` 等是两边共用的，改一处两边都变——这是省事的来源，也是回归风险所在。

**两份产物怎么生成**（`:11-14` 注释）：

```
net10.0 → dotnet publish -f net10.0 -r win-x64  → AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe
net461  → dotnet build   -f net461              → AttnSoft.AutoUpdate/Upgrade/Framework/Upgrade.exe
```

两份 exe 是核心库的 `EmbeddedResource`，按 `TargetFrameworkIdentifier` 分流（核心库 csproj `:52-57`）。运行时靠 `Assembly.GetManifestResourceStream` 取，资源名分别是 `AttnSoft.AutoUpdate.Upgrade.Framework.Upgrade.exe` 和 `...AOT.Upgrade.exe`（`UpgradMiddleware.cs:23`、`:26`）。

⚠️ `UpgradMiddleware.cs:26` 在非 Framework 目标上无条件取 AOT 那份（win-x64 PE），只有扩展名按 `OperatingSystem.IsWindows()` 分。所以 **Linux 升级链路是断的**（据交接文档待办 #6，未修，本文未实测）。

---

## 5. 版本信息契约与两条取版本通道

### 5.1 `VersionInfo` — `VersionInfo.cs:6`

15 个属性，全部带 `[JsonPropertyName]`（PascalCase 键名，与 net461 下 Newtonsoft 的属性名匹配口径一致）：

| 属性 | 类型 | JSON 键 | 作用 |
|------|------|---------|------|
| `RecordId` | `int` | `RecordId` | 服务端记录 ID，默认 0 |
| `Version` | `Version?` | `Version` | 目标版本 |
| `ReleaseDate` | `DateTime?` | `ReleaseDate` | — |
| `Url` | `string` | `Url` | 升级包地址（非空声明但可为 null，见 §16） |
| `Hash` | `string?` | `Hash` | 升级包 SHA256。**空则跳过校验**（`HashCheckMiddleware.cs:18`） |
| `StartAppCmd` | `string?` | `StartAppCmd` | 升级后启动的主程序名，不带路径（被 §2.3 的遍历检查约束） |
| `RequiredMinVersion` | `string?` | `RequiredMinVersion` | 低于此版本不能直接升上来 |
| `IsForcibly` | `bool` | `IsForcibly` | 强制更新（示例里用来自动模拟「立即更新」点击） |
| `CanSkip` | `bool` | `CanSkip` | 是否可跳过 |
| `Desc` | `string?` | `Desc` | 更新描述 |
| `UpdateLogUrl` | `string` | `UpdateLogUrl` | 更新日志地址 |
| `BlackFormats` | `string[]` | **`BlackFormats`** | 追加进黑名单扩展名 |
| `BlackFiles` | `string[]` | `BlackFiles` | 追加进黑名单文件名 |
| `SkipDirectorys` | `string[]` | `SkipDirectorys` | 追加进跳过目录 |
| `SkipVersion` | `Version?` | `SkipVersion` | 用户跳过到哪个版本，只存本地 |

`JsonPropertyNameAttribute.cs` 是给 net461 的空垫片（`internal sealed`，`:8-11`）——net461 下 Newtonsoft 不认它，按属性名匹配；因为属性名与键名同为 PascalCase，两边结果一致。

### 5.2 两条通道

`UpdateContextExtensions`（`:10`）提供两个 `Use*`，都是把 `context.OnGetUpdateVersionInfo` 指向一个静态方法：

| | `UseOss()`（`:12`） | `UseWebApi()`（`:44`） |
|---|---|---|
| 方法 | `GetVersionInfoFromOss`（`:17`） | `GetVersionInfoFroWebApi`（`:49`，注意拼写 Fro） |
| HTTP | GET `UpdateUrl` | POST `UpdateUrl`，体 `{"Version":"<ClientVersion>","AppKey":"<AppSecretKey>"}` |
| Content-Type | — | `application/json; charset=utf-8` |
| Accept | — | `text/html, application/xhtml+xml, */*` |
| 反序列化目标 | `VersionInfoList`（= `List<VersionInfo>`，**JSON 必须是数组**） | 同 |

Content-Type 带 `charset` 是有原因的（`:55-56` 注释）：改造前 net6+ 用 `StringContent(..., Encoding.UTF8, ...)` 出来的就是 `application/json; charset=utf-8`，只写 `application/json` 会让按精确 media type 匹配的服务端回 415。

**失败一律返回 null，不抛出**（`:31-37`、`:69-73`）。注释点名了依赖方：`宿主靠 null 走备用 URL 兜底（AttnSoft.WinStart 实测依赖此语义）`。并且 **catch 里不触发 `OnUpdateException`** —— `CheckUpdateMiddleware` 的 null 分支会触发一次（`:28`），这里再触发就是两次。这是一条硬契约。

超时口径与下载升级包共用 `DownloadStallTimeoutMs`（`:76-79`）：版本信息只有几 KB，「连续 N 毫秒收不到数据」与「N 毫秒内没完成」观测上等价，不必再加一个开关。

### 5.3 `GetUpdateVersion` 的挑选算法

`UpdateApp.cs:72-100`。输入是服务端返回的全部版本 + context，输出是要升到的那一个（或 null）：

1. 按 `Version` **降序**排；
2. 从最大版本往下遍历，`verinfo.Version > clientVersion` 才考虑，否则 `break`（降序下后面的更小，不必再看）；
3. 若 `RequiredMinVersion` 非空且 `clientVersion < RequiredMinVersion` → `continue`（跳过这个版本，试更小的）；
4. 若 `skipVersion == verinfo.Version` → `continue`（用户跳过过）；
5. 第一个通过全部检查的即返回。

`skipVersion` 来自本地 `Version.json`（`context.LocalVerManager.GetVersionInfo()?.SkipVersion`），`clientVersion` 优先取本地 `Version.json` 的 `Version`，取不到才回落到 `Assembly.GetEntryAssembly().GetName().Version`（`UpdateContext.cs:98-120`）。

`UpdateContext.SkipVersion()`（`:136-146`）把 `UpdateVersion.Version` 写进本地 `Version.json` 的 `SkipVersion` 字段——即「跳过当前要推的这一个版本」。

### 5.4 明文传输警告为什么挂在 URL scheme 上

`WarnIfInsecureTransport`（`:83-93`）在两条通道开头各调一次，按 `Uri.Scheme` 是不是 `https` 出两种 Warning。`:81-82` 的注释解释了为什么不挂在证书回调里：**证书回调只在 TLS 握手时触发，`http://` 下永不执行，挂在那里等于永远不响**。

警告内容直说了组件的既有默认：禁用服务器证书校验。这条默认是用户确认过的设计（见 §6.4），不是待修的 bug。

---

## 6. 下载层：停滞超时

同名 `FileDownloader` 两个实现，靠 `#if NETFRAMEWORK` / `#if !NETFRAMEWORK` 分流，公开 API 完全一致（三个事件 + `DownloadStallTimeoutMs` + `DownloadFileAsync` / `GetDataAsync` / `PostDataAsync`）。这是本次改动最重的一块。

| 文件 | 生效目标 | 底层 |
|------|----------|------|
| `Common/Download/HttpClientDownloader.cs:17` | net6.0 / net8.0 / net10.0 | `HttpClient` |
| `Common/Download/WebClientDownloader.cs:15` | net461 | `HttpWebRequest`（**不是** `WebClient`） |

### 6.1 为什么是「停滞」而不是「总时长」

`UpdateContext.DownloadStallTimeoutMs` 默认 30000，0 = 不启用（`:92-95`）。注释写明了取舍：`只限停滞，不设总时长上限——慢链路下大包会被总时长误杀`。

`GetDataAsync` / `PostDataAsync` 走的是**总时限**而非每读计时，两边口径一致，理由分别是：net6+ 侧响应体只有几 KB，两种口径观测上等价，而总时限是 `HttpClient.Timeout` 的原生能力（`HttpClientDownloader.cs:165-167`）；net461 侧 POST 挂死多半发生在「请求已发出、服务端不回响应」，那时请求体早发完了，盯每次读只会让计时到点触发，绕一圈还是总时限（`WebClientDownloader.cs:194-197`）。

### 6.2 net6+：为什么每次读要新建一个 CTS

`HttpClientDownloader.cs:65-68` 的注释是这块的核心：

> `ResponseHeadersRead` 下 HttpClient.Timeout 只计到响应头为止，响应体停滞它一律不管：对端不关连接就永久挂着。只能每次读自己挂一个停滞计时。

下载用 `HttpCompletionOption.ResponseHeadersRead`（`:52`）是为了拿 `ContentLength` 报进度、并且不把整个包读进内存。代价就是 `Timeout` 失效。

每次读新建 linked CTS 而不是复用 + `CancelAfter` 重置（`:67-68`、`:74-76`）：`CTS 不能 Reset，而复用同一个配 Timer 会在「数据刚好到达」与「计时器已入队」之间互踩`。

`ContentLength` 拿不到（`-1`）时直接抛 `InvalidDataException("Can't get the file size.")`（`:56-59`）——没有总长就没法算进度，也没法判断下载是否完整。

### 6.3 net461：只有 `request.Abort()` 能打断

`WebClientDownloader.cs:51-54`：

> net461 上 BCL 自带的超时在异步路径上全部无效：`Timeout` 管不了 `GetResponseAsync`，`ReadWriteTimeout` 只管同步读；`CancellationToken` 也打不断已经挂住的等。唯一能打断挂起请求的是 `request.Abort()`，所以每个等待自己挂一个计时去触发它。

所以 net461 侧的结构比 net6+ 多一层：每个等待（响应头 `:56-70`、每次读 `:90-101`）都建一个 linked CTS，并在它的 token 上注册一个 `request.Abort()`。同时用 `Interlocked.Exchange(ref stalled, 1)` 记「是停滞计时触发的还是人为取消的」。

**异常类型跨框架归一**（`:141-158`）：

| 情形 | net6+ 抛出 | net461 抛出 |
|------|-----------|------------|
| 停滞 | `TimeoutException`（`:117-123`，由 `OperationCanceledException` 换算） | `TimeoutException`（`:141-147`，由 `stalled==1` 判定） |
| 消费者主动取消 | `OperationCanceledException` | `OperationCanceledException`（`:152-158`，由 `WebException(RequestCanceled)` 换算） |
| 其他 | 原样 | 原样 |

net461 必须做这个换算，否则跨目标框架写 `catch (OperationCanceledException)` 的消费者在 net461 上时有时无（`:148-151` 注释）。

### 6.4 证书校验：实例级、且明确告知

两个下载器和两条取版本通道**都不校验服务器证书**，且都在 https 下先出一条 Warning（`HttpClientDownloader.cs:38-41`、`WebClientDownloader.cs:37-40`）。

理由写在 `HttpClientDownloader.cs:43-45`：能中间人下载通道的人同样能改版本 JSON，连带换成恶意包的合法 Hash，加校验挡不住任何人，只会挡住「自签证书的 https 服务器」这种合法用法。

net461 侧特别强调**只在实例级关**（`WebClientDownloader.cs:42-48`）：绝不能用 `ServicePointManager.ServerCertificateValidationCallback`——那是进程级全局，会污染宿主进程里其他组件的 TLS 信任判断。同理**不设 TLS 协议版本**：net461 上根本没有实例级开关（`HttpWebRequest` / `ServicePoint` 都没有 `SecurityProtocol` 属性），而宿主 target ≥4.6 时默认已含 TLS 1.2。

### 6.5 消费者回调不得污染下载结果

三个事件回调全部包 `try`：

- `OnProgressChanged`（`HttpClientDownloader.cs:90-99` / `WebClientDownloader.cs:115-124`）：注释写明「消费者回调失败不是下载失败：包已完整落盘，不能让它落进下面的 catch 被当成下载出错，从而删掉完整包并中止升级」。
- `OnDownloadCompleted`（`:105-112` / `:129-136`）。
- `OnDownloadException` 走 `NotifyDownloadException`（`:190-200` / `:254-264`）：「既不能盖掉真正的下载异常，也不能跳过后面的清理与 rethrow」。

失败路径统一 `NotifyDownloadException` → `TryDeletePartial` → `throw`。`TryDeletePartial`（`:208-222` / `:280-294`）先 `SetAttributes(Normal)` 再删，且吞掉所有异常——清理失败不能盖掉真正的下载异常。

### 6.6 包名解析

`DownloadMiddleware.ResolvePackageName`（`:52-63`）：用 `Uri.AbsolutePath` 而不是整条 URL，因为带 token 的签名链接（OSS / S3 / CDN 鉴权）直接把 `?Expires=...` 带进文件名会让 Windows 判为非法路径。取 `Uri.UnescapeDataString` 后的 `Path.GetFileName`；为空或含非法字符则回落 `update_package.zip`。

---

## 7. 日志层：MEL 作为公开契约

4.0.0 最大的破坏性改动（提交 `a831871`）。公开契约从自研的 `IUpdateLogger` 换成 `Microsoft.Extensions.Logging.ILogger` + `LogLevel`，宿主可以直接把自己的 `ILogger` 交给 `UpdateLog.Sink`，Serilog / NLog / MEL 生态无需适配新接口。

### 7.1 `UpdateLog` 静态门面 — `Log/UpdateLog.cs:10`

| 成员 | 默认 | 说明 |
|------|------|------|
| `Sink` (`ILogger`) | `TraceUpdateLogger.Instance` | **惰性创建**（`:21` 的 `_sink ??=`）。`:17` 注释：让自带 Sink 的消费者完全不被本库对 `Trace` 的全局设置波及。设 null 抛 `ArgumentNullException` |
| `MinimumLevel` (`LogLevel`) | `Information`（`:29`） | 设 `None` 完全静默。低于该级别的日志不交给 Sink，**因此外部 Trace listener 也收不到** |
| `Category` (`string?`) | null | 非空时每条记录以 `[Category] ` 开头（`:38`）。用于多进程输出汇到同一处时区分来源（DebugView 会把所有进程的 Trace 混在一起） |
| `Trace/Debug/Information/Warning/Error/Critical` | — | 六个方法全部转发到 `Write` |

`Write`（`:64-77`）的两条判断：`level == LogLevel.None || level < MinimumLevel` 直接返回；然后 `Sink.Log(...)` 包 try，**兜底走 `System.Diagnostics.Trace.WriteLine` 而不是走 Sink**——注释写明「sink 由消费者提供，它失败不能反过来中断升级——本方法还常在 catch 块内被调用。兜底走 Trace 而不是走 Sink：sink 本身就是故障点时不会再递归回去」。

### 7.2 三个 sink

**`TraceUpdateLogger`** — `Log/TraceUpdateLogger.cs:12`，默认实现，写 `System.Diagnostics.Trace`。静态构造器里 `Trace.AutoFlush = true`（`:23`），理由：默认 Trace 会缓冲，升级失败时进程往往直接退出，缓冲区里的日志跟着丢失，而崩溃时刻正是最需要日志的时刻。它不重定向 `Console.Out`、不写文件；消费者可用 `Trace.Listeners.Add(...)` 决定去向。

**`FileUpdateLogger`** — `Log/FileUpdateLogger.cs:13`，追加写单文件。三个非显然的实现选择：

1. **每条立即落盘**（`:9-10` 类注释）：升级器安装完成后以 `Kill()` 结束自身，缓冲区里未刷出的记录会随之丢失。
2. **`FileShare.ReadWrite`**（`:38`）：`Upgrade.exe` 与宿主进程会并发写同一个 `upgrade.log`，而 `File.AppendAllText` 用的是 `FileShare.Read` —— 用它就会撞。
3. **`fs.Write(bytes, 0, bytes.Length)` 三参重载**（`:40`）：`Stream.Write(byte[])` 是 .NET Core 2.1+ 才有的，net461 没有。

写日志本身的失败一律吞掉（`:46-49`）。构造器里 `Directory.CreateDirectory` 失败会抛出，由调用方决定回退（`:19`）——`Upgrade.exe` 的 `Program.EnableFileLog` 正是靠这个返回值换目录（§8.1）。

**`UpdateLogExtensions.UseMicrosoftLogging(ILoggerFactory)`** — `Log/UpdateLogExtensions.cs:22`，**只在非 net461 编译**（`:1`）。它做两件事：`UpdateLog.Sink = loggerFactory.CreateLogger(categoryName)`、`UpdateLog.MinimumLevel = LogLevel.Trace`。放宽到 Trace 是必须的，否则本库会先把宿主要看的记录挡掉（`:14`）。`categoryName` 取 `UpdateLog.Category`，为空则用 `"AttnSoft.AutoUpdate"`（`:25`）——**MEL 的 category 在调用本方法时即固定**，要让 Category 生效必须先设 `Category` 再调用（`:17-20`）。把 Category 交给 MEL 当 category 而不是拼进消息文本，宿主才能按来源做级别过滤与路由（`Logging:LogLevel:MyApp`、Serilog 的 `SourceContext`）。

### 7.3 `MelShim`：为什么核心库不用它

`Log/MelShim.cs` 在 `Microsoft.Extensions.Logging` 命名空间下定义 `LogLevel`（`:11-20`）、`EventId`（`:25-50`）、`ILogger`（`:55-62`），整份包在 `#if !HAS_MEL`（`:1`）里。

- 核心库四个目标都定义 `HAS_MEL`（核心库 csproj `:84-86`）→ shim 不编译 → 用真 MEL 类型。
- `AttnSoft.Upgrade` 不定义 `HAS_MEL` → shim 编译 → `Upgrade.exe` 零依赖。
- 宿主自己引 MEL 不会 CS0433，因为 shim 类型不在发布的包里（`:8-9` 注释）。

⚠️ `HAS_MEL` 这个常量**不能用 TFM 条件替代**（它是「有没有引 MEL 包」而不是「是不是 .NET」），改动这块前先读 [docs/MEL_DEPENDENCY_STRATEGY.md](MEL_DEPENDENCY_STRATEGY.md) 与 [docs/LOGGING.md](LOGGING.md)。

---

## 8. 升级器：安装路径

### 8.1 `Program.Main` — `AttnSoft.Upgrade/Program.cs:11`

```
1. UpdateLog.Category = "Upgrade"; MinimumLevel = Debug;        (:13-14)
2. EnableFileLog(AppContext.BaseDirectory)                      (:19)
   失败 → EnableFileLog(Path.GetTempPath())，成功则记 Warning   (:20-21)
3. upgradApp = new UpgradApp(); StartInstall(); 记成功日志      (:30-32)
4. upgradApp.KillSelf()                                        (:35)
   catch → Critical + StartApp(false)（补救重启，不带标记）      (:37-46)
```

为什么必须落盘到文件（`:16-18` 注释）：本进程是被主程序启动的独立进程，`CreateNoWindow` 且可能提权，调试器和 DebugView 都够不着，只能靠文件留痕。安装目录不可写时退到临时目录——日志写不出不能反过来中断安装，**而写不出恰是最需要留痕的时刻**。

`MinimumLevel = Debug` 是刻意的：`FileBusyRetry` 的重试过程只记 Debug（`FileBusyRetry.cs:38-39`：升级器是 `CreateNoWindow` 启动的，没有任何界面，不记就是静默卡住）。

### 8.2 `UpgradContext` — `UpgradContext.cs:11`

构造器就是全部逻辑（`:17-83`）：解析三个必填命令行参数（`:20-47`，缺一个抛 `ArgumentNullException`）→ 读 `<AppPath>/newVersionInfo.json`（不存在或为空即抛，`:49-61`）→ 反序列化成 `VersionInfo` → 把 JSON 里的 `BlackFiles` / `BlackFormats` / `SkipDirectorys` 追加进 `BlackListManager` 全局单例（`:67-81`）。

**这就是黑名单跨进程传递的唯一路径**：宿主侧 `BackupMiddleware:20-23` 只传了 `SkipDirectorys`，而升级器侧三张表都从 JSON 重建。

### 8.3 `UpgradApp.StartInstall` — `UpgradApp.cs:15`

```
KillAllInDir(AppPath)                       :18   杀掉应用目录所有进程（排除自身）
校验 sourcePath / targetPath / backupDirectory 非空   :26-37
DifferentialCore.Instance.Dirty(app, patch, backup)  :38   差分安装（§9）
Clear(patchPath)                            :40   删临时解压目录
FileBusyRetry.Run(删除 Version.json)         :46
FileBusyRetry.Run(newVersionInfo.json → Version.json)  :47   本地版本落地
StartApp(true)                              :49
```

`StartApp(bool succeeded)`（`:58-88`）：

- 找不到 `StartAppCmd` 对应的文件 → 记 `Error` 后 return，不抛（`:61-65`）。
- `Arguments = succeeded ? "AttnSoft.AutoUpdate.Successful" : string.Empty`（`:74`）—— 成功标记的唯一写入点。
- `if (!succeeded) return;`（`:83`）—— **失败时备份要留给回滚**。
- 成功才 `Clear(BackupPath)`，且包 try（`:84-87`）：`StorageManager.DeleteDirectory` 不吞异常，这里不兜住就会冒到 `Program.Main` 的 catch，**把刚起来的主程序再起一遍**。

### 8.4 `FileBusyRetry` — `FileBasic/FileBusyRetry.cs:13`

`Attempts = 5`、`DelayMs = 1000`（`:15-16`）。只重试 `IOException` 且 `HResult & 0xFFFF` 是 32（`ERROR_SHARING_VIOLATION`）或 33（`ERROR_LOCK_VIOLATION`）（`:46-50`）——磁盘满、路径不存在、权限不足这类重试不会变好，直接抛出去。

`:18-20` 是一条明确的「别再往这里加东西」的注释：

> 别在这里加「整次安装的总预算」：文件被锁死时 Run 一抛就中断调用方的 foreach，等待累加不起来；而「每个文件都被短暂锁住」的场景里重试正在起作用，砍预算等于打断一次本来会成功的安装。两个场景都由 `_probe_upg` 的 `run_budget.sh` / `retry` 探针实测过。

放弃时记 `Warning`（`:35`），每次重试记 `Debug`（`:39`）。

---

## 9. 差分引擎

### 9.1 patch 文件格式（bsdiff40）

`BinaryHandler` — `Differential/Binary/BinaryHandler.cs:10`。签名 `0x3034464649445342L` = ASCII `"BSDIFF40"`（`:14`）。布局（`:46-55`、`:248-258` 两处注释）：

```
偏移  长度  内容
0     8     "BSDIFF40"
8     8     X = bzip2(ctrl block) 压缩后字节数
16    8     Y = bzip2(diff block) 压缩后字节数
24    8     sizeof(newfile)
32    X     bzip2(ctrl block)      ← 三元组 (x,y,z) 序列，每组 3×8 字节
32+X  Y     bzip2(diff block)      ← 与旧文件的字节差值
32+X+Y ?    bzip2(extra block)     ← 无法差分的原始字节
```

整数编码是自定义的**小端 + 符号位**：`WriteInt64` 先写绝对值的 8 字节小端，负数则把 `buf[7] |= 0x80`（`:600-609`）；`ReadInt64` 用 `buf[7] & 0x7F` 取高位、末位判符号取负（`:588-598`）。不是网络字节序。

三段各自独立 bzip2 压缩（`BZip2OutputStream` 是 libbzip2 的 C# 移植，本文不展开）。`Clean` 里先写占位 header、写完三段后 seek 回去回填真实长度（`:208-212`）。

### 9.2 `Clean`（生成差分）关键步骤

`BinaryHandler.cs:30`：

1. `SuffixSort(oldBytes)`（`:530-579`）建旧文件的**后缀数组** `I`，配合 `Split`（`:445-528`）递归基数排序。这是整个算法的前提：后面靠它在 `I` 上做二分查找。
2. 扫描新文件，对每个 `scan` 用 `Search`（`:418-443`，二分）在旧文件里找最长匹配 `(pos, len)`。判据 `len == oldscore && len != 0 || len > oldscore + 8`（`:97`）—— `oldscore` 是「沿用上一次偏移还能白拿多少字节」，`+8` 是 bsdiff 原版的经验阈值：新匹配只比沿用偏移多 8 字节以内就不换。
3. 三段调整：`lenf`（向前扩展，`:110-120`）、`lenb`（向后扩展，`:127-136`）、重叠消解（`:139-161`）。目标函数都是 `s*2 - i` 最大，即「匹配数尽量多、总长度尽量短」。
4. 写三段：`db` 存 `new - old` 的字节差（`:163-164`），`eb` 存无法差分的原始字节（`:165-166`），ctrl 写 `(lenf, (scan-lenb)-(lastscan+lenf), (pos-lenb)-(lastpos+lenf))` 三元组（`:171-179`）。

### 9.3 `Dirty`（应用差分）

`BinaryHandler.cs:231`。打开 patch 三次（`openPatchStream` 工厂，`:246-247`），三个流分别 seek 到 ctrl / diff / extra 段首（`:295-298`），各自套 `BZip2InputStream` 并行读。

主循环（`:310-369`）读一组三元组 `control[0..2]`：

- `control[0]`：从 diff 段读 N 字节，逐字节**加上**旧文件对应位置的字节，写出（`:326-348`）。加 old 时按 `input.Length - input.Position` 截断（`:335-337`）——旧文件读到底就只加这么多。
- `control[1]`：从 extra 段读 N 字节原样写出（`:355-365`）。
- `control[2]`：旧文件读位置前跳（`:368`）。

**sanity-check 只有两处，且只校验 `newSize`**（`:320-321`、`:351-352`）：`newPosition + control[i] > newSize` 即抛 `Corrupt patch`。签名不匹配（`:273-274`）和三个长度为负（`:280-281`）也抛。**不校验基线旧文件是否就是生成差分时那份**——拿错基线跑 `Dirty` 会产出一个长度对但内容错的文件，且没有任何检查能发现（据交接文档待办 #3，未修）。

替换原文件用三步（`:375-377`）：`SetAttributes(Normal)` → `Delete(_oldfilePath)` → `Move(_newfilePath, _oldfilePath)`。**这三步不走 `FileBusyRetry`**（待办 #3）——而 `DirtyPatch` 生成临时文件时用的是 `Path.GetRandomFileName()` 前缀（`DifferentialCore.cs:162`），所以中间态文件名是随机的。

### 9.4 `DifferentialCore` — `Differential/DifferentialCore.cs:17`

两个入口：`Clean`（`:39`，打包侧，生成 `.patch` 与删除清单）和 `Dirty`（`:82`，安装侧）。**本仓库里 `Clean` 没有调用者**——组件只消费差分，不生成差分；生成靠上游工具。

`Dirty(appPath, patchPath, backupDirectory)` 的实际流程：

```
1. GetAllFiles(patchPath, skip)  → patchFiles
   GetAllFiles(appPath,  skip)   → oldFiles2                        :92-93
2. HandleDeleteList(patchFiles, oldFiles2)   按删除清单删文件        :94
   删完重新扫一遍 appPath                                          :95
3. 对每个现存旧文件，在 patchFiles 里找同名 .patch：
      Path.GetFileNameWithoutExtension(f.Name).Replace(".patch","")
        .Equals(oldFile.Name)                                      :98-99
   命中且扩展名是 .patch → DirtyPatch(旧文件, patch)                :101-104
   并把该 patch 记进 installfiles（回滚清单）                       :104
4. DirtyUnknow(appPath, patchPath, backupDirectory)                :107
   Compare(app, patch) 找 DifferentNodes → 逐个复制进 app
   黑名单扩展名跳过；FileBusyRetry 包 File.Copy                     :182-196
   最后 DeleteDirectory(patchPath)                                 :198-201
catch → Rollback(installfiles, ...) + 包装异常抛出                 :109-113
```

**第 3 步的匹配规则值得注意**：`oldFile.Name` 带扩展名（如 `a.dll`），而 `findFile` 是 `a.dll.patch` 去掉 `.patch` 后的 `a.dll` —— 两边相等。但 `Path.GetFileNameWithoutExtension("a.dll.patch")` 已经是 `a.dll`，再 `.Replace(".patch","")` 是冗余的（只对 `a.patch.dll` 这种名字才有意义）。

`HandleDeleteList`（`:126-153`）读包里的 `generalupdate_delete_files.json`（`DELETE_FILES_NAME`，`:22`），反序列化成 `List<FileNode>`，然后**按 hash 匹配**要删的文件：

```csharp
oldFiles.Where(old => deleteFiles.Any(del =>
    del.Hash.SequenceEqual(HashAlgorithmService.ComputeHash(old.FullName))))   // :141
```

**文件名不参与匹配**（待办 #2，未修）：app 里任何与清单某项内容相同的文件都会被删。删除走 `FileBusyRetry`（`:147-151`）。

`Rollback`（`:210-230`）只把 `installfiles` 里记过的文件从备份目录拷回，整个方法 `catch {}` 全吞。它救的是「`.patch` 应用失败」这一类，**不覆盖 `DirtyUnknow` 复制失败之外的所有情况**——`DirtyUnknow` 内部另有自己的 `Rollback` 调用（`:205`）。回滚的完整化是独立议题，方案见 [docs/ROLLBACK_REFACTOR_PLAN.md](ROLLBACK_REFACTOR_PLAN.md)（明确不在 4.0.0 做）。

---

## 10. 文件比较与黑名单

### 10.1 `StorageManager.Compare` — `Common/FileBasic/StorageManager.cs:36`

**身份键是相对路径**（`:43-48`）。`:43` 的注释记录了改动原因：

> 身份键用相对路径：BST 的形状取决于枚举顺序，按树的位置比对会在插入单个文件后大面积误判。

现在的算法：把左侧全部节点装进 `Dictionary<string, FileNode>`（key = `RelativePath`，`StringComparer.Ordinal`），遍历右侧，**字典里没有 或 `Equals` 不等** 的进 `DifferentNodes`（`:51-58`）。

`FileNode.Equals`（`FileNode.cs:43-50`）比的是 **Hash + Name**，都大小写不敏感。所以「同路径但内容变了」和「同路径但文件名大小写变了」都算差异。

`RelativePath` 由 `Uri.MakeRelativeUri` 生成（`:247`），`rootPath` 补尾部 `/` 后作基（`:227-231`）。

> 旧版用 `FileTree`/`FileNode` 的 BST 位置比对，提交 `38aa59b 文件比较改用相对路径作身份键,废弃 FileTree` 换掉。`FileTree.cs` 已从磁盘删除。据 `docs/REMEDIATION_PLAN.md:271,283` 留下的受控实验：插入单个文件曾报 1506 个差异（假阳性 99.5%），栈溢出阈值在 9000 < N ≤ 10000。**这两组数字来自早前审查场次，本次分析未重跑**，引用时标来源。

`Except(left, right)`（`:23`）：左有右无 → 生成删除清单（`Clean` 侧用）。

### 10.2 黑名单与跳过目录

`BlackListManager` — `Common/FileBasic/BlackListManager.cs:7`，双检锁单例（`:29-45`）。三张表：

| 表 | 默认值 | 匹配方式 |
|----|--------|----------|
| `_blackFileFormats`（`:12-20`） | `.patch` `.zip` `.rar` `.tar` `.json` `.pdb` | 扩展名精确匹配（`:122`） |
| `_blackFiles`（`:22`） | 空 | 文件名精确匹配（`:122`） |
| `_skipDirectorys`（`:25`） | `app-`、`fail`、`upgrade_logs` | **子串包含**（`:127`） |

`upgrade_logs` 在默认跳过目录里是有原因的（`:24` 注释）：那是升级器自己的日志目录，不能被差分当成应用文件比较。

**两条跳过语义不同，且都是用户确认过的设计，不要「顺手统一」**：

| 调用点 | 代码 | 语义 |
|--------|------|------|
| 备份侧 `CopyDirectory`（`:170`） | `Path.GetFileName(dirPath).Contains(name)` | **只比目录名，且只作用在每一层**（递归每层都调，所以实际是逐层目录名匹配） |
| 差分侧 `ReadFileNode`（`:252` → `IsSkipDirectory`） | `_skipDirectorys.Any(directory.Contains)`，`directory` 是完整路径 | **完整路径包含即跳过** |

`app-` 这条承重：备份目录名就是 `app-<ClientVersion>`（`StorageManager.DirectoryName = "app-"`，`:14`；`BackupMiddleware.cs:18-19` 拼它）。差分扫描必须跳过它，否则会把上一次的备份当成应用文件。

黑名单**只能加不能减**（只有 `Add*`，没有 `Remove` / `Clear`）。服务端下发的 `BlackFormats` / `BlackFiles` / `SkipDirectorys` 通过 `newVersionInfo.json` 在升级器侧重建（`UpgradContext.cs:67-81`），所以远端可以让某类文件不装——这条风险在 `docs/` 下的审查文档里记为 S-05，本文只指出机制，不复述评级。

---

## 11. `ProcessHelper` — `Common/ProcessHelper.cs:12`

三个调用点：

| 调用点 | 方法 | 目的 |
|--------|------|------|
| `UpgradMiddleware.cs:37` | `KillByNameInDir` | 释放 `Upgrade.exe` 前杀掉可能残留的旧升级器 |
| `StartUpgradMiddleware.cs:30` | `KillByNameInDir` | 启动前再确认一遍 |
| `UpgradApp.cs:18` | `KillAllInDir` | 安装前杀掉应用目录所有进程（文件被占用就没法替换） |

### 11.1 为什么不用 `Process.MainModule`

`:96-98` 的注释给了实测结论：

> Windows 上不用 `Process.MainModule`：32 位进程读 64 位进程时它必抛 `Win32Exception(299 ERROR_PARTIAL_COPY)`，实测 0/187 全失败，且 `Modules` 走同一条通道一起废。`QueryFullProcessImageNameW` 跨位数可用（实测 32→64、64→32、64→64 均成功），所以不必判断位数。

所以 Windows 路径走 P/Invoke（`:138-146`）：`OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION=0x1000, ...)` → `QueryFullProcessImageName(h, 0, sb, ref capacity)` → `CloseHandle`。**`flags=0` 是必须的**（`:144` 注释）：0 即 `PROCESS_NAME_WIN32`，返回 `C:\...` 形态；传 1 会返回 `\Device\HarddiskVolumeN\` 形态，不能用于路径比较。

### 11.2 用 Win32 错误码区分「没权限」和「已经没了」

`TryGetProcessPath` 除了返回 null 还输出 `lastErr`（`:101`）。`KillByNameInDir` 用它分级（`:31-39`）：

- `lastErr == 87`（`ERROR_INVALID_PARAMETER`）→ 进程在枚举和取路径之间已经退出（`:32` 注释：实测 pid=0 走的就是 87），无害，记 `Debug`；
- 其他（典型是 5 = 没权限）→ **这才是「该杀的没杀掉」**，记 `Warning`。

分级理由写在 `:33-34`：`MinimumLevel` 默认是 `Information`，后者不记 Warning 在客户机上一行痕迹都不留。

### 11.3 目录前缀锚定

`IsUnderDir`（`:152-160`）要求目录名完整匹配：`appPath` 为 `C:\Program Files\Foo` 时匹配 `C:\Program Files\Foo\tool.exe`，**不匹配** `C:\Program Files\FooBar\tool.exe`。做法是检查 `mainModule[dir.Length] == DirectorySeparatorChar`（`:157-158`）。Windows 上先把 `/` 换成 `\` 并用 `OrdinalIgnoreCase`。

`_probes/_probe_ph/` 就是守这条前缀锚定的探针（`app` vs `appBar`，6/6 PASS）。

### 11.4 Unix 分支

`:125-132`：Unix 上 `MainModule` **不抛而是返回空集合**（注释引了 dotnet/runtime 的 `ProcessManager.Linux.cs:76`、`ProcessManager.BSD.cs:53` 把错误全吞掉），所以只挂 catch 会完全静默——`path == null` 也要记一行 Debug。

`IsWindowsHost()`（`:163-170`）：net461 直接 `return true`，因为 `OperatingSystem.IsWindows()` 是 .NET Framework 4.7.1 才有的 API，本类要编 net461。

⚠️ Linux 侧已知问题（据交接文档待办 #6，未修、本文未实测）：`UpgradMiddleware.cs:26` 在非 Framework 目标无条件取 win-x64 PE；另有 `/proc/<pid>/exe` 解符号链接、`ParseMapModules.cs:127` 不剥 ` (deleted)` 两个取路径问题。

---

## 12. 编译排除项矩阵

这个项目里**磁盘上存在但不参与编译的文件不少**，读代码时按目录扫会读到死代码。全部排除项：

### 12.1 核心库（`AttnSoft.AutoUpdate.csproj:26-44`）

| 排除项 | 位置 | 原因 |
|--------|------|------|
| `Common/JsonContext/**` | 3 个文件，命名空间 `GeneralUpdate.Common.JsonContext` | `VersionRespJsonContext.cs` 引用 `GeneralUpdate.Common.Shared.Object.VersionRespDTO`——**该类型本仓库不存在**（只在 `Examples/WinAppClient/Shared/` 和 `Test/` 里，且都被排除编译），不排除就编译不过。另两份（`FileNodesJsonContext`、`VersionInfoJsonContext`）一并排除，核心库改用 `JsonContent/` 下的同名类型（命名空间 `AttnSoft.AutoUpdate.JsonContext`） |
| `Common/Object/**` | `PlatformType.cs`、`ReportType.cs` | 上游 GeneralUpdate 遗留，核心库无引用 |
| `Md5HashAlgorithm.cs`、`Sha1HashAlgorithm.cs` | `Common/HashAlgorithms/` | 只用 SHA256（`HashAlgorithmService.cs:10` 硬编码 `new Sha256HashAlgorithm()`） |
| `UI/WinForm/FmUpdate.cs` + `.Designer.cs` + `.resx` | 核心库目录内 | 用 `namespace WinFormUpdate`、引用 `WinFormUpdate.Properties.Resources.AttnSoft_Update`，而 `WinFormUpdate/` 项目已被删除。是随它一起该走的东西，现在还留在核心库目录里（交接文档待办 #17） |

### 12.2 升级器（`AttnSoft.Upgrade.csproj:19-26`）

| 排除项 | 内容 | 说明 |
|--------|------|------|
| `Strategys/**` | `WindowsStrategy.cs`(120)、`AbstractStrategy.cs`(43)、`IStrategy.cs`(30)、`LinuxStrategy.cs`(1) | **整个策略模式不参与编译**。旧版分析文档第 4 章「策略模式 / 平台策略」讲的就是这份死代码——现在安装路径的平台差异全部由 `UpgradApp` + `ProcessHelper` 承担，没有策略对象 |
| `Properties/**` | — | — |

### 12.3 示例（`Examples/WinAppClient/WinAppClient.csproj:15`）

`<Compile Remove="Shared\**" />` —— 17 个文件（`Shared/Object/*`、`Shared/Service/VersionService.cs`）全部不编译，是上游 GeneralUpdate 的遗留拷贝。`WinAppClient.sln` 里还引用着 `..\..\GeneralUpdate\src\c#\*` 等失效路径，佐证血统。`VersionService`（含 15s 超时、SSL 校验恒 true）因此是死代码。

---

## 13. 示例项目

### 13.1 三个子项目

| 项目 | TFM | 引用核心库 | 用途 |
|------|-----|-----------|------|
| `Examples/WinAppClient` | `net6.0-windows`（csproj `:5`），WinForms，Version 1.0.1.0 | **ProjectReference**（`:41`） | 完整宿主：手动更新 UI、进度条、跳过版本 |
| `Examples/ConsoleUpdate` | `net10.0`（`:5`） | **PackageReference 4.0.0**（`:13`） | **NuGet 包引用哨兵**。`:11` 注释：「本项目专用于验证 NuGet 包引用，不跟本地代码走」。别顺手改回项目引用 |
| `Examples/Server` | `net8.0`，`Sdk.Web` | 不引用 | WebApi 通道与静态包托管的服务端样例 |

`ConsoleUpdate/myUpdateApp.cs:3` 的命名空间是 `WinAppClient`（从 WinAppClient 拷贝而来，`Program.cs:4` 的命名空间才是 `ConsoleUpdate`）。

### 13.2 宿主接入的标准写法

三处 `myUpdateApp` 同构：静态 `UpdateContext UpContext`（`WinAppClient/myUpdateApp.cs:7`、`ConsoleUpdate/myUpdateApp.cs:7`）→ 设 `UpdateUrl`（WinAppClient 指 `demo/v1/version.json`，`:23`；ConsoleUpdate 指 `demo/v4`）→ `UseWebApi()` **三处全是注释掉的**（`WinAppClient/myUpdateApp.cs:26`、`ConsoleUpdate/myUpdateApp.cs:26`、`WinAppClient/Program.cs:26`）→ 订阅事件 → `UpdateApp.CreateBuilder(context).StartUpdateAsync()`，外层 try/catch。

**没有「取不到版本」的专门分支**：无新版本时 `OnFindNewVersion` 不触发，流程静默结束（`CheckUpdateMiddleware:32-36` 走 `Information` 日志后 return）。取版本失败走 `OnUpdateException`。

### 13.3 手动更新：把 `next` 存起来

`OnFindNewVersion` 收到 `next` 后不调，而是存进 `FmUpdate` 的字段（`FmUpdate.cs:86-87`），用户点「立即更新」按钮才 `next.Invoke(updateContext)`（`:184-187`）。强制更新时自动模拟点击（`:134-137`，判据是 `UpdateVersion.IsForcibly`）。提交 `a7f36de 更新示例改为手动更新` 引入这个写法。

这就是 §3.3 那个把手的实际用法。

### 13.4 WinForms 线程归位的时序坑

`WinAppClient/myUpdateApp.cs:33-36` 用 `TaskScheduler.FromCurrentSynchronizationContext()` + `Task.Factory.StartNew(..., uiScheduler)` 把 `ShowUpdateInfo` 整体调度回 UI 线程。提交 `2ca0499` 引入，注释写明了为什么不能只靠 `InvokeRequired`：

> 窗体还没 Show 过、句柄未创建，`InvokeRequired` 返回 false，守卫拦不住（实测照旧跑在线程池线程上）

`FmUpdate` 的 `ChangProgress` / `DownloadComplet` 内**再**用 `InvokeRequired` + `Invoke` 守卫（`:145-149`、`:165-169`）——两层都在，UI 调度器兜底、`Invoke` 守卫处理已建句柄后的常规跨线程。`Form1.ShowNewVersion` 用 `BeginInvoke`（`Form1.cs:24-28`）。

### 13.5 `+=` 被 `=` 覆盖（已知疑点，未定语义）

| 处 | 代码 | 执行时机 |
|----|------|----------|
| `WinAppClient/Form1.cs:14` | `myUpdateApp.UpContext.OnFindNewVersion += OnFindNewVersion;` | 构造器，启动时 |
| `WinAppClient/myUpdateApp.cs:34` | `context.OnFindNewVersion = (next, context) => ...fmUpdate.ShowUpdateInfo...` | 点「检查新版本」按钮后 |

`=` 是整体赋值、清空调用列表，**时序上后执行 ⇒ Form1 的 MessageBox 路径永不触发，实际生效的是 FmUpdate 路径**。`OnDownloadCompleted` 用的却是 `+=`（`myUpdateApp.cs:41`）。这些成员是**委托字段而非 `event`**（`UpdateContext.cs:20-40` 全部是 `public Func<...>?` / `public Action<...>?` 字段），所以外部类里 `=` 赋值编译得过。多宿主订阅语义未定义——交接文档待办 #9 记着这条，且提醒 `Form1.cs` 是 GBK 编码。

### 13.6 示例服务端

`Examples/Server/Program.cs`：

| 端点 | 入参 | 返回 |
|------|------|------|
| `POST /Report`（`:17`） | `ReportDTO{RecordId,Status,Type}` | 恒返 `HttpResponseDTO<bool>.Success`（`Code/Message/Body`） |
| `POST /Verification`（`:22`） | `VerifyDTO{Version,AppType,AppKey,Platform,ProductId}` | **裸 `List<VerificationResultDTO>`**，`PropertyNamingPolicy=null` 保持 PascalCase（`:42`） |
| 静态文件 | `UseStaticFiles()`（`:49`） | `wwwroot/packages/WinAppClient.zip` |

⚠️ **服务端 DTO 与客户端契约字段集不一致**：`VerificationResultDTO` 有 `Name/AppType/Platform/ProductId/Format/Size/IsFreeze`，`VersionInfo` 一个都不认；`VersionInfo` 的 `RequiredMinVersion/CanSkip/Desc/UpdateLogUrl/BlackFormats/BlackFiles/SkipDirectorys` 服务端 DTO 一个都没有；服务端还硬编码 `Hash = ""`（`Program.cs:31`）即默认关闭完整性校验。因为三处 `UseWebApi()` 全被注释，这个不一致在示例里从未暴露。

### 13.7 编码混杂

`Form1.cs`、`WinAppClient/Program.cs`、`Server/Program.cs` 是 GBK/ANSI；`myUpdateApp.cs`、`FmUpdate.cs` 是 UTF-8 BOM。改这些文件必须保编码。

---

## 14. 命名空间映射

| 命名空间 | 归属 | 说明 |
|----------|------|------|
| `AttnSoft.AutoUpdate` | 核心库 | `UpdateApp`、`UpdateContext`、`UpdateContextExtensions`、`VersionInfo`、`ApplicationBuilder`、`IApplicationMiddleware`、`ApplicationServiceCollection` |
| `AttnSoft.AutoUpdate.Middlewares` | 核心库 | 8 个中间件 + 8 个接口 |
| `AttnSoft.AutoUpdate.Common` | 核心库 | `FileDownloader`、`ProcessHelper`、`StorageManager` 之外的工具、`LocalVerManager`、`HashAlgorithmService`、`CompressionService`、`DefaultJsonConvert`、`Utils` |
| `AttnSoft.AutoUpdate.JsonContext` | 核心库 | `VersionInfoList`、`VersionInfoJsonContext`、`VersionRespJsonContext`（源生成） |
| `AttnSoft.AutoUpdate`（Log 目录） | 核心库 + 链接进 Upgrade | `UpdateLog`、`TraceUpdateLogger`、`FileUpdateLogger` |
| `GeneralUpdate.Common.FileBasic` | 核心库 ↔ Upgrade 共用 | `StorageManager`、`BlackListManager`、`FileNode`、`ComparisonResult`、`FileBusyRetry` |
| `GeneralUpdate.Common.Compress` | 核心库 | `ZipCompressionStrategy`、`ICompressionStrategy` |
| `GeneralUpdate.Common.HashAlgorithms` | 核心库 ↔ Upgrade 共用 | `HashAlgorithmBase`、`Sha256HashAlgorithm` |
| `GeneralUpdate.Differential` | 仅 Upgrade | `DifferentialCore` |
| `GeneralUpdate.Differential.Binary` | 仅 Upgrade | `BinaryHandler`、`BZip2*`、`StrangeCRC` |
| `GeneralUpdate.Common.JsonContext` | 仅 Upgrade（`Objects/`） | `FileNodesJsonContext`。核心库同名目录被排除编译 |
| `Microsoft.Extensions.Logging` | 仅 Upgrade | `MelShim.cs` 的兼容定义，`#if !HAS_MEL` |
| `AttnSoft.Upgrad` | 仅 Upgrade | `Program`、`UpgradApp`、`UpgradContext` |
| `WinFormUpdate` | 死代码 | 核心库 `UI/WinForm/` 里，不参与编译 |
| `GeneralUpdate.Common.Shared.Object` | 死代码 | 核心库 `Common/Object/`、示例 `Shared/Object/`，均不参与编译 |

**命名空间不统一是历史遗留**：组件叫 AttnSoft.AutoUpdate，但文件/压缩/哈希/差分层沿用上游 GeneralUpdate 的命名空间。这是 CLAUDE.md 里写明的约定（核心库 `AttnSoft.AutoUpdate.*`，共享代码 `GeneralUpdate.*`），不是错误。

---

## 15. 快速参考索引

### 15.1 按功能查找

| 功能 | 文件 | 关键成员 |
|------|------|----------|
| 入口 / 挑版本 | `AttnSoft.AutoUpdate/UpdateApp.cs` | `CreateBuilder`、`StartUpdateAsync`、`GetUpdateVersion` |
| 配置与事件 | `AttnSoft.AutoUpdate/UpdateContext.cs` | `UpdateUrl`、`DownloadStallTimeoutMs`、`IsMainUpdate`、`SkipVersion()` |
| 取版本通道 | `AttnSoft.AutoUpdate/UpdateContextExtensions.cs` | `UseOss`、`UseWebApi`、`WarnIfInsecureTransport` |
| 管道基础设施 | `AttnSoft.AutoUpdate/Application/ApplicationBuilder.cs` | `Build`、`Use<T>`、`When` |
| 检查升级完成 | `Middlewares/CheckCompletionMiddleware.cs` | `CheckIsCompletion` |
| 检查更新 | `Middlewares/CheckUpdateMiddleware.cs` | `InvokeAsync` |
| 备份 | `Middlewares/BackupMiddleware.cs` | — |
| 下载升级包 | `Middlewares/DownloadMiddleware.cs` | `ResolvePackageName` |
| Hash 校验 | `Middlewares/HashCheckMiddleware.cs` | `VerifyFileHash` |
| 解压 | `Middlewares/CompressMiddleware.cs` | — |
| 释放升级器 | `Middlewares/UpgradMiddleware.cs` | — |
| 启动升级器 | `Middlewares/StartUpgradMiddleware.cs` | `ExeUpdateAsync` |
| 下载（.NET 6+） | `Common/Download/HttpClientDownloader.cs` | `DownloadFileAsync`、`SendForDataAsync` |
| 下载（net461） | `Common/Download/WebClientDownloader.cs` | 同上 + `SendAndReadAsync` |
| 停滞超时配置 | `UpdateContext.DownloadStallTimeoutMs` | 默认 30000，0 = 关闭 |
| 日志门面 | `Log/UpdateLog.cs` | `Sink`、`MinimumLevel`、`Category` |
| 落盘日志 | `Log/FileUpdateLogger.cs` | — |
| MEL 接入 | `Log/UpdateLogExtensions.cs` | `UseMicrosoftLogging` |
| MEL 兼容定义 | `Log/MelShim.cs` | `#if !HAS_MEL` |
| 杀进程 / 取进程路径 | `Common/ProcessHelper.cs` | `KillByNameInDir`、`KillAllInDir`、`TryGetProcessPath`、`IsUnderDir` |
| 目录比较 / 备份 | `Common/FileBasic/StorageManager.cs` | `Compare`、`Except`、`Backup`、`Restore`、`GetTempDirectory`、`DeleteDirectory` |
| 黑名单 | `Common/FileBasic/BlackListManager.cs` | `IsBlacklisted`、`IsSkipDirectory`、`Add*` |
| zip 压缩解压 | `Common/Compress/ZipCompressionStrategy.cs` | `Compress`、`Decompress`（含 zip slip 防护） |
| SHA256 | `Common/HashAlgorithms/HashAlgorithmBase.cs` | `ComputeHash`、`ComputeHashBytes` |
| 本地版本 | `Common/LocalVerManager.cs` | `GetVersionInfo`、`SaveVersionInfo`（`Version.json`） |
| 命令行转义 | `Common/Utils.cs` | `BuildArguments`、`PasteArguments.AppendArgument` |
| 升级器入口 | `AttnSoft.Upgrade/Program.cs` | `Main`、`EnableFileLog` |
| 安装主流程 | `AttnSoft.Upgrade/UpgradApp.cs` | `StartInstall`、`StartApp`、`KillSelf` |
| 升级器参数 | `AttnSoft.Upgrade/UpgradContext.cs` | 构造器 |
| 被锁重试 | `AttnSoft.Upgrade/FileBasic/FileBusyRetry.cs` | `Run`、`IsBusy` |
| 差分应用 | `AttnSoft.Upgrade/Differential/DifferentialCore.cs` | `Dirty`、`Clean`、`HandleDeleteList`、`DirtyPatch`、`DirtyUnknow`、`Rollback` |
| bsdiff40 | `AttnSoft.Upgrade/Differential/Binary/BinaryHandler.cs` | `Clean`、`Dirty`、`SuffixSort`、`Search`、`Split` |

### 15.2 关键接口与契约

| 接口/契约 | 文件 | 用途 |
|-----------|------|------|
| `IApplicationMiddleware<TContext>` | `Application/IApplicationMiddleware.cs:9` | 中间件唯一方法 `InvokeAsync(next, context)` |
| `ApplicationDelegate<TContext>` | `Application/ApplicationBuilder.cs:17` | `delegate Task`，`next` 的类型 |
| `ICheckCompletion` … `IStartUpgrad` | `Middlewares/*.cs` | 8 个标记接口，DI 注册键 |
| `ICompressionStrategy` | `Common/Compress/ICompressionStrategy.cs` | 压缩策略（只实现了 zip） |
| `IJsonConvert` | `Common/JsonConvert/IJsonConvert.cs` | JSON 抽象，net461/net6+ 两套实现 |
| `ILogger`（MEL） | `Log/UpdateLog.Sink` | **对外日志契约** |
| `VersionInfo` | `VersionInfo.cs:6` | **版本清单契约**，跨进程传递 |
| `FileNode` | `Common/FileBasic/FileNode.cs:5` | 差分与删除清单的节点，`Equals` = Hash + Name |

### 15.3 扩展点

**自定义版本获取**：给 `context.OnGetUpdateVersionInfo` 赋值一个 `Func<UpdateContext, Task<VersionInfoList?>>`，即可替换 OSS/WebApi 两条内置通道（契约：失败返回 null，不抛）。

**自定义 UI / 手动更新**：订阅 `OnFindNewVersion(next, context)`，自己决定何时调 `next`（§3.3、§13.3）。

**安装前拦截**：`OnBeforeInstall(UpdateContext)`，在 `StartUpgradMiddleware:111-122` 调用；**它抛异常会中止升级**并走 `OnUpdateException`。

**自定义日志**：`UpdateLog.Sink = yourILogger`，或 `context.UseMicrosoftLogging(loggerFactory)`（非 net461）。

**添加自定义中间件**：`UpdateContext.Services.AddSingleton<你的接口, 你的实现>()`，然后 `builder.Use<你的接口>()` 插进管道。`ApplicationBuilder` 的 `Use(Func<...>)` 重载（`:163-166`）支持直接塞 lambda 而不写类。

**升级包自带升级器**：把 `Upgrade.exe` 等五个文件放进升级包根，`UpgradMiddleware` 取不到内嵌资源时会从解压目录搬（§3.2 第 7 环）。

---

## 16. 文档与代码不一致 / 已知未做项

分析文档的独有价值之一是把「文档过期了」这件事讲出来。以下每条都给两边出处。

### 16.1 旧版分析文档（v3.3.5，提交 9fa502b）已过期的部分

| 旧文档写的 | 当前实际 | 依据 |
|-----------|----------|------|
| 1.1 结构树含 `WinFormUpdate/`；7.1 整节讲 WinFormUpdate 示例 | `WinFormUpdate/` 已从磁盘删除（已实测目录不存在） | 交接文档 §9「`imgs/` 与 `WinFormUpdate/` 已被用户删除」 |
| 目标框架 `net461;net6.0;net6.0-windows;net10.0` | `net461;net6.0;net8.0;net10.0` | `AttnSoft.AutoUpdate.csproj:5` |
| 3.6 文件操作层讲 `FileTree` / `FileNode` 的 BST 比对 | `FileTree.cs` 已删除；身份键改为相对路径 | `StorageManager.cs:43-48`；提交 `38aa59b` |
| 3.10 日志系统讲 `LoggerFactory` / `TimestampWriter` | 两者已删除；换成 `UpdateLog` + `MelShim` + `TraceUpdateLogger` + `FileUpdateLogger` | `Log/` 目录现状；提交 `a831871` |
| 第 4 章「策略模式 / 平台策略」 | `Strategys/**` 整体不参与编译 | `AttnSoft.Upgrade.csproj:21` |
| 3.8 下载层讲 `WebClient` | net461 已换成 `HttpWebRequest` + 停滞超时 | `WebClientDownloader.cs:47` |

旧文档已备份到 [docs/archive/PROJECT_ANALYSIS-v3.3.5-9fa502b.md](archive/PROJECT_ANALYSIS-v3.3.5-9fa502b.md)。

### 16.2 示例文件与契约的键名不一致

`Examples/WinAppClient/Version.json:12` 用 `"BlackFileFormats"`，而 `VersionInfo.cs:59` 的 JSON 键是 `"BlackFormats"`。两边都读不进来（net461 下 Newtonsoft 按属性名 `BlackFormats` 匹配，net6+ 下按 `JsonPropertyName` 匹配），该字段结果为 null，`UpgradContext.cs:73` 的 null 检查直接跳过。

影响面：`Version.json` 的实际角色是**本地版本记录**（`LocalVerManager.cs:13` 读写，只消费 `Version` 和 `SkipVersion`），所以这个键当前无功能影响。但它是 checked-in 的示例文件，照着它写服务端清单会静默丢掉黑名单。

### 16.3 与代码相关的待办（转述，非本文判断）

以下状态来自 [docs/active/HANDOVER-4.0.0-pack-and-changelog.md](active/HANDOVER-4.0.0-pack-and-changelog.md) §7，本文未独立验证。列在这里是因为它们直接影响本文描述的机制：

| # | 待办 | 状态 |
|---|------|------|
| 1 | 回滚重构 D1–D5/E（失败即全量恢复） | 不在 4.0.0 做；方案见 `docs/ROLLBACK_REFACTOR_PLAN.md` |
| 2 | `HandleDeleteList:141` 删除清单按 hash 而非路径匹配 | 未修 |
| 3 | `BinaryHandler.cs:375-377` 的 `SetAttributes→Delete→Move` 不走 `FileBusyRetry`；`DirtyPatch:162` 临时文件失败不清理；bsdiff 只 sanity-check `newSize`、不校验基线 | 只读码、未实测、未修 |
| 5 | `ProcessHelper` 的 `WaitForExit` 超时记 Warning 这条未验 | 未验 |
| 6 | Linux 升级链路断的三处 | 未修 |
| 7 | `Upgrade.exe` 及其输入无认证 | 未修 |
| 8 | `Environment.Exit(0)` 写在库代码里终止宿主 | 未修 |
| 9 | `Form1.cs:14` 的 `+=` 被 `myUpdateApp.cs:34` 的 `=` 覆盖 | 未定语义 |
| 11 | 服务端 JSON 版本 / 404 / 尾逗号 | 未做 |
| 13 | 核心库 135 条可空性编译告警（`CS8618` 为主） | 未修，未定范围 |

`CS8618` 与本文 §5.1 直接相关：`Url`、`UpdateLogUrl`、`BlackFormats`、`BlackFiles`、`SkipDirectorys` 都声明为非空但实际由远端 JSON 反序列化，字段缺失即为 null。`DownloadMiddleware.cs:19` 紧接着用 `context.UpdateVersion.Url`。

---

## 17. 版本历史

### 17.1 本次分析（9fa502b → 6ac9e29，23 个提交）

按主题归并（完整清单见 `git log 9fa502b..HEAD`）：

**破坏性**
- `a831871` 日志系统重构，改用 `Microsoft.Extensions.Logging` 作为公开契约
- `38aa59b` 文件比较改用相对路径作身份键，**废弃 `FileTree`**
- `2740a77` 发布 3.5.0，移除 `netstandard2.0`
- `cbf2904` 添加 `net8.0` 支持

**行为变更**
- `31014a7` 异步改造，不再阻塞宿主线程；核心库所有 `await` 加 `ConfigureAwait(false)`
- `37be292` 下载与取版本信息：停滞超时、https 证书、事件重复触发
- `700dfa2` 升级器：安装失败也重启主程序，被锁文件带重试
- `03b9e0d` 升级器启动与释放：日志改走 `UpdateLog`，不再强制提权启动
- `171c14a` / `afa110d` 升级前关闭当前目录的其他进程 / 关闭滞留的升级器进程

**缺陷修复**
- `861d386` `ProcessHelper` 跨位数取不到进程路径
- `d7d11be` 解压升级包时的路径遍历（zip slip）
- `6ac9e29` / `db8afd1` / `df07c7d` 打包修正（license 表达式、png 去重、ico 清理、包内 README）

**新增**
- `fe82f3b` / `2ca0499` `Examples/ConsoleUpdate` 示例项目

### 17.2 本次新增章节与触发的信号

按 Step 1.5 要求留痕，说明为什么立这些章：

| 新增章节 | 触发信号 | 支撑证据 |
|----------|----------|----------|
| §2 进程边界契约 | 跨模块契约 + 反直觉 | `StartUpgradMiddleware.cs:98` 的 `Environment.Exit(0)`；`Program.cs:37-46` 失败也重启；`UpgradApp.cs:74` 成功标记 |
| §4 源码链接而非项目引用 | 反直觉 + 规模异常 | `AttnSoft.Upgrade.csproj:29-45` 共 16 条 `Compile Include`，无 `ProjectReference` |
| §6 下载层停滞超时 | 反直觉机制 + 踩坑痕迹 | `HttpClientDownloader.cs:65-68`、`WebClientDownloader.cs:51-54` 两段「为什么只能这样做」的注释；提交 `37be292` |
| §7 日志层 MEL 契约 | 跨模块契约 | `MelShim.cs:1` 的 `#if !HAS_MEL`；核心库 csproj `:75-78`、`:82-86` 三段依赖版本理由注释 |
| §11 ProcessHelper | 踩坑痕迹（实测数据） | `ProcessHelper.cs:96-98`「实测 0/187 全失败」；`:32` 「实测 pid=0 走的就是 87」；提交 `861d386` |
| §12 编译排除项矩阵 | 文档缺口 | 旧文档第 4 章整章讲不参与编译的 `Strategys/`；`AttnSoft.Upgrade.csproj:21` |
| §16.2 示例键名不一致 | 文档缺口 | `Examples/WinAppClient/Version.json:12` vs `VersionInfo.cs:59` |

**未立的章及理由**：

- 「事件系统」独立章 → 事件全部是 `UpdateContext` 上的委托字段，已并入 §3.3（把手语义）与 §13.5（`=`/`+=` 疑点），单独立章只会重复字段表。
- 「UI 组件」章 → 核心库的 `UI/WinForm/` 不参与编译（§12.1），示例的 `FmUpdate` 已在 §13.3–13.4 讲透，没有可复用的 UI 基类或主题系统。
- 「策略模式」章 → `Strategys/**` 不编译（§12.2）。
- 「内存层级与所有权」「并发原语与内存序」章 → 本项目无裸指针/`unsafe`；并发点只有 `FileUpdateLogger._gate` 锁、`Interlocked` 三处、`BlackListManager` 双检锁，均在所属章节内讲完，不足以成章。

---

*文档生成日期: 2026-10-26*
*项目版本: 4.0.0*
*目标框架: net461; net6.0; net8.0; net10.0*
*最后分析提交: 6ac9e29*
