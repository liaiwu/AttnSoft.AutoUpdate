# 交接：MelShim 撞名（**已实施并实测**）

> 创建：2026-10-20。上一场见 [HANDOVER-download-stall-refactor.md](HANDOVER-download-stall-refactor.md)（B1 下载重构，已完成并验证）。
> 本场先做了 B1，然后按新加的 CLAUDE.md §5「先查现成答案」审计未提交改动，查出 MelShim 这个问题。
>
> **续场（同日第三场）已实施**：csproj 按 §0 原样改完，实测通过（`_probe_mel` 4 个 CS0433 → 编译通过并输出宿主 `ILogger` 那一行；四 TFM 0 错误；nuspec net461 组只多 `Abstractions 3.1.32`）。
> 查证过程与包事实已整理成跨项目参考文档 [docs/MEL_DEPENDENCY_STRATEGY.md](../MEL_DEPENDENCY_STRATEGY.md)。
> 续场还修了 §6 第 1 项（`ProcessHelper` 取进程路径），见 [HANDOVER-processhelper-path.md](HANDOVER-processhelper-path.md)。

---

## 0. 已实施：csproj（改动与下面完全一致，实测结果见 §4）

`AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj`，当前 `:78-88` 是：

```xml
<ItemGroup Condition="'$(TargetFrameworkIdentifier)' == '.NETFramework'">
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
    <Reference Include="System.IO.Compression" />
</ItemGroup>

<!-- 非 .NET Framework 目标引用了 Microsoft.Extensions.Logging，直接用真 MEL 类型；
     net461 与零依赖的 Upgrade.exe 走 Log\MelShim.cs 里的兼容定义。
     条件用 TargetFramework 而非 TargetFrameworkIdentifier：后者在 PropertyGroup 求值时还是空。 -->
<PropertyGroup Condition="'$(TargetFramework)' != 'net461'">
    <DefineConstants>$(DefineConstants);HAS_MEL</DefineConstants>
</PropertyGroup>
```

**改成**（用户已定，用 3.1.32）：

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

要点：`HAS_MEL` 的 `Condition` **整个去掉**（不是改成别的条件）。`AttnSoft.Upgrade.csproj` **不动**——它不定义 `HAS_MEL`，所以 `MelShim.cs` 只在 Upgrade.exe 里编译，而 Upgrade.exe 不发布，宿主看不到，不会撞名。

改完顺手更新 `AttnSoft.AutoUpdate/Log/MelShim.cs` 顶部注释：现在它只服务 Upgrade.exe，那句「若你的项目已引用 Abstractions 会撞名（CS0433）」的警告要改成说明「本 shim 只编进 Upgrade.exe，核心库各 TFM 都用真 MEL」。

## 1. 确诊证据（实测，不是推断）

新建探针 `_probe_mel/`（net461，`ProjectReference` 核心库 + `PackageReference Abstractions 3.1.32`，代码就是一个普通宿主会写的 `class HostLogger : ILogger` + `UpdateLog.Sink = new HostLogger()`）：

```
error CS0433: 类型"ILogger"同时存在于"AttnSoft.AutoUpdate"和"Microsoft.Extensions.Logging.Abstractions"
error CS0433: 类型"LogLevel"同时存在于…
error CS0433: 类型"EventId"同时存在于…
（4 个错误）
```

宿主连 `LogLevel.Information` 都写不出来。**根因不是「有 shim」，是 shim 被打进了发布的 NuGet 包**——`csproj:86` 按 `!= net461` 定义 `HAS_MEL`，net461 构建就把 `MelShim.cs` 编进去了。

## 2. 包事实（全部实测，别再重查）

| Abstractions 版本 | net461 | 依赖 |
|---|---|---|
| **3.1.32** | 走 `lib/netstandard2.0/`（net461 支持 netstandard2.0） | **零依赖** |
| 6.0.4 | 有 `lib/net461/` | System.Buffers + System.Memory |
| 8.0.2 | **已砍 net461**，最低 `lib/net462/` | DI.Abstractions + DiagnosticSource + Buffers + Memory |

**3.1.32 与 8.0.2 的 `ILogger` / `ILoggerFactory` / `EventId` / `LogLevel` 成员逐行完全相同**（用包内 `lib/*/…​.xml` 文档对比，119 vs 196 个公开成员）。8.0.2 多出来的全是本项目用不到的：`LoggerMessage`/`LoggerMessageAttribute`/`LogDefineOptions`（源生成器）、`LogEntry<T>`、`NullLogger` ctor、以及一堆 `CodeAnalysis.*`/`LibraryImport`/`ValueStringBuilder`/`ThrowHelper` 内部 polyfill。8.0.2 相对 3.1.32 **只删了一个内部 `Resource` 字符串**。

**参照**：`serilog/serilog-extensions-logging` 每个 TFM 都引 MEL 包，为此把 net461 从 `TargetFrameworks` 去掉（只留 `net462;netstandard2.0;…`），`#if` 只开 feature 开关，从不 shim 类型。官方 Abstractions 本身就是零依赖包——「想要 MEL 类型但不想拖实现」的标准答案就是只引它。
**没查到、不装懂**：有没有别家也在 `Microsoft.Extensions.Logging` 命名空间做同名 shim——`gh search code` 此环境返回空，grep.app 被 Vercel 验证页挡住。只证明了主流做法不是这样。

## 3. 本场已完成（都已验证）

**B1 下载重构（第 7 项）已实施**：`Common/Download/WebClientDownloader.cs` 的 `#if NETFRAMEWORK` 分支整段重写为 `HttpWebRequest` + 读流循环，响应头阶段与每次读各挂 `CancelAfter(stallMs)` + `Token.Register(() => request.Abort())`；`GetDataAsync`/`PostDataAsync` 合并成 `SendForDataAsync`（一次性总时限）；删 `WebClient`/`Timer` 看门狗/`UpgradeWebClient`/`RunWatchedAsync`/`ResetWatchdog`。细节与实测见 [RESEARCH-download-stall-timeout.md](RESEARCH-download-stall-timeout.md) 第 8、10 节。

**默认停滞超时 20000 → 30000**（用户要求）：`UpdateContext.cs:95`、`HttpClientDownloader.cs:31`、`WebClientDownloader.cs:29`、`docs/CHANGELOG.md`。

**文档**：RESEARCH 新增第 10 节（`_probe_ra` 十二场景实测）+ 7.2/7.4/8 改写；`HANDOVER-download-stall-refactor.md` 状态与基线更新；`HANDOVER-host-no-update-and-debts.md` 第 4 节第 7 项改写、第 5 节补 `_probe_wd`/`_probe_ra`、第 9 项登记 PROJECT_ANALYSIS 新过时点。

**探针文案清理**：`_probe461` 6 处（含硬编码默认期望 20s→30s）、`_probe_wd` 头部注释 + 输出标记改 `NO FALSE STALL`、`UpdateApp.cs:53` 注释里失效的 `WebClient/AsyncOperation` 说法。

**全局 `C:\Users\lawer\.claude\CLAUDE.md` 重构**：分四组（环境与事实 / 硬规则 / 工具与命令 / 行为准则 1–5 / 跨会话协作），新增 §5「先查现成答案」和交接文档规范，删掉「写入文件优先用 Bash」。备份：`CLAUDE.md.bak-20261020`、`CLAUDE.md.bak-20261020-before-restructure`。

## 4. 基线（改 csproj 后必须不回归）

- `_probe_mel`：**改前 4 个 CS0433 → 改后应编译通过并打印 `HOST Information 经由宿主 ILogger 的一行`**。这是本次的验收主指标。
- 核心库四 TFM（`net461;net6.0;net8.0;net10.0`）0 错误；`AttnSoft.Upgrade` net461 0 错误 + net10 AOT publish 成功（AOT 要 `export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/Installer"`，产物在 `bin/Release/net10.0/win-x64/publish/`）。
- `dotnet pack` 后看 nuspec：net461 依赖组应多出 `Microsoft.Extensions.Logging.Abstractions 3.1.32`，且**没有**其它新增传递依赖。
- B1 那批不变：`_probe_wd` 四组 0 误判、`_probe_http461` F5/F6/F7/F8/F10/F11 PASS（F9 是裸 `WebClient` 对照组，DEADLOCK 才对）、`_probe_cb` 全 PASS、`_probe_ct` 两框架 PASS、`_probe461` 全绿。

```bash
dotnet build _probe_mel/_probe_mel.csproj -c Debug
dotnet build AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj -c Debug
dotnet build AttnSoft.Upgrade/AttnSoft.Upgrade.csproj -c Debug -f net461
```

## 5. 坑（本场新增）

- **NuGet 全部被 302 到 `nuget.azure.cn` 镜像**；flatcontainer 的 `.nuspec` 路径返回 `BlobNotFound`。可用做法：下载 `.nupkg` 然后 `unzip -l` 看 `lib/` 有哪些 TFM、`unzip -p *.nupkg '*.nuspec'` 看依赖组、`unzip -p *.nupkg 'lib/*/​*.xml'` 对比公开成员。
- **python 在 Git Bash 里输出中文是乱码**，要 `PYTHONIOENCODING=utf-8`；net461 exe 输出则相反——`_probe461` 是 UTF-8（别 iconv），`_probe461`/`probewd` 部分文案是 GBK（要 `| iconv -f GBK -t UTF-8`）。分不清就先重定向到文件再看。
- `grep.app` 被 Vercel 安全页挡住，`gh search code` 基本返回空。
- 改 `AttnSoft.Upgrade` 链接的任何核心库文件都要注意它是**文件链接 + 无包依赖**（`AttnSoft.Upgrade.csproj:29-45`），给那些文件加新依赖会直接编译失败。

## 6. §5 审计剩下的未处理项

- ~~**`ProcessHelper` 用 `Process.MainModule` 取进程路径**：怀疑（未验证）32 位进程访问 64 位进程的 `MainModule` 抛 `Win32Exception`……~~
  **已在第三场确诊并修掉**（2026-10-20），见 [HANDOVER-processhelper-path.md](HANDOVER-processhelper-path.md) §1——
  探针 `_probe_pm/fix` 实测到改前现场 `Win32Exception native=299`，修后 A、B 两路均 PASS。这条已结，别再当未处理项。
- 升级进程交接（`StartUpgradMiddleware` 起 Upgrade.exe → `Environment.Exit(0)`；`UpgradApp` 装完 `Kill()` 自身）：没查过 Squirrel/velopack 的做法，属「换语言还在」的通用问题。
- 待修清单第 8 项（`Examples/WinAppClient/Form1.cs:14` 的 `+=` 被 `myUpdateApp.cs:34` 的 `=` 覆盖，要先定语义，文件是 GBK）、第 9 项（PROJECT_ANALYSIS 等 project-analyzer 增量）、第 10 项（服务端 JSON 版本/404/尾逗号）。
- 58 条改动全未提交；AOT 新产物没回填到嵌入资源 `AttnSoft.AutoUpdate/Upgrade/{AOT,Framework}/Upgrade.exe`。
