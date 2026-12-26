# AttnSoft.AutoUpdate 项目分析文档

> 版本: 3.3.5 | 最后更新: 2026-06-24 | 作者: LAW

---

## 1. 项目概览

**AttnSoft.AutoUpdate** 是一款轻量级、跨平台的应用程序自动升级组件，支持 .NET Framework 4.6.1 到 .NET 10.0 的全系列框架。

### 1.1 解决方案结构

```
AttnSoft.AutoUpdate/
├── AttnSoft.AutoUpdate/          # 核心库 (NuGet 包)
├── AttnSoft.Upgrade/             # 升级执行器 (独立可执行程序, AOT)
├── WinFormUpdate/                # WinForms 使用示例 (.NET Framework 4.6.1)
├── ConsoleUpdate/                # 控制台使用示例 (.NET 10.0)
├── Examples/                     # 完整示例项目
│   ├── WinAppClient/             # WinForms 客户端示例
│   └── Server/                   # ASP.NET Core 服务端示例
├── docs/                         # 项目文档
├── CLAUDE.md                     # 项目指令
└── AttnSoft.AutoUpdate.sln       # 解决方案文件 (VS 2026)
```

### 1.2 核心项目

| 项目 | 文件 | Target Frameworks | 输出类型 |
|------|------|-------------------|---------|
| **AttnSoft.AutoUpdate** | `AttnSoft.AutoUpdate.csproj` | net461; net6.0; net6.0-windows; net10.0 | ClassLibrary |
| **AttnSoft.Upgrade** | `AttnSoft.Upgrade.csproj` | net10.0 (AOT 编译) | Exe |
| **ConsoleUpdate** | `ConsoleUpdate.csproj` | net10.0 | Exe (示例) |
| **WinFormUpdate** | `WinFormUpdate.csproj` | net461 | WinExe (示例) |

### 1.3 关键技术特性

- **中间件管道架构**: 仿 ASP.NET Core 中间件模式，可插拔的更新流程
- **多框架兼容**: 通过条件编译 `#if NETFRAMEWORK` / `#if !NETFRAMEWORK` 统一代码库
- **AOT 编译**: Upgrade 执行器使用 .NET 10 AOT 原生编译，无需运行时
- **差分更新**: 基于 bsdiff 算法的二进制差分，支持全量更新和增量更新
- **嵌入式升级器**: Upgrade.exe 作为 EmbeddedResource 嵌入核心库，运行时自动提取
- **跨平台升级器**: 非 Windows 平台 Upgrade 无 `.exe` 扩展名（`OperatingSystem.IsWindows()`，见 `UpgradMiddleware.cs:27`）
- **安全加固**: 路径遍历攻击防护（解压条目名 + `StartAppCmd` 两处）、残留进程清理
- **稳健文件替换**: 临时文件写入 + 重试删除机制（最多 5 次，间隔 500ms），避免文件占用导致升级失败
- **JSON 兼容性垫片**: .NET Framework 下提供 `JsonPropertyNameAttribute` 兼容实现，统一代码库

---

## 2. 核心架构

### 2.1 中间件管道 (Middleware Pipeline)

**设计模式**: 责任链 + 洋葱模型

#### 2.1.1 核心接口

**`IApplicationMiddleware<TContext>`**
- 文件: `Application/IApplicationMiddleware.cs:9-18`
- 定义中间件契约，`InvokeAsync(next, context)` 方法接收下一个中间件委托

```csharp
public interface IApplicationMiddleware<TContext>
{
    Task InvokeAsync(ApplicationDelegate<TContext> next, TContext context);
}
```

**`ApplicationDelegate<TContext>`**
- 文件: `Application/ApplicationBuilder.cs:17`
- 委托定义: `delegate Task ApplicationDelegate<TContext>(TContext context)`

#### 2.1.2 管道构建器

**`ApplicationBuilder<TContext>`**
- 文件: `Application/ApplicationBuilder.cs:22-186`
- 关键方法:
  - `Use<TMiddleware>()` - 第 143 行，从 DI 容器解析中间件并注册
  - `Build()` - 第 70 行，反向折叠中间件列表构建洋葱管道
  - `When(predicate, handler)` - 第 96 行，条件中间件

- 管道构建算法（第 70-78 行）: 从 fallbackHandler 开始，**逆序** 包裹中间件，形成洋葱模型

```
请求流向: MW1 → MW2 → MW3 → fallbackHandler → MW3 → MW2 → MW1
注册顺序: Use(MW1); Use(MW2); Use(MW3);
```

#### 2.1.3 DI 容器适配

**`ApplicationServiceCollection`**
- 文件: `Application/Service/ApplicationServiceCollection.cs:1-71`
- .NET Core+: 直接使用 `Microsoft.Extensions.DependencyInjection.ServiceCollection` (第 67-70 行)
- .NET Framework: 自定义轻量级 DI 容器，支持 `AddSingleton` / `AddTransient` (第 16-64 行)
  - 使用 `ConcurrentDictionary` 存储服务工厂和单例实例
  - `GetSingletonInstance()` - 第 34 行，线程安全的懒加载单例

### 2.2 更新流程管道

**`UpdateApp.CreateBuilder()`** 方法（`UpdateApp.cs:28-40`）按以下顺序注册 8 个中间件:

| 顺序 | 接口 | 实现类 | 文件 | 行号 | 职责 |
|------|------|--------|------|------|------|
| 1 | `ICheckCompletion` | `CheckCompletionMiddleware` | Middlewares/CheckCompletionMiddleware.cs | 8-32 | 检测是否上次升级成功后被重新启动，若是则触发 `OnUpdateCompleted` |
| 2 | `ICheckUpdate` | `CheckUpdateMiddleware` | Middlewares/CheckUpdateMiddleware.cs | 9-47 | 获取服务端版本信息，比较版本号，决定是否更新 |
| 3 | `IBackup` | `BackupMiddleware` | Middlewares/BackupMiddleware.cs | 10-30 | 备份当前程序到 `app-{ClientVersion}` 目录 |
| 4 | `IDownload` | `DownloadMiddleware` | Middlewares/DownloadMiddleware.cs | 10-40 | 下载升级包到临时目录 |
| 5 | `IHashCheck` | `HashCheckMiddleware` | Middlewares/HashCheckMiddleware.cs | 9-36 | SHA256 校验升级包完整性 |
| 6 | `IDecompress` | `DecompressMiddleware` | Middlewares/CompressMiddleware.cs | 11-32 | 解压升级包到临时目录 |
| 7 | `IUpgrad` | `UpgradMiddleware` | Middlewares/UpgradMiddleware.cs | 5-64 | 从嵌入资源中提取 Upgrade.exe 到程序目录 |
| 8 | `IStartUpgrad` | `StartUpgradMiddleware` | Middlewares/StartUpgradMiddleware.cs | 14-93 | 写入 `newVersionInfo.json`，启动 Upgrade.exe，然后自杀当前进程 |

#### 2.2.1 完整更新流程图

```
┌─────────────────────────────────────────────────────────────────────┐
│                    主程序进程 (Process A)                             │
│                                                                     │
│  ┌─ CheckCompletion ─┐                                              │
│  │ 检查 AttnSoft.AutoUpdate.Successful 参数                          │
│  │ 若有 → 触发 OnUpdateCompleted，结束                              │
│  ├─ CheckUpdate ─────┤                                              │
│  │ 调用 OnGetUpdateVersionInfo 获取版本列表                          │
│  │ GetUpdateVersion() 查找最大兼容版本                               │
│  │ 若无新版本 → 结束                                                 │
│  │ 若有 → 触发 OnFindNewVersion(可自定义UI)                          │
│  ├─ Backup ──────────┤                                              │
│  │ 复制当前程序到 app-{version} 备份目录                             │
│  ├─ Download ────────┤                                              │
│  │ FileDownloader 下载 ZIP 包到 TempPath                             │
│  ├─ HashCheck ───────┤                                              │
│  │ SHA256 校验下载包                                                 │
│  ├─ Decompress ──────┤                                              │
│  │ 解压 ZIP 到 PatchPath                                            │
│  ├─ Upgrad ──────────┤                                              │
│  │ 从 EmbeddedResource 提取 Upgrade.exe                              │
│  ├─ StartUpgrad ─────┤                                              │
│  │ ① 调用 OnBeforeInstall 或直接执行 ExeUpdateAsync()               │
│  │ ② 写入 newVersionInfo.json                                       │
│  │ ③ 启动 Upgrade.exe (--appPath --backupPath --patchPath)          │
│  │ ④ Process.GetCurrentProcess().Kill()  ← 自杀                     │
│  │ ⑤ 清理 TempPath                                                  │
└─────────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────────┐
│                    升级执行器进程 (Process B: Upgrade.exe)            │
│                                                                     │
│  UpgradApp.StartInstall():                                          │
│  ① 解析命令行参数 (--appPath, --backupPath, --patchPath)             │
│  ② 读取 newVersionInfo.json → VersionInfo                           │
│  ③ DifferentialCore.Dirty() 执行差分/全量安装                        │
│  ④ 清理 patchPath, 移动 newVersionInfo.json → Version.json          │
│  ⑤ StartApp() → 启动主程序(带 AttnSoft.AutoUpdate.Successful 参数)   │
│  ⑥ 清理备份目录, 自杀                                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. 核心类详解

### 3.1 入口类

#### `UpdateApp`
- 文件: `UpdateApp.cs:12-93`
- 继承自 `ApplicationBuilder<UpdateContext>`
- **`CreateBuilder(context)`** - 第 28 行: 工厂方法，创建 UpdateApp 实例并按序注册 8 个中间件
- **`StartUpdateAsync()`** - 第 46 行: 调用 `Build().Invoke(Context)` 执行管道
- **`GetUpdateVersion(versions, context)`** - 第 64 行:
  - 按版本号降序排列
  - 查找第一个 > ClientVersion 且 RequiredMinVersion <= ClientVersion 的版本
  - 跳过 SkipVersion 标记的版本

#### `UpdateContext`
- 文件: `UpdateContext.cs:17-178`
- 更新上下文的载体，包含所有配置和状态:

| 属性 | 行号 | 说明 |
|------|------|------|
| `UpdateUrl` | 61 | 版本信息获取地址 |
| `UpgradName` | 66 | 升级器名称，默认 "Upgrade" |
| `StartAppCmd` | 72-84 | 主程序名称（无 .exe），未设置时自动获取当前进程主模块名 |
| `IsMainUpdate` | 89 | 是否需要更新主程序 |
| `ClientVersion` | 92-114 | 客户端版本，优先从 LocalVerManager 读取，否则从 EntryAssembly 获取 |
| `LocalVerManager` | 116-126 | 本地版本管理器（懒加载） |
| `UpdateVersion` | 144 | 目标更新版本 |
| `AppPath` | 146-158 | 应用程序目录，自动获取当前进程主模块所在目录 |
| `BackupPath` | 159 | 备份目录 |
| `PatchPath` | 160 | 补丁解压目录 |
| `TempPath` | 164 | 临时下载目录 |
| `ZipFileName` | 169 | 下载的 ZIP 包完整路径 |
| `ReportUrl` | 174 | 上报地址 |
| `AppSecretKey` | 176 | 应用密钥 |

- **事件回调**:
  - `OnGetUpdateVersionInfo` (第 20 行) - 自定义获取版本信息
  - `OnFindNewVersion` (第 24 行) - 发现新版本时
  - `OnDownloadCompleted` (第 27 行) - 下载完成
  - `OnDownloadException` (第 29 行) - 下载失败
  - `OnDownloadProgressChanged` (第 31 行) - 下载进度
  - `OnUpdateException` (第 33 行) - 更新异常
  - `OnBeforeInstall` (第 37 行) - 安装前
  - `OnUpdateCompleted` (第 40 行) - 更新完成

  > ⚠️ **线程契约（4.0.0 起）**：以上事件一律在**线程池线程**触发，**不再回到宿主 UI 线程**。
  > 库不再替消费者保持 `SynchronizationContext`——WinForms/WPF 消费者须在回调里自行
  > `InvokeRequired` / `Invoke` 归位。消费者自己的 `await StartUpdateAsync()` 之后仍回到其原上下文。
  > 依据：核心库 29 处 `await` 全部 `ConfigureAwait(false)`，且 `UpdateApp.StartUpdateAsync`
  > 用 `Task.Run` 把整条管道交棒线程池（后者还顺带解决了 net461 `WebClient` 内部
  > `AsyncOperation` 自行投递上下文的问题，实测 `Post` 由 12 次降为 0 次）。

- **`Services`** (第 42 行): `ApplicationServiceCollection` 实例
- **构造函数** (第 47-57 行): 注册 8 个中间件为单例服务

#### `UpdateContextExtensions`
- 文件: `UpdateContextExtensions.cs:16-118`
- 扩展方法:
  - **`UseOss()`** - 第 18 行: 设置 `OnGetUpdateVersionInfo` 为 GET 请求获取 version.json
  - **`UseWebApi()`** - 第 64 行: 设置 `OnGetUpdateVersionInfo` 为 POST 请求 `{Version, AppKey}`
- 条件编译: `#if !NETFRAMEWORK` 使用 HttpClient，否则使用 WebClient

### 3.2 数据模型

#### `VersionInfo`
- 文件: `VersionInfo.cs:1-72`
- **重构**: 移除条件编译，统一为单个类（所有平台都带 `[JsonPropertyName]` 属性）
- .NET Framework 下通过 `JsonPropertyNameAttribute.cs` 提供兼容垫片（空属性，不影响 Newtonsoft.Json）

| 属性 | 行号 | 类型 | 说明 |
|------|------|------|------|
| `RecordId` | 9 | int | 记录 ID |
| `Version` | 12 | Version? | 版本号 |
| `ReleaseDate` | 15 | DateTime? | 发布日期 |
| `Url` | 18 | string | 补丁包下载地址 |
| `Hash` | 21 | string? | SHA256 哈希值 |
| `StartAppCmd` | 27 | string? | 启动程序命令 |
| `RequiredMinVersion` | 33 | string? | 升级所需的最低版本 |
| `IsForcibly` | 39 | bool | 是否强制更新 |
| `CanSkip` | 45 | bool | 是否可跳过 |
| `Desc` | 51 | string? | 更新描述 |
| `UpdateLogUrl` | 57 | string | 更新日志地址 |
| `BlackFormats` | 60 | string[] | 黑名单文件格式 |
| `BlackFiles` | 63 | string[] | 黑名单文件 |
| `SkipDirectorys` | 66 | string[] | 跳过的目录（原 `string[]?`，已改为不可空） |
| `SkipVersion` | 69 | Version? | 跳过的版本号 |

#### `VersionInfoList`
- 文件: `JsonContent/VersionInfoList.cs:16-27`
- 继承 `List<VersionInfo>`，用于 JSON 反序列化

#### `VersionInfoJsonContext` (AOT JSON 上下文)
- 文件: `JsonContent/VersionInfoJsonContext.cs:4-8`
- `[JsonSerializable(typeof(VersionInfo))]` - 用于 AOT 预生成 JSON 元数据

#### `VersionRespJsonContext`
- 文件: `JsonContent/VersionInfoList.cs:7-12`
- `[JsonSerializable(typeof(VersionInfoList))]`

### 3.3 中间件详解

#### 3.3.1 `CheckCompletionMiddleware`
- 文件: `Middlewares/CheckCompletionMiddleware.cs:12-32`
- **`CheckIsCompletion()`** - 第 22 行: 检查命令行参数是否包含 `"AttnSoft.AutoUpdate.Successful"`
- 如果是升级后首次启动，触发 `OnUpdateCompleted` 回调

#### 3.3.2 `CheckUpdateMiddleware`
- 文件: `Middlewares/CheckUpdateMiddleware.cs:13-47`
- 第 18 行: 优先使用 `context.OnGetUpdateVersionInfo`（用户自定义）
- 第 24 行: 默认回退到 OSS 方式 (GET 请求)
- 第 31 行: 调用 `UpdateApp.GetUpdateVersion()` 获取目标版本
- 第 39 行: 如有 `OnFindNewVersion` 回调，将后续管道控制权交给用户（可显示 UI）

#### 3.3.3 `BackupMiddleware`
- 文件: `Middlewares/BackupMiddleware.cs:14-30`
- 第 18-19 行: 备份路径 = `AppPath + "app-" + ClientVersion`
- 第 22-23 行: 将 `SkipDirectorys` 注册到 `BlackListManager`
- 第 27 行: 调用 `StorageManager.Backup()` 执行备份

#### 3.3.4 `DownloadMiddleware`
- 文件: `Middlewares/DownloadMiddleware.cs:16-64`
- 第 20 行: 包名由 `ResolvePackageName(url)` 得出（取 `Uri.AbsolutePath`，丢掉 query 与 fragment）
- 第 22 行: 临时目录 = `StorageManager.GetTempDirectory("main_temp")`
- 第 29-30 行: 创建 `FileDownloader` 实例，**把 `context.DownloadStallTimeoutMs` 复制过去**
  （消费者从不构造 `FileDownloader`，配置项只能挂在 `UpdateContext` 上再由这里转交），
  再转发进度/完成/异常三个事件
- 第 37 行: 异步下载；第 39-44 行捕获异常，上报 `OnUpdateException` 后 **return，不进入 `next`**
- 第 52 行: **`ResolvePackageName()`** — 空名或残留非法字符时兜底为 `update_package.zip`

#### 3.3.5 `HashCheckMiddleware`
- 文件: `Middlewares/HashCheckMiddleware.cs:13-36`
- 第 17-27 行: 如果 `UpdateVersion.Hash` 不为空，计算下载文件的 SHA256 并比对
- 第 33 行: 调用 `HashAlgorithmService.ComputeHash()`

#### 3.3.6 `DecompressMiddleware`
- 文件: `Middlewares/CompressMiddleware.cs:15-32`
- 第 20 行: 解压到 `StorageManager.GetTempDirectory()` → `patchs` 子目录
- 第 26 行: 调用 `CompressionService.Decompress()`

#### 3.3.7 `UpgradMiddleware`
- 文件: `Middlewares/UpgradMiddleware.cs:7-144`
- **关键逻辑**: 从嵌入资源中提取 Upgrade.exe
- 第 22-28 行: 资源名条件编译 + 跨平台扩展名
  - NETFRAMEWORK: `"AttnSoft.AutoUpdate.Upgrade.Framework.Upgrade.exe"`，扩展名固定 `.exe`
  - 其他: `"AttnSoft.AutoUpdate.Upgrade.AOT.Upgrade.exe"`，扩展名由 `OperatingSystem.IsWindows()` 决定（Windows 为 `.exe`，非 Windows 为空字符串）
- 第 35 行: **临时文件写入**：先写入 `Upgrade_{Guid}.tmp{exeExtension}`，避免直接覆盖被占用的文件
- 第 40-42 行: 使用 `await fsOpen.CopyToAsync(fsSave)` 替代原 `while` 循环写入
- 第 46 行: **杀掉残留进程**：调用 `KillProcess("Upgrade")` 清理可能残留的 Upgrade 进程
- 第 49-68 行: **重试删除机制**：删除旧文件前最多重试 5 次，每次间隔 500ms（捕获 `IOException`）
- 第 70 行: `File.Move(tempFilename, filename)` 原子替换
- 第 74-99 行: 如果嵌入资源不存在（降级方案），从 patchPath 查找 Upgrade 相关文件（含 `.deps.json`, `.runtimeconfig.json`）并复制到 sourcePath
- **`KillProcess(processName)`** - 第 114-143 行: 杀掉指定名称的残留进程，跳过自身进程 ID，等待 5 秒超时

#### 3.3.8 `StartUpgradMiddleware`
- 文件: `Middlewares/StartUpgradMiddleware.cs:14-133`
- **`ExeUpdateAsync(context)`** - 第 24 行:
  - 第 29 行: 定义 `newVersionInfo.json` 文件名
  - 第 34-38 行: 如已存在则先设置 Normal 属性再删除
  - 第 39-42 行: 如 StartAppCmd 为空则使用默认值
  - 第 44-53 行: **安全校验**：检查 `StartAppCmd` 不包含 `\`、`/`、`..` 路径遍历字符，抛出 `SecurityException`
  - 第 54-58 行: 序列化 VersionInfo 到 JSON（条件编译选择 JsonSerializer）
  - 第 62-72 行: 构建命令行参数 `--appPath`, `--backupPath`, `--patchPath`, **`--mainPid`**（新增，传递当前进程 ID）
  - 第 74-81 行: 配置 ProcessStartInfo（`UseShellExecute = false` + `CreateNoWindow = true`）
  - 第 83-95 行: `Process.Start()` 启动 Upgrade.exe，**返回 null 时抛出 `InvalidOperationException`**

  > **v4.0.0 变更 — `runas` 提权块已删除。** 原先此处有 `#if WINDOWS` 包裹的
  > `UseShellExecute = true` + `Verb = "runas"` + `WindowStyle = Hidden`，但 `WINDOWS`
  > 在四个目标上**都不定义**（SDK 的 `GenerateTargetPlatformDefineConstants` 同时要求
  > `TargetFrameworkIdentifier == '.NETCoreApp'` 与 TFM 带 `-windows` 后缀，net461 与
  > 平台中立的 net6/8/10 各卡一条），该块从未编译——升级器一直是不提权启动的。
  > 删除是零行为变更。真要提权应由宿主自己以管理员运行、子进程继承权限。
  - **第 105 行**: `Environment.Exit(0)` 退出当前进程（原为 `Process.GetCurrentProcess().Kill()`）

- **`InvokeAsync()`** - 第 114 行:
  - 第 116-129 行: 如有 `OnBeforeInstall` 回调则调用它，**新增 try-catch 包裹，异常时触发 `OnUpdateException` 并 return**
  - 第 130 行: 直接调用 `ExeUpdateAsync()`

### 3.4 升级执行器 (AttnSoft.Upgrade)

#### `UpgradContext`
- 文件: `AttnSoft.Upgrade/UpgradContext.cs:11-85`
- 第 19-35 行: 解析命令行参数 `--appPath`, `--backupPath`, `--patchPath`
- 第 49-66 行: 读取 `newVersionInfo.json` 并反序列化为 `VersionInfo`
- 第 69-80 行: 将 BlackFiles/BlackFormats/SkipDirectorys 注册到 BlackListManager

#### `UpgradApp`
- 文件: `AttnSoft.Upgrade/UpgradApp.cs:10-71`
- **`StartInstall()`** - 第 13 行:
  - 第 32 行: `DifferentialCore.Instance?.Dirty(sourcePath, targetPath, backupDirectory)` 执行安装
  - 第 34 行: 清理 patchPath
  - 第 40-41 行: 删除旧的 Version.json，移动 newVersionInfo.json → Version.json
  - 第 43 行: 调用 `StartApp()`

- **`StartApp()`** - 第 51 行:
  - 第 55 行: 拼接主程序路径
  - 第 60 行: 启动主程序带 `AttnSoft.AutoUpdate.Successful` 参数
  - 第 64 行: 清理备份目录
  - 第 68 行: 自杀

#### `Program`
- 文件: `AttnSoft.Upgrade/Program.cs:6-29`
- 第 18 行: 创建 `UpgradApp` 实例
- 第 19 行: 调用 `StartInstall()`

### 3.5 差分更新引擎

#### `DifferentialCore` (单例)
- 文件: `AttnSoft.Upgrade/Differential/DifferentialCore.cs:17-277`
- 第 19-37 行: 线程安全的懒加载单例模式
- 常量:
  - `PATCH_FORMAT = ".patch"` (第 21 行)
  - `DELETE_FILES_NAME = "generalupdate_delete_files.json"` (第 22 行)

- **`Dirty(sourcePath, targetPath, backupDirectory)`** - 第 82 行 (安装阶段):
  - 第 92-93 行: 获取补丁包文件和旧程序文件列表
  - 第 94 行: `HandleDeleteList()` - 处理需删除的文件
  - 第 96-106 行: 遍历旧文件，查找匹配的 `.patch` 文件，调用 `DirtyPatch()` 应用差分补丁
  - 第 107 行: `DirtyUnknow()` - 处理全新文件（非差分）
  - 第 111 行: 失败时 `Rollback()` 回滚

- **`Clean(sourcePath, targetPath, patchPath)`** - 第 39 行 (制作补丁包阶段):
  - 第 44 行: 比较新旧目录
  - 第 56-59 行: 对变化文件生成 `.patch` 差分文件
  - 第 64 行: 对新增文件直接复制
  - 第 68-74 行: 生成需删除的文件列表 JSON

- **`DirtyPatch(appPath, patchPath)`** - 第 152 行:
  - 第 159 行: 生成临时文件名
  - 第 160 行: 调用 `BinaryHandler.Dirty()` 应用二进制补丁

- **`DirtyUnknow()`** - 第 167 行:
  - 第 178 行: 比较当前程序目录和补丁目录
  - 第 179-192 行: 复制补丁中不存在于当前程序的新文件

- **`Rollback()`** - 第 207 行: 从备份目录恢复已安装的文件

- **`HandleDeleteList()`** - 第 126 行:
  - 读取 `generalupdate_delete_files.json`，根据 Hash 匹配需删除的旧文件

#### `BinaryHandler`
- 文件: `AttnSoft.Upgrade/Differential/Binary/BinaryHandler.cs:10-654`
- 基于 **bsdiff** 算法的二进制差分工具

- **`Clean(oldFile, newFile, patchPath)`** - 第 30 行 (生成补丁):
  - 第 46 行: 文件头签名 `0x3034464649445342` ("BSDIFF40")
  - 第 65 行: `SuffixSort()` 对旧文件构建后缀数组
  - 第 67-68 行: 创建 diff 块 (db) 和 extra 块 (eb)
  - 第 82-185 行: 扫描新文件，计算与旧文件的差异
    - 第 73 行: 使用 BZip2OutputStream 压缩控制块
    - 第 171-179 行: 写入三元组 (lenf, lenb, offset)
  - 第 193-196 行: 压缩 diff 块
  - 第 203-206 行: 压缩 extra 块
  - 第 209-211 行: 回写文件头

- **`Dirty(oldFile, patchPath, newFile)`** - 第 231 行 (应用补丁):
  - 第 269 行: 读取 32 字节文件头
  - 第 273 行: 验证 "BSDIFF40" 签名
  - 第 301-303 行: 并行解压控制块、diff 块、extra 块
  - 第 310-368 行: 按三元组指令重建新文件
    - 第 326-348 行: 将 diff 块 + 旧文件数据 → 还原部分新文件
    - 第 355-365 行: 直接复制 extra 块
    - 第 368 行: 偏移旧文件位置
  - 第 376-377 行: 删除旧文件，移动新文件

- **`SuffixSort()`** - 第 530 行: 后缀数组排序算法（用于 bsdiff 匹配）
- **`Split()`** - 第 445 行: 三路快速排序

#### `BZip2OutputStream` / `BZip2InputStream`
- 文件: `AttnSoft.Upgrade/Differential/Binary/BZip2OutputStream.cs` / `BZip2InputStream.cs`
- BZip2 压缩/解压实现，用于差分文件的压缩

### 3.6 文件操作层 (GeneralUpdate.Common.FileBasic)

#### `StorageManager`
- 文件: `Common/FileBasic/StorageManager.cs:11-262`
- 密封类，文件操作的核心管理器

| 方法 | 行号 | 说明 |
|------|------|------|
| `Except(leftPath, rightPath)` | 23 | 以左侧为基准，找出右侧不存在的文件 |
| `Compare(leftDir, rightDir)` | 36 | 比较两个目录：以 `RelativePath` 为身份键建字典，返回 ComparisonResult |
| `GetTempDirectory(name)` | 70 | 创建临时目录 `generalupdate_{date}_{name}` |
| `DeleteDirectory(targetDir)` | 82 | 递归删除目录（先设置 Normal 属性） |
| `GetAllFiles(path, skipDirectorys)` | 84 | 递归获取文件列表，跳过指定目录 |
| `Backup(sourcePath, backupPath, directoryNames)` | 150 | 备份目录（跳过指定目录） |
| `Restore(backupPath, sourcePath)` | 184 | 从备份恢复 |
| `ReadFileNode(path, rootPath)` | 217 | 递归读取文件节点，计算 SHA256 Hash |

#### `FileNode`
- 文件: `Common/FileBasic/FileNode.cs:5-55`
- 文件清单项，含文件信息与相对路径
- 属性: `Id`, `Name`, `FullName`, `Path`, `Hash`, `RelativePath`
- **`Equals()`** - 第 43 行: 按 Hash + Name 比较

> **v4.0.0 变更 — `FileTree` 已整体删除。** 原先 `FileNode` 是二叉排序树的节点
> （`Left`/`Right`/`Add`/`Search`/`SearchParent`/`InfixOrder`）。两个致命问题同源：
> `Id` 由 `Interlocked.Increment` 自增，插入顺序严格递增使 `node.Id < Id` 恒为 false，
> 树**永远只往 Right 挂**、退化成一条纯右链——树高等于文件数，实测约 9500 个文件即
> `StackOverflowException`（不可捕获）；而 `Compare` 按树的**位置**而非路径比对，
> 插入单个文件就会大面积误报差异（实测 1500 文件插 1 个报 1506）。
> 现在 `StorageManager.Compare` 用 `Dictionary<RelativePath, FileNode>` 比对，递归消失。

#### `ComparisonResult`
- 文件: `Common/FileBasic/ComparisonResult.cs:8-41`
- 比较结果: `LeftNodes` (仅左侧有), `RightNodes` (仅右侧有), `DifferentNodes` (不同)

#### `BlackListManager` (单例)
- 文件: `Common/FileBasic/BlackListManager.cs:7-129`
- 第 10-43 行: 双重锁懒加载单例
- 默认黑名单格式 (第 12-20 行): `.patch`, `.zip`, `.rar`, `.tar`, `.json`, `.pdb`
- 默认跳过目录 (第 24 行): `app-`, `fail`
- **`IsBlacklisted(path)`** - 第 117 行: 检查文件扩展名或文件名是否在黑名单
- **`IsSkipDirectory(dir)`** - 第 125 行: 检查目录是否在跳过列表中

### 3.7 压缩层

#### `CompressionService`
- 文件: `Common/Compress/CompressionService.cs:8-31`
- 静态门面，内部使用 `ZipCompressionStrategy`

#### `ICompressionStrategy`
- 文件: `Common/Compress/ICompressionStrategy.cs:4-9`
- 接口: `Compress()` / `Decompress()`

#### `ZipCompressionStrategy`
- 文件: `Common/Compress/ZipCompressionStrategy.cs:13-227`
- 第 15-28 行: 注册 GB2312 编码支持（中文文件名兼容）
- **`Compress()`** - 第 37 行: 支持目录和单文件压缩，支持更新已有 ZIP
- **`Decompress()`** - 第 132 行: 解压 ZIP 到目标目录
  - 第 147 行: `destRoot` 用 `Path.GetFullPath(...).TrimEnd(分隔符)` 规范化
  - 第 170-174 行: **Zip Slip 断言** — 条目解析后必须以 `destRoot + 分隔符` 为前缀，否则抛 `InvalidDataException`
  - 第 191 行: `catch (InvalidDataException) { throw; }`，让恶意拒绝不被包成通用 `Exception`
- **`GetAllDirList()`** - 第 210 行: 递归获取文件列表及相对路径

### 3.8 下载层

两个 `FileDownloader` 是 `#if !NETFRAMEWORK` / `#if NETFRAMEWORK` 分开的**同名同 API** 类，
对外行为刻意保持一致：不校验服务器证书、停滞超时、可选 `CancellationToken`、
失败发事件 → 删半包 → rethrow。

#### `FileDownloader` (.NET 6/8/10 版)
- 文件: `Common/Download/HttpClientDownloader.cs:17-135`
- 第 31 行: `DownloadStallTimeoutMs`，默认 20000，`0` = 关闭
- 第 33 行: `DownloadFileAsync(url, filePath, CancellationToken ct = default)` —— 可选参数，源码兼容
- 第 38-41 行: `https` 时打一条下载侧 Warning（措辞见 [LOGGING.md](LOGGING.md)）
- 第 47-50 行: `new HttpClient(new HttpClientHandler { ServerCertificateCustomValidationCallback = (…) => true })`，
  handler 由 `HttpClient` 托管，不单独 `Dispose`
- 第 53 行: `ResponseHeadersRead` 模式获取 Content-Length
- 第 55-58 行: 拿不到长度即抛 `InvalidDataException`（不再只发事件就 return）
- 第 71-83 行: 流式读取（64KB 缓冲区），**每次读挂一个 linked CTS + `CancelAfter(stallMs)`**
- 第 85-90 行: 进度百分比计算
- 第 100-107 行: 停滞触发的取消换算成 `TimeoutException`（区别于消费者主动取消）
- 第 108-110 行: 其余失败发事件 → 删除半包 → **rethrow**

#### `FileDownloader` (.NET Framework 版)
- 文件: `Common/Download/WebClientDownloader.cs:15-120`
- 第 40 行: 用 `UpgradeWebClient`（见下）而非裸 `WebClient`
- 第 41 行: `ct.Register(() => client.CancelAsync())` —— `WebClient` 不认 token，只能这样桥接
- 第 45-50 行: **停滞看门狗**（`Timer`），到点置 `stalled` 标记并 `CancelAsync()`
- 第 52-57 行: 每来一次进度就重新上弦；**下载一开始就先上一次弦**，否则「连上就一句话不说」的服务端照样挂死
- 第 61-66 行: `DownloadFileCompleted` **只在成功时**发 `OnDownloadCompleted`（见下方 v4.0.0 变更）
- 第 71-95 行: 停滞 → `TimeoutException`；`ct` 要求取消 → 统一换算成 `OperationCanceledException`；其余照旧
- 第 99-108 行: `ResetWatchdog` 吞 `ObjectDisposedException`（事件线程可能在释放后还补一次回调）

#### `UpgradeWebClient`
- 文件: `Common/Download/WebClientDownloader.cs:141-152`（`internal`，`UpdateContextExtensions` 也用）
- 覆写 `GetWebRequest(Uri)`，在**实例级**设 `HttpWebRequest.ServerCertificateValidationCallback`
- **绝不能用 `ServicePointManager.ServerCertificateValidationCallback`** —— 那是进程级全局，
  会污染宿主里其他组件的 TLS 信任判断。实测已确认不外泄：组件跑完后同进程裸 `HttpWebRequest`
  对同一自签服务仍失败，全局回调始终 `null`

#### 为什么两条通道都不校验服务器证书

取版本信息通道（`UpdateContextExtensions.cs:29`、`:77`）**早就** `=> true` 完全不校验，
而两条下载通道原先走系统默认 → 校验。这个不对称是**真 bug**：自签证书的 https 服务器会
「取版本信息成功、下载失败」（`UntrustedRoot`），升级卡死在下载步。补齐 `=> true` 是修断链，
不是放松安全——能中间人下载通道的人同样能改版本 JSON、连带换成恶意包的合法 `Hash`，
加校验挡不住任何人，只会挡住合法用法。**真正的信任根是包/清单签名，尚未实现。**

net461 侧**不设 TLS 协议版本**：`HttpWebRequest` 与 `ServicePoint` 在 .NET Framework 上
都没有 `SecurityProtocol` 实例属性（只有进程级 `ServicePointManager.SecurityProtocol`），
而宿主 target ≥4.6 时默认已含 TLS 1.2。宿主若 ≤4.5.2 会握手失败，**本包不处理**。

> **v4.0.0 变更 — 下载失败不再被吞。** 两个版本原先都只发 `OnDownloadException` 而不抛，
> `DownloadMiddleware` 因此无条件继续管道。危险点不是报错难看：`Hash` 为空时
> `ZipCompressionStrategy.Decompress` 对不存在的文件是 `if (!fileInfo.Exists) return;`
> 静默返回，于是半个升级包会被当成有效内容一路解压、安装下去。

> **v4.0.0 变更 — net461 失败时 `OnDownloadException` 由 2 次变 1 次。** 原先
> `DownloadFileCompleted`（`e.Error` 分支）和 `DownloadFileTaskAsync` 抛出的 catch **各** invoke
> 一次，消费者弹两遍错误框（实测计数 `=2`）。现在失败与取消全交给 catch 通知。
> 另外 `e.Cancelled` 分支原先在事件里发 `OperationCanceledException("Download was canceled.")`，
> 现在由 catch 发出，消息不同。

### 3.9 哈希层

#### `HashAlgorithmBase`
- 文件: `Common/HashAlgorithms/HashAlgorithmBase.cs:7-36`
- 抽象基类: `ComputeHash()` 返回十六进制字符串，`ComputeHashBytes()` 返回字节数组
- **`GetHashAlgorithm()`** - 第 35 行: 抽象方法，由子类实现

#### `Sha256HashAlgorithm`
- 文件: `Common/HashAlgorithms/Sha256HashAlgorithm.cs:5-8`
- 继承 `HashAlgorithmBase`，返回 `SHA256.Create()`

#### `HashAlgorithmService`
- 文件: `Common/HashAlgorithms/HashAlgorithmService.cs:8-26`
- 内部静态类，封装 SHA256 操作
- `ComputeHash()`, `ComputeHashBytes()`, `HashEquals()`

### 3.9 JsonPropertyNameAttribute 兼容垫片

#### `JsonPropertyNameAttribute`
- 文件: `JsonPropertyNameAttribute.cs:1-15`
- **仅 .NET Framework 下生效**（`#if NETFRAMEWORK`）
- 在 `System.Text.Json.Serialization` 命名空间下提供空的 `JsonPropertyNameAttribute`，使 .NET Framework 能编译使用 `[JsonPropertyName]` 的代码
- 实际序列化由 Newtonsoft.Json 处理，该属性被忽略

### 3.10 日志系统

#### `UpdateLog`（v4.0.0 重写）
- 文件: `Log/UpdateLog.cs`
- 静态门面，类型直接用 Microsoft.Extensions.Logging 的 `LogLevel` / `ILogger`
- 默认 sink 是 `TraceUpdateLogger`（写 `System.Diagnostics.Trace`），**惰性创建**——自带 Sink 的消费者不会被它改 `Trace.AutoFlush`
- `Sink` / `MinimumLevel` / `Category` 三个静态属性；`Category` 必须在 `UseMicrosoftLogging` **之前**设
- net461 与零依赖的 Upgrade.exe 走 `Log/MelShim.cs` 的兼容定义，由 `HAS_MEL` 常量区分（不能用 TFM 条件替代）

#### 其余日志文件
- `Log/TraceUpdateLogger.cs` — 默认 sink，写 `Trace`
- `Log/FileUpdateLogger.cs` — 逐行落盘的 `ILogger` 实现
- `Log/MelShim.cs` — `#if !HAS_MEL` 下的 `LogLevel` / `EventId` / `ILogger` 兼容定义
- `Log/UpdateLogExtensions.cs` — `UseMicrosoftLogging`（`#if !NETFRAMEWORK`，不被 Upgrade.exe Link）

> **v4.0.0 破坏性变更**：`LoggerFactory`（`Initialize`/`Restore`/`LogPath`）与 `TimestampWriter`
> 已删除，组件不再重定向 `Console.Out`。完整用法、五种拦截方式与迁移说明见 **[LOGGING.md](LOGGING.md)**。

### 3.11 JSON 层

#### `DefaultJsonConvert`
- 文件: `Common/JsonConvert/DefaultJsonConvert.cs:1-89`
- 静态单例: `DefaultJsonConvert.JsonConvert`

**NETFRAMEWORK 版** (第 2-48 行):
- 基于 `Newtonsoft.Json`
- 第 15 行: 注册 `VersionConverter` 处理 `System.Version` 类型
- `VersionConverter` (第 29-47 行): 序列化 Version 为字符串，反序列化时解析

**非 NETFRAMEWORK 版** (第 49-88 行):
- 基于 `System.Text.Json`
- 支持 `JsonTypeInfo<T>` 的 AOT 兼容模式 (第 68, 82 行)

#### AOT JSON 上下文
- `VersionInfoJsonContext` - `JsonContent/VersionInfoJsonContext.cs:7`
- `VersionRespJsonContext` - `JsonContent/VersionInfoList.cs:9`
- `FileNodesJsonContext` - `Common/JsonContext/FileNodesJsonContext.cs:7`

### 3.11 本地版本管理

#### `LocalVerManager`
- 文件: `Common/LocalVerManager.cs:11-53`
- 文件名: `Version.json` (第 13 行)
- **`GetVersionInfo()`** - 第 20 行: 从 AppPath/Version.json 读取本地版本信息
- **`SaveVersionInfo()`** - 第 41 行: 保存版本信息到文件

### 3.12 工具类

#### `Utils`
- 文件: `Common/Utils.cs:9-108`
- **`BuildArguments()`** - 第 16 行: 构建命令行参数，正确处理引号和转义
- **`PasteArguments.AppendArgument()`** - 第 32 行: 遵循 Windows 命令行解析规则（含反斜杠转义逻辑）

---

## 4. 策略模式 (AttnSoft.Upgrade)

### 4.1 平台策略

**`IStrategy`**
- 文件: `AttnSoft.Upgrade/Strategys/IStrategy.cs:9-30`
- 接口方法: `Execute()`, `StartApp()`, `ExecuteAsync()`, `Create(context)`

**`AbstractStrategy`**
- 文件: `AttnSoft.Upgrade/Strategys/AbstractStrategy.cs:9-43`
- 抽象基类，`Patchs = "patchs"` 常量
- **`Clear(path)`** - 第 38 行: 删除目录

**`WindowsStrategy`**
- 文件: `AttnSoft.Upgrade/Strategys/WindowsStrategy.cs:13-120`
- 第 17 行: `Create()` 保存上下文
- 第 19 行: `Execute()` 调用 `DifferentialCore.Dirty()` → `Clear()` → `StartApp()`
- 第 93 行: `StartApp()` 启动主程序并自杀

**`LinuxStrategy`**
- 文件: `AttnSoft.Upgrade/Strategys/LinuxStrategy.cs:1`
- 单行类: `public class LinuxStrategy : WindowsStrategy;` (完全继承 Windows 实现)

> **注意**: 当前 AttnSoft.Upgrade.csproj 中 (第 19-23 行)，`Strategys` 目录已被 `<Compile Remove>` 排除，实际使用的是 `UpgradApp` 直接调用 `DifferentialCore` 的简化流程。

---

## 5. 条件编译策略

项目使用 `#if NETFRAMEWORK` / `#if !NETFRAMEWORK` 实现跨框架兼容:

| 功能 | .NET Framework | .NET Core / .NET 5+ |
|------|---------------|---------------------|
| JSON | Newtonsoft.Json | System.Text.Json + Source Generator |
| HTTP | WebClient | HttpClient |
| DI | 自定义 ServiceCollection | Microsoft.Extensions.DependencyInjection |
| 编码注册 | 无需 | Encoding.RegisterProvider(CodePagesEncodingProvider.Instance) |
| Upgrade.exe | Framework 版本 (非 AOT) | AOT 原生编译版本 |
| Version 序列化 | 自定义 JsonConverter | System.Text.Json 内置支持 |

### 5.1 嵌入资源条件编译

`AttnSoft.AutoUpdate.csproj` 第 60-65 行:
```xml
<!-- .NET Framework 使用 Framework 版本 -->
<ItemGroup Condition="'$(TargetFrameworkIdentifier)' == '.NETFramework'">
    <EmbeddedResource Include="Upgrade\Framework\Upgrade.exe" />
</ItemGroup>
<!-- 其他平台使用 AOT 版本 -->
<ItemGroup Condition="'$(TargetFrameworkIdentifier)' != '.NETFramework'">
    <EmbeddedResource Include="Upgrade\AOT\Upgrade.exe" />
</ItemGroup>
```

### 5.2 编译排除项

`AttnSoft.AutoUpdate.csproj` 第 29-44 行:
- `Common/JsonContext/**` - 已排除（使用 JsonContent/ 下的版本）
- `Common/Object/**` - 已排除
- `Md5HashAlgorithm.cs`, `Sha1HashAlgorithm.cs` - 已排除（仅保留 SHA256）
- `UI/WinForm/FmUpdate.cs` - 已排除（使用示例项目中的版本）

---

## 6. 版本信息协议

### 6.1 OSS 模式

服务端提供 `version.json` 文件（HTTP GET 可访问），格式:

```json
[
    {
        "RecordId": 1,
        "Version": "1.0.0.0",
        "ReleaseDate": "2025-01-15T09:23:19",
        "Url": "http://example.com/update.zip",
        "Hash": "sha256hashvalue",
        "StartAppCmd": "MyApp.exe",
        "RequiredMinVersion": "0.9.0.0",
        "IsForcibly": false,
        "CanSkip": true,
        "Desc": "更新说明",
        "UpdateLogUrl": "",
        "BlackFormats": [".patch", ".zip"],
        "BlackFiles": [],
        "SkipDirectorys": ["app-", "fail"],
        "SkipVersion": null
    }
]
```

### 6.2 WebApi 模式

客户端 POST 到服务端:
```json
{ "Version": "1.0.0.0", "AppKey": "secret" }
```

服务端返回与 OSS 模式相同的 JSON 数组。

### 6.3 服务端示例

**`Examples/Server/Program.cs`**:
- 第 17 行: `/Report` 端点 - 接收更新状态上报
- 第 22 行: `/Verification` 端点 - 版本校验
- 第 24-38 行: 从本地 `wwwroot/packages/WinAppClient.zip` 构建响应

---

## 7. 示例项目

### 7.1 WinFormUpdate (.NET Framework 4.6.1)

**`WinFormUpdate/Program.cs:17-24`**: 启动 `FmUpdate2` 窗体

**`WinFormUpdate/FmUpdate.cs:9-206`** 和 **`FmUpdate2.cs:9-198`**:
- 更新 UI 窗体，包含:
  - `ShowUpdateInfo(next, context)` - 第 93 行: 显示版本信息和更新描述
  - `ShowDownloadInfo()` - 第 49 行: 显示下载进度条
  - `ChangProgress(value)` - 第 154 行: 更新进度（5% 阈值）
  - `btnUpdate_Click()` - 第 189 行: 触发后续中间件管道
  - `btnSkipVersion_Click()` - 第 200 行: 调用 `context.SkipVersion()`

### 7.2 ConsoleUpdate (.NET 10.0)

**`ConsoleUpdate/Program.cs:6-17`**:
- 第 14 行: 调用 `myUpdateApp.StartUpdate()`

**`ConsoleUpdate/myUpdateApp.cs:5-56`**:
- 第 23 行: 配置 `UpdateUrl`
- 第 29-46 行: 注册事件回调
- 第 48 行: 调用 `UpdateApp.CreateBuilder(context).StartUpdateAsync()`

### 7.3 Examples/WinAppClient

**`Examples/WinAppClient/Program.cs:8-48`**:
- 第 45 行: `Application.Run(new Form1())`
- 注释掉的自动更新代码展示了集成方式

---

## 8. 关键数据流

### 8.1 进程间通信

主程序 → 升级执行器的通信通过文件系统:

1. **`newVersionInfo.json`** - 主程序写入，Upgrade.exe 读取
   - 位置: `AppPath/newVersionInfo.json`
   - 内容: 序列化的 `VersionInfo` 对象

2. **`Version.json`** - 本地版本记录
   - 安装前: 存储当前版本和 SkipVersion
   - 安装后: 从 `newVersionInfo.json` 重命名而来

3. **命令行参数** - Upgrade.exe 接收:
   ```
   Upgrade.exe --appPath "C:\App" --backupPath "C:\App\app-1.0.0" --patchPath "C:\Temp\patchs"
   ```

4. **完成信号** - 主程序启动参数:
   ```
   MyApp.exe AttnSoft.AutoUpdate.Successful
   ```

### 8.2 目录结构（更新过程中）

```
AppDirectory/
├── MyApp.exe                    # 主程序
├── Upgrade.exe                  # 由 UpgradMiddleware 提取
├── Version.json                 # 当前版本信息
├── newVersionInfo.json          # 新版本信息（更新时写入）
├── app-1.0.0.0/                 # 备份目录
│   ├── MyApp.exe
│   └── ...
└── ...

%TEMP%/
└── generalupdate_2026-05-29_main_temp/   # 下载目录
    └── update.zip
└── generalupdate_2026-05-29_patchs/      # 解压目录
    ├── file1.dll
    ├── file2.dll.patch
    └── generalupdate_delete_files.json
```

---

## 9. 依赖关系

### 9.1 AttnSoft.AutoUpdate 核心库

| 依赖 | 条件 | 版本 |
|------|------|------|
| Microsoft.Extensions.DependencyInjection | !NETFRAMEWORK | 10.0.0 |
| System.Text.Json | !NETFRAMEWORK | 10.0.0 |
| Newtonsoft.Json | NETFRAMEWORK | 13.0.3 |
| System.Text.Encoding.CodePages | NETSTANDARD | 9.0.0 |
| System.IO.Compression | NETFRAMEWORK | 框架内置 |

### 9.2 AttnSoft.Upgrade

| 依赖 | 条件 | 版本 |
|------|------|------|
| Newtonsoft.Json | NETFRAMEWORK | 13.0.3 |
| System.Text.Json | NETSTANDARD | 9.0.0 |

### 9.3 项目间引用

```
WinFormUpdate  ──→  AttnSoft.AutoUpdate (项目引用)
ConsoleUpdate  ──→  AttnSoft.AutoUpdate (项目引用)
Examples/WinAppClient  ──→  AttnSoft.AutoUpdate (NuGet 引用)
AttnSoft.Upgrade  ──→  AttnSoft.AutoUpdate (文件链接，非项目引用)
```

> **注意**: AttnSoft.Upgrade 通过 `<Compile Include="..\AttnSoft.AutoUpdate\Common\...">` 文件链接方式共享代码（第 27-38 行），而非项目引用。
>
> **注意**: 解决方案已从 `netstandard2.0` 目标框架中移除，当前目标为 `net461; net6.0; net6.0-windows; net10.0`。依赖包版本已同步升级到 10.0.0。

---

## 10. 命名空间映射

| 命名空间 | 归属 | 说明 |
|----------|------|------|
| `AttnSoft.AutoUpdate` | 核心库 | 公开 API |
| `AttnSoft.AutoUpdate.Common` | 核心库 | 通用工具类 |
| `AttnSoft.AutoUpdate.Common.Compress` | 核心库 | 压缩服务 |
| `AttnSoft.AutoUpdate.Common.Download` | 核心库 | 下载服务 |
| `AttnSoft.AutoUpdate.Common.HashAlgorithms` | 核心库 | 哈希算法 |
| `AttnSoft.AutoUpdate.Common.JsonConvert` | 核心库 | JSON 转换 |
| `AttnSoft.AutoUpdate.JsonContext` | 核心库 | AOT JSON 上下文 |
| `AttnSoft.AutoUpdate.Middlewares` | 核心库 | 中间件实现 |
| `AttnSoft.Upgrad` | 升级执行器 | 升级主流程 |
| `Upgrad.Strategys` | 升级执行器 | 平台策略（当前未使用） |
| `GeneralUpdate.Common.FileBasic` | 共享代码 | 文件操作 |
| `GeneralUpdate.Common.Compress` | 共享代码 | 压缩接口 |
| `GeneralUpdate.Common.HashAlgorithms` | 共享代码 | 哈希基类 |
| `GeneralUpdate.Common.Shared.Object` | 共享代码 | 枚举常量 |
| `GeneralUpdate.Differential` | 共享代码 | 差分核心 |
| `GeneralUpdate.Differential.Binary` | 共享代码 | 二进制差分 |
| `System.Text.Json.Serialization` | 兼容垫片（仅 NETFRAMEWORK） | JsonPropertyNameAttribute |
| `Microsoft.Extensions.Logging` | 日志系统 | `LogLevel` / `ILogger`（net461 走 `Log/MelShim.cs` 兼容定义） |

---

## 11. 快速参考索引

### 11.1 按功能查找文件

| 功能 | 文件 | 关键行号 |
|------|------|----------|
| 创建更新构建器 | UpdateApp.cs | 28 |
| 开始更新 | UpdateApp.cs | 46 |
| 版本比较逻辑 | UpdateApp.cs | 64 |
| 配置更新上下文 | UpdateContext.cs | 17 |
| 跳过版本 | UpdateContext.cs | 130 |
| OSS 方式获取版本 | UpdateContextExtensions.cs | 18 |
| WebApi 方式获取版本 | UpdateContextExtensions.cs | 64 |
| 自定义获取版本 | UpdateContext.cs | 20 |
| 检查更新 | Middlewares/CheckUpdateMiddleware.cs | 15 |
| 备份 | Middlewares/BackupMiddleware.cs | 16 |
| 下载 | Middlewares/DownloadMiddleware.cs | 16 |
| Hash 校验 | Middlewares/HashCheckMiddleware.cs | 15 |
| 解压 | Middlewares/CompressMiddleware.cs | 17 |
| 提取 Upgrade.exe | Middlewares/UpgradMiddleware.cs | 13 |
| 杀残留 Upgrade 进程 | Middlewares/UpgradMiddleware.cs | 114 |
| 启动升级器 | Middlewares/StartUpgradMiddleware.cs | 24 |
| 路径遍历安全校验 | Middlewares/StartUpgradMiddleware.cs | 44 |
| JsonPropertyName 兼容垫片 | JsonPropertyNameAttribute.cs | 7 |
| 日志门面 `UpdateLog` | Log/UpdateLog.cs | 45 |
| Zip Slip 防护 | Common/Compress/ZipCompressionStrategy.cs | 170 |
| 升级器入口 | AttnSoft.Upgrade/Program.cs | 8 |
| 执行安装 | AttnSoft.Upgrade/UpgradApp.cs | 13 |
| 启动新主程序 | AttnSoft.Upgrade/UpgradApp.cs | 51 |
| 差分安装 | AttnSoft.Upgrade/Differential/DifferentialCore.cs | 82 |
| 制作补丁 | AttnSoft.Upgrade/Differential/DifferentialCore.cs | 39 |
| 二进制差分 | AttnSoft.Upgrade/Differential/Binary/BinaryHandler.cs | 30 |
| 应用补丁 | AttnSoft.Upgrade/Differential/Binary/BinaryHandler.cs | 231 |
| 文件比较 | Common/FileBasic/StorageManager.cs | 36 |
| 备份目录 | Common/FileBasic/StorageManager.cs | 150 |
| 解压 ZIP | Common/Compress/ZipCompressionStrategy.cs | 133 |
| SHA256 | Common/HashAlgorithms/Sha256HashAlgorithm.cs | 5 |
| JSON 序列化 | Common/JsonConvert/DefaultJsonConvert.cs | 56 |
| 本地版本 | Common/LocalVerManager.cs | 12 |

### 11.2 关键接口

| 接口 | 文件 | 用途 |
|------|------|------|
| `IApplicationMiddleware<T>` | Application/IApplicationMiddleware.cs | 中间件基接口 |
| `ICheckCompletion` | Middlewares/CheckCompletionMiddleware.cs | 检查完成 |
| `ICheckUpdate` | Middlewares/CheckUpdateMiddleware.cs | 检查更新 |
| `IBackup` | Middlewares/BackupMiddleware.cs | 备份 |
| `IDownload` | Middlewares/DownloadMiddleware.cs | 下载 |
| `IHashCheck` | Middlewares/HashCheckMiddleware.cs | Hash 校验 |
| `IDecompress` | Middlewares/CompressMiddleware.cs | 解压 |
| `IUpgrad` | Middlewares/UpgradMiddleware.cs | 升级器 |
| `IStartUpgrad` | Middlewares/StartUpgradMiddleware.cs | 启动升级 |
| `ICompressionStrategy` | Common/Compress/ICompressionStrategy.cs | 压缩策略 |
| `IJsonConvert` | Common/JsonConvert/IJsonConvert.cs | JSON 转换 |
| `IStrategy` | AttnSoft.Upgrade/Strategys/IStrategy.cs | 平台策略 |

---

## 12. 扩展点

### 12.1 自定义版本获取

```csharp
context.OnGetUpdateVersionInfo += async (ctx) =>
{
    // 自定义 HTTP 请求逻辑
    return await CustomFetchVersion(ctx);
};
```

### 12.2 自定义更新 UI

```csharp
context.OnFindNewVersion = async (next, ctx) =>
{
    // 显示自定义更新对话框
    var dialog = new UpdateDialog(ctx.UpdateVersion);
    if (dialog.ShowDialog() == DialogResult.OK)
    {
        await next(ctx);  // 继续管道
    }
};
```

### 12.3 自定义安装前行为

```csharp
context.OnBeforeInstall = (ctx) =>
{
    // 关闭数据库连接、保存状态等
    StartUpgradMiddleware.ExeUpdateAsync(ctx);
};
```

### 12.4 添加自定义中间件

```csharp
var app = new UpdateApp(context);
app.Use<ICheckUpdate>();
app.Use<MyCustomMiddleware>();  // 插入自定义中间件
app.Use<IDownload>();
// ... 继续注册
await app.Build().Invoke(context);
```

---

## 13. 版本历史（从 Git 提交记录）

| 提交 | 说明 |
|------|------|
| 9fa502b | 简单优化 |
| 8ff6eb2 | 简单优化 |
| a7002cb | DEBUG模式下将Console.WriteLine输出到日志文件 |
| 16d9148 | 更新Upgrade |
| f366a1d | 增加.net Framework下的json 兼容性属性 |
| 21e39d5 | 升级程序启动时增加5秒等待主程序退出.消除异常时,误入Console.ReadKey() |
| 80ccaf4 | 修复 StartUpgradMiddleware 跨平台兼容性和管理员权限提升 |
| 66cd872 | 修复 StartUpgradMiddleware 多个逻辑问题 |
| a567e53 | Upgrade.exe 使用 .NET 10 的 AOT 编译 |
| e21cf4b | 发布 3.3.4 版本，增加 net10 支持，演示程序版本信息增加启动程序命令 |
| 6332b4d | 更新 Readme |
| 7421e57 | WinForm 运行示例 |
| 79e8f14 | 解决 AOT 下 JSON 序列化问题 |

### 13.1 最新变更摘要（2026-05-29 以来）

**安全加固**:
- `StartUpgradMiddleware` 新增 `StartAppCmd` 路径遍历攻击防护（检测 `\`、`/`、`..`）
- ~~Windows 平台 Upgrade.exe 以管理员权限启动（`runas` verb）~~ — 该 `#if WINDOWS` 块**从未编译**（`WINDOWS` 在四个目标上都不定义），v4.0.0 已删除
- `Process.Start()` 返回 null 时抛出 `InvalidOperationException`

**稳健性提升**:
- `UpgradMiddleware` 改为临时文件写入（`Upgrade_{Guid}.tmp`），避免直接覆盖被占用的文件
- 删除旧文件前最多重试 5 次，每次间隔 500ms
- 新增 `KillProcess()` 方法清理残留的 Upgrade 进程
- `StartUpgradMiddleware` 的 `OnBeforeInstall` 回调增加 try-catch 异常处理

**跨平台兼容**:
- `UpgradMiddleware` 根据 `OperatingSystem.IsWindows()` 决定扩展名（非 Windows 无 `.exe`）
- ~~`StartUpgradMiddleware` 使用 `#if WINDOWS` 条件编译 Windows 特有逻辑~~ — `WINDOWS` 在本项目四个目标上都不定义，该块从未生效，v4.0.0 已删除

**代码简化**:
- `VersionInfo` 移除条件编译，统一为单个类（带 `[JsonPropertyName]`）
- 新增 `JsonPropertyNameAttribute.cs` 兼容垫片，.NET Framework 下提供空属性
- 依赖包版本从 9.0.0 升级到 10.0.0
- 目标框架移除 `netstandard2.0`

**调试支持**:
- 新增 `LoggerFactory` / `TimestampWriter`，DEBUG 模式下将 `Console.WriteLine` 重定向到日志文件
- 中间件方法内大量 `Console.WriteLine` 调试日志（`[StartUpgrad]`、`[Upgrad]` 前缀）

---

*文档生成日期: 2026-06-24*
*项目版本: 3.3.5*
*目标框架: net461; net6.0; net6.0-windows; net10.0*
*最后分析提交: 9fa502b*
