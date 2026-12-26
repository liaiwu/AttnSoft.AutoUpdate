# 日志

适用于 v4.0.0。组件只**产生**日志、不**决定**日志去向：默认写入 `System.Diagnostics.Trace`，
Release 构建同样可见，不重定向 `Console.Out`、不向安装目录写文件。

## 默认行为

| 项 | 默认值 |
|----|--------|
| 输出目标 | `TraceUpdateLogger`，写入 `System.Diagnostics.Trace` |
| 最低记录级别 | `LogLevel.Information` |
| 来源前缀 | 无 |

级别从低到高：

```csharp
UpdateLog.MinimumLevel = LogLevel.Information;   // 默认值
// Trace < Debug < Information < Warning < Error < Critical < None
```

设为 `LogLevel.None` 可完全静默。

核心库跑在你的进程内，除日志外不产生其他影响。唯一例外：当你使用**默认的 Trace sink** 时，
组件会把 `Trace.AutoFlush` 置为 `true`——否则进程退出时缓冲区里的日志会丢，而崩溃时刻正是最需要
日志的时刻。自带 Sink（下面任一方案）则完全不触碰宿主进程：默认 sink 是惰性创建的，
你赋值时它还没被构造。

## `LogLevel` 与 `ILogger` 从哪来

组件不自带日志抽象，用的就是 Microsoft.Extensions.Logging 的 `LogLevel` / `EventId` / `ILogger`，
所以同一份日志代码在所有目标框架上写法完全相同。类型来源分两种：

| 你的目标框架 | 类型来自 | 你要做什么 |
|---|---|---|
| .NET 6 及以上 | `Microsoft.Extensions.Logging.Abstractions`，组件已作为依赖带进你的项目 | 什么都不用装，`using Microsoft.Extensions.Logging;` 即可 |
| .NET Framework 4.6.1 | 组件 dll 内置的兼容定义，命名空间、成员、数值与 MEL 完全一致 | 同上，但**别**另外引 MEL 包 |

**net461 的唯一注意点**：如果你自己也引了 `Microsoft.Extensions.Logging.Abstractions`，
编译时会报 CS0433——`ILogger`（以及 `LogLevel`、`EventId`）同时存在于 `AttnSoft.AutoUpdate`
和 `Microsoft.Extensions.Logging.Abstractions` 两个程序集里。那份兼容定义已经编进组件的 dll，
没法排除。此时二选一：去掉 MEL 包（组件提供的那份已经够用），或者不用组件的日志功能。

## 拦截日志

"拦截"有两层，别混：**决定去向**（日志交给谁）和**过滤路由**（留哪些、往哪分流）。

### 先搞清楚：组件侧有一道前置闸

`UpdateLog.MinimumLevel` 在把记录交给任何 sink **之前**过滤。被它挡掉的记录不会进入 `Trace`，
外部 listener 再怎么配也收不到。所以想让宿主全权决定级别，必须先把这道闸放宽：

```csharp
UpdateLog.MinimumLevel = LogLevel.Trace;   // 交给宿主侧过滤
```

`UseMicrosoftLogging` 会自动做这件事，其余方案要自己设。

### 方案总览

| 方案 | 可用框架 | 侵入程度 | 过滤路由由谁决定 |
|------|---------|---------|----------------|
| [`UseMicrosoftLogging`](#方案一接入宿主的-microsoft-extensions-logging) | .NET 6+ | 一行 | 宿主 |
| [实现 `ILogger`](#方案二实现-ilogger) | 全部 | 一个类 | 自己 |
| [挂 Trace listener](#方案三只挂-trace-listener) | 全部 | 不碰组件 API | listener 自己 |
| [`app.config` 配置节](#方案四net-framework-用-appconfig) | 仅 .NET Framework | 零代码 | listener 自己 |
| [DebugView](#方案五现场排障不改代码) | 全部 | 零改动 | 只读，适合收用户回传 |

### 方案一：接入宿主的 Microsoft.Extensions.Logging

.NET 6 及以上最省事的一条，Serilog / NLog / Console 都能接：

```csharp
using Microsoft.Extensions.Logging;

UpdateLog.Category = "MyApp";                       // 可选，见下文「区分日志来源」
using var factory = LoggerFactory.Create(b => b.AddConsole());
context.UseMicrosoftLogging(factory);
```

它做三件事：把 `Sink` 设为 `factory` 造出的 logger、把 `MinimumLevel` 放宽到 `Trace`、
把 `Category`（非空时）作为 MEL 的 category 名。级别、格式、落盘策略全部交由宿主的日志配置决定：

```csharp
b.AddFilter("MyApp", LogLevel.Warning);             // 按来源拦
// 或 appsettings.json: "Logging:LogLevel:MyApp": "Warning"
```

注意 `Category` 必须在调用 `UseMicrosoftLogging` **之前**设置——MEL 的 category 在 `CreateLogger`
时就固定了。

因为 `Sink` 的类型本来就是 `ILogger`，不想用扩展方法的场合直接赋值也行：

```csharp
UpdateLog.Sink = myOwnLogger;                       // 任何 ILogger 实现
```

### 方案二：实现 `ILogger`

全部目标框架可用，含 .NET Framework 4.6.1。适合要落盘、要转发给自有日志系统的场景：

```csharp
using Microsoft.Extensions.Logging;

UpdateLog.MinimumLevel = LogLevel.Debug;
UpdateLog.Sink = new FileLogger(@"C:\Logs\update.log");

sealed class FileLogger : ILogger
{
    private readonly string _path;
    public FileLogger(string path) => _path = path;

    public void Log<TState>(LogLevel logLevel, EventId eventId, TState state,
        Exception? exception, Func<TState, Exception?, string> formatter)
    {
        try
        {
            // 日志失败绝不能反过来中断升级
            File.AppendAllText(_path,
                $"[{DateTime.Now:yyyy-MM-dd HH:mm:ss.fff}] [{logLevel}] {formatter(state, exception)}" +
                (exception is null ? "" : $" | {exception}") + Environment.NewLine);
        }
        catch { }
    }

    public bool IsEnabled(LogLevel logLevel) => logLevel != LogLevel.None;

    public IDisposable? BeginScope<TState>(TState state) where TState : notnull => null;
}
```

三个要点：`catch` 不能省（写日志失败不该中断升级）；异常要输出完整的 `{exception}` 而不是
`exception?.Message`，否则堆栈丢了，而升级失败九成要看堆栈；`BeginScope` 返回 `null` 就够了，
组件不使用 scope。

组件自带的 `FileUpdateLogger` 就是上面这个实现（含逐行落盘），可直接用：

```csharp
UpdateLog.Sink = new FileUpdateLogger(@"C:\Logs\update.log");
```

它的**构造函数**会在无法创建目录时抛出（安装目录只读、同名文件占用等），`Log` 方法则吞掉一切写入失败。
所以赋值那一步要自己包起来，别让日志问题中断升级：

```csharp
try { UpdateLog.Sink = new FileUpdateLogger(path); }
catch (Exception ex) { UpdateLog.Warning("无法启用文件日志", ex); }   // 保持默认 Trace sink
```

### 方案三：只挂 Trace listener

完全不碰组件 API，全部框架可用：

```csharp
Trace.Listeners.Add(new TextWriterTraceListener(File.AppendText(@"C:\Logs\update.log")));
Trace.AutoFlush = true;
```

注意这会收到宿主进程**自己**的 `Trace` 输出，不只是组件的。想只留组件的记录，
在 listener 里按前缀筛（见「区分日志来源」）。

### 方案四：.NET Framework 用 app.config

`<system.diagnostics>` 配置节**只有 .NET Framework 读取**，.NET 6 及以上与 NativeAOT 均不认。
net461 消费者可以零代码接走日志：

```xml
<system.diagnostics>
  <trace autoflush="true">
    <listeners>
      <add name="file" type="System.Diagnostics.TextWriterTraceListener"
           initializeData="C:\Logs\update.log" />
    </listeners>
  </trace>
</system.diagnostics>
```

### 方案五：现场排障、不改代码

用 [DebugView](https://learn.microsoft.com/sysinternals/debugview) 或附加调试器就能看到 `Trace` 输出，
适合让用户自行回传日志。代价是 DebugView 会把所有进程的 `OutputDebugString` 混在一起显示——
分不清哪行是谁写的，就设一下 `Category`。

## 区分日志来源

`UpdateLog.Category` 非空时标明日志来源。承载方式随 sink 不同：

- **默认 Trace sink 与 `FileUpdateLogger`**：每条记录以 `[Category]` 开头。
- **`UseMicrosoftLogging`**：作为 MEL 的 **category 名**，不是文本前缀。宿主可按它过滤与路由
  （`Logging:LogLevel:MyApp`、Serilog 的 SourceContext 过滤）。必须先设 `Category`
  再调 `UseMicrosoftLogging`。

```csharp
UpdateLog.Category = "MyApp";
```

```
[MyApp] [2026-10-17 15:59:53.166] [Information] No update required!
```

走 MEL 时同一条日志的来源表达：

```
warn: MyApp[0] Download retry 1/3
```

核心库默认不带前缀。`Upgrade.exe` 已自带 `[Upgrade]`。

## 传输安全警告

本组件**不校验服务器证书**（既有默认，不是疏漏），因此必须让使用者知情。共三条 `Warning`：

| 触发时机 | 条件 | 措辞 |
|---|---|---|
| 取版本信息 | `http://` | `更新地址未使用 HTTPS（{url}），版本信息与升级包在传输中可被篡改；组件也已禁用证书校验。` |
| 取版本信息 | `https://` | `组件已禁用服务器证书校验，HTTPS 下仍可被中间人伪造证书。` |
| 下载升级包 | `https://` | `下载升级包已禁用服务器证书校验（与取版本信息通道口径一致），HTTPS 下升级包可被中间人替换。` |

两条设计要点，改之前先看：

- **警告挂在 URL scheme 上，不挂在证书回调里。** 回调只在 TLS 握手时执行，`http://` 下永不触发，
  挂在那里等于永远不响。
- **一次 https 升级会打两条**（取版本信息一条、下载一条），这是有意的：两条讲的不是同一件事
  （证书可伪造 vs 升级包可替换），且分属两个步骤，日志里能各自定位。
  下载侧只在 `https` 时打，`http` 不重复——`http` 那条在取版本信息时已经说全了。
- **不打印下载 URL。** 签名链接（OSS / S3 / CDN 鉴权）的 query 里带 token，落日志等于泄露凭据。

## `Upgrade.exe` 的日志

升级执行器是被主程序 `Process.Start` 起来的**独立进程**，`CreateNoWindow = true` 且可能提权，
调试器和 DebugView 都 attach 不上——只写 `Trace` 等于没有日志。所以它自己写文件，
Debug 与 Release 都写：

```
{安装目录}\upgrade_logs\upgrade.log
```

所有升级记录追加到同一个文件，不按日期切分：升级器日志量很小（成功约 3 行，失败带堆栈约 20 行），
按天分文件只会攒一堆碎片，排障时还得猜是哪一天。每次升级以
`The AttnSoft.Upgrade is starting to install...` 为分界，靠每行时间戳区分。

安装目录不可写时（只读目录、`upgrade_logs` 被同名文件占用等）退到临时目录
`{TEMP}\upgrade_logs\upgrade.log`，并在日志里记下原因——日志写不出不能反过来中断安装，
而写不出恰是最需要留痕的时刻。

每条记录立即落盘。安装完成时进程以 `Kill()` 结束自身，缓冲的日志会跟着丢。真实日志长这样：

```
[Upgrade] [2026-10-17 16:40:34.229] [Warning] 无法在安装目录创建升级日志，已改写到临时目录 | System.IO.IOException: Cannot create '...\upgrade_logs' because a file or directory with the same name already exists.
[Upgrade] [2026-10-17 16:40:34.231] [Information] The AttnSoft.Upgrade is starting to install...
[Upgrade] [2026-10-17 16:40:34.234] [Critical] Install Error | System.ArgumentNullException: Value cannot be null. (Parameter 'AppPath is null or empty!')
   at AttnSoft.Upgrad.UpgradContext..ctor()
```

`Upgrade.exe` 是零依赖的独立可执行文件，它用的 `LogLevel` / `ILogger` 是内置的兼容定义，
与你的项目无关，不会造成撞名。

### .NET Framework 版升级器缺 Newtonsoft.Json

Framework 版升级器以单个 exe 释放到安装目录、不带依赖，而它解析 `newVersionInfo.json` 要用
Newtonsoft.Json。安装目录没有该 dll 时，日志里会是这样：

```
[Upgrade] [2026-10-17 20:32:18.194] [Critical] Install Error | System.TypeInitializationException:
    “AttnSoft.AutoUpdate.Common.DefaultJsonConvert”的类型初始值设定项引发异常。
 ---> System.IO.FileNotFoundException: 未能加载文件或程序集“Newtonsoft.Json, Version=13.0.0.0”
   在 AttnSoft.Upgrad.UpgradContext..ctor()
```

把 `Newtonsoft.Json.dll` 放进安装目录即可，详见 README「支持框架」。

`upgrade_logs` 已在 `BlackListManager` 默认 `_skipDirectorys` 里，不会被差分比较当成应用文件。
`upgrade.log` 不自动清理也不轮转，需要保留策略的话自行处理。

核心库（跑在你的进程内）仍然只写 `Trace`、不落盘。

## 从 3.x 迁移

`LoggerFactory`（含 `Initialize` / `Restore` / `LogPath`）与 `TimestampWriter` 已移除——
**破坏性变更**。组件不再重定向 `Console.Out`，也不再在安装目录创建 `upgrade_logs\`。

| 3.x 的用法 | 4.0 对应 |
|-----------|---------|
| `LoggerFactory.Initialize()` | 上面任一方案 |
| `LoggerFactory.LogPath` | 自己记住你设的路径 |
| `LoggerFactory.Restore()` | 不再需要（本就不动 `Console.Out`） |
| 依赖 `Console.WriteLine` 捕获组件输出 | 改为 `UpdateLog.Sink`，组件不再写 `Console` |

原先靠 `Console.SetOut` 劫持拿到组件日志的代码，现在必须显式接一个 sink——这是本次重构的目的：
旧实现因为侵略性太强被 `#if DEBUG` 锁住，导致 Release 一行日志都没有。
