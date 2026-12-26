# .NET 库如何引用 `Microsoft.Extensions.Logging` 的类型

> 写给**其它项目**的参考文档。记录 AttnSoft.AutoUpdate 在 v4.0.0 处理「库想用 MEL 的 `ILogger`/`LogLevel`/`EventId` 当公开契约，但部分目标框架没有这个包」时的完整查证过程、包事实、方案取舍与验收方法。
> 本组件内部的日志用法（六种拦截方式、三个 sink 的差异）在 [LOGGING.md](LOGGING.md)，本文不讲那个。
> 创建：2026-10-20。文中所有数字均为实测，标注了复跑命令。

---

## 1. 问题形状

一个多目标框架的库（本项目是 `net461;net6.0;net8.0;net10.0`）想把日志契约开放给宿主：

```csharp
UpdateLog.Sink = myLogger;          // myLogger 是宿主写的 Microsoft.Extensions.Logging.ILogger
UpdateLog.MinimumLevel = LogLevel.Information;
```

好处是宿主不用学新接口——它已经有 `ILogger` 实现，Serilog/NLog/`Microsoft.Extensions.Logging` 生态直接对接。

麻烦在两处：

1. **`net461` 没有这个包**，不引用就编译不过。
2. 库里可能还带一个**刻意零依赖的可执行文件**（本项目是 `Upgrade.exe`，NativeAOT 发布，不发布为 NuGet 包）。给它引包是负担。

## 2. 三条路，和各自的代价

| 方案 | 做法 | 代价 |
|---|---|---|
| **A. 同名 shim** | 自己在 `Microsoft.Extensions.Logging` 命名空间下定义 `LogLevel`/`EventId`/`ILogger`，用 `#if` 控制编译 | **会污染下游**。shim 一旦进了发布的包，宿主引用 `Abstractions` 就撞名 |
| **B. 每个 TFM 都引真包** | 库的所有目标框架都 `PackageReference` `Microsoft.Extensions.Logging.Abstractions`；shim 只留给不发布的那个 exe | 多一条包依赖（但 Abstractions 本身可以零依赖，见 §3） |
| **C. 砍掉旧 TFM** | 从 `TargetFrameworks` 去掉 `net461`，只保留有原生资产的框架 | 丢用户。`serilog-extensions-logging` 就是这么做的 |

**本项目原先是 A，且是最坏的一种 A**：`#if` 条件写成「非 net461 才用真 MEL」，于是 net461 构建把 shim **编进了发布的 NuGet 包**。

撞名是编译期硬失败，实测（`_probe_mel/`，net461，`ProjectReference` 核心库 + `PackageReference Abstractions 3.1.32`，代码就是一个普通宿主会写的 `class HostLogger : ILogger`）：

```
error CS0433: 类型"ILogger"同时存在于"AttnSoft.AutoUpdate"和"Microsoft.Extensions.Logging.Abstractions"
error CS0433: 类型"LogLevel"同时存在于…
error CS0433: 类型"EventId"同时存在于…
（4 个错误）
```

宿主连 `LogLevel.Information` 都写不出来。**这一点很重要**：A 方案的风险不是「类型对不上」这种软问题，而是宿主根本编译不过。

## 3. 包事实（实测，别再重查）

`Microsoft.Extensions.Logging.Abstractions` 各版本对 `net461` 的支持：

| 版本 | net461 资产 | 依赖 |
|---|---|---|
| **3.1.32** | 走 `lib/netstandard2.0/`（net461 支持 netstandard2.0） | **零依赖** |
| 6.0.4 | 有 `lib/net461/` | `System.Buffers` + `System.Memory` |
| 8.0.2 | **已砍 net461**，最低 `lib/net462/` | `DI.Abstractions` + `DiagnosticSource` + `Buffers` + `Memory` |

**3.1.32 与 8.0.2 的 `ILogger` / `ILoggerFactory` / `EventId` / `LogLevel` 成员逐行完全相同**（对比包内 `lib/*/*.xml` 文档，119 vs 196 个公开成员）。8.0.2 多出来的全是用不到的：`LoggerMessage`/`LoggerMessageAttribute`（源生成器）、`LogEntry<T>`、`NullLogger` ctor，以及一堆 `CodeAnalysis.*`/`LibraryImport`/`ValueStringBuilder`/`ThrowHelper` 内部 polyfill。8.0.2 相对 3.1.32 **只删了一个内部 `Resource` 字符串**。

结论：**只要用到的是 `ILogger`/`LogLevel`/`EventId` 这几个基础类型，3.1.32 就够，而且它是唯一零依赖还能覆盖 net461 的版本。** 若代码用到 `LoggerMessage.Define` 一类新 API，这条结论不成立。

顺带：`net6.0` 目标要用 **8.0.x**，不能用 10.x——10.x 包族不带 `net6.0` 原生资产，会退化到 netstandard2.0 并报 "doesn't support net6.0"。8.0.x 是仍带 net6.0 原生资产的最高版本。

## 4. 最终方案

```xml
<ItemGroup Condition="'$(TargetFrameworkIdentifier)' == '.NETFramework'">
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
    <!-- Abstractions 8.x 起最低只到 net462，6.0.x 要带 System.Buffers/System.Memory；
         3.1.32 走 netstandard2.0 资产且零依赖，而 ILogger / ILoggerFactory / LogLevel / EventId
         的成员与 8.0.2 逐行相同（本项目只用这几个）。 -->
    <PackageReference Include="Microsoft.Extensions.Logging.Abstractions" Version="3.1.32" />
    <Reference Include="System.IO.Compression" />
</ItemGroup>

<!-- 所有目标框架都用真 MEL 类型。Log\MelShim.cs 的兼容定义只留给零依赖的 Upgrade.exe
     （它不发布为包，宿主看不到那些类型，不会撞名 CS0433）。 -->
<PropertyGroup>
    <DefineConstants>$(DefineConstants);HAS_MEL</DefineConstants>
</PropertyGroup>
```

要点：

- **`HAS_MEL` 的条件整个去掉**，不是换成别的条件。库的所有 TFM 都用真类型。
- **那个零依赖的 exe 工程不动**：它不定义 `HAS_MEL`，所以 shim 只在它内部编译。它不发布为包 → 下游看不到那些类型 → 不会撞名。**这是 A 方案唯一安全的用法：shim 只存在于不发布的产物里。**
- shim 文件顶部用 `#if !HAS_MEL` 包住整个命名空间。

⚠️ MSBuild 细节：条件要用 `'$(TargetFramework)' != 'net461'` 这种形式，**不要用 `$(TargetFrameworkIdentifier)`**——后者在 `PropertyGroup` 求值时还是空，条件恒假。（本项目原先就栽在这上面。）

## 5. 验收怎么做

```bash
# 撞名探针：改前 4 个 CS0433，改后应编译通过并打印宿主 ILogger 那一行
dotnet build _probe_mel/_probe_mel.csproj -c Debug
./_probe_mel/bin/Debug/net461/probemel.exe | iconv -f GBK -t UTF-8
#   HOST Information 经由宿主 ILogger 的一行

dotnet build <lib>.csproj -c Debug --no-incremental     # 四个 TFM 都要产出，0 错误
dotnet pack <lib>.csproj -c Debug -o /tmp/nupkg_check
cd /tmp/nupkg_check && unzip -p *.nupkg '*.nuspec' | tr -d '\r' | sed -n '/dependencies>/,$p'
```

nuspec 要确认两件事：net461 依赖组**只**多出 `Abstractions 3.1.32`；没有其它新增传递依赖。实测结果：

```xml
<group targetFramework=".NETFramework4.6.1">
  <dependency id="Microsoft.Extensions.Logging.Abstractions" version="3.1.32" exclude="Build,Analyzers" />
  <dependency id="Newtonsoft.Json" version="13.0.3" exclude="Build,Analyzers" />
</group>
```

`--no-incremental` 不是可选项：不加时多目标构建常常命中增量缓存只出一两个 TFM，看着像通过其实没编。

## 6. 参照

- **`serilog/serilog-extensions-logging`**：每个 TFM 都引 MEL 包，为此把 net461 从 `TargetFrameworks` 去掉（只留 `net462;netstandard2.0;…`），`#if` 只开 feature 开关，**从不 shim 类型**。
- 官方 `Abstractions` 本身就是零依赖包——「想要 MEL 类型但不想拖进实现」的标准答案就是只引它，不需要自己造。

**没查到、不装懂**：有没有别家也在 `Microsoft.Extensions.Logging` 命名空间下做同名 shim。`gh search code` 在此环境返回空，grep.app 被 Vercel 验证页挡住。只证明了主流做法不是这样。

## 7. 踩过的坑

- **NuGet 全部被 302 到 `nuget.azure.cn` 镜像**；flatcontainer 的 `.nuspec` 路径返回 `BlobNotFound`。可用做法：下载 `.nupkg` 后
  `unzip -l` 看 `lib/` 有哪些 TFM、
  `unzip -p *.nupkg '*.nuspec'` 看依赖组、
  `unzip -p *.nupkg 'lib/*/*.xml'` 对比公开成员。
- **net461 exe 的中文输出在 Git Bash 里是乱码**，要 `| iconv -f GBK -t UTF-8`；python 输出中文则要 `PYTHONIOENCODING=utf-8`。分不清就重定向到文件再看。探针的关键标记建议直接用 ASCII。
- `grep.app` 被 Vercel 安全页挡住，`gh search code` 基本返回空。

## 8. 一句话结论

**别在 `Microsoft.Extensions.Logging` 命名空间下自己定义同名类型。** 如果一定要留 shim（为了一个零依赖的、不发布的可执行文件），就把 `HAS_MEL` 无条件打开，让 shim 只存在于那个不发布的产物里。`Abstractions 3.1.32` 是覆盖 net461 且零依赖的那个版本。
