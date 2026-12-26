# 本场交接（2026-10-20 第三场）：MelShim 实施 + `ProcessHelper` 取进程路径

> 上一场见 [HANDOVER-melshim-conflict.md](HANDOVER-melshim-conflict.md)——那场把 MelShim 撞名确诊并定死方案，本场开头把它实施完了。
>
> **下一场见 [HANDOVER-upgrad-robustness.md](HANDOVER-upgrad-robustness.md)**——本场的待办「问题 3 升级进程交接」在那场拆成 A/B/C/D/E 逐条过，A 和 C 已改并实测；本文 §6 里的 B、D+E 两条分析就是那场写进来的。
>
> **本场做了三件事，全部已实测**：
> 1. **MelShim 撞名实施**：csproj 按上一场定死的方案改完（net461 引 `Abstractions 3.1.32`、`HAS_MEL` 条件整个去掉、shim 只留给 Upgrade.exe）。`_probe_mel` 4 个 CS0433 → 编译通过并输出宿主 `ILogger` 那一行；四 TFM 0 错误；nuspec net461 组只多这一条依赖。
> 2. **`ProcessHelper` 取进程路径修复**：`MainModule` 换成 `QueryFullProcessImageNameW`。缺陷、方案、验收见 §1–§2；完整测试过程（含量具翻车的四次）在 [docs/PROCESS_PATH_CROSS_BITNESS.md](../PROCESS_PATH_CROSS_BITNESS.md)。
> 3. **两份跨项目参考文档**：[docs/MEL_DEPENDENCY_STRATEGY.md](../MEL_DEPENDENCY_STRATEGY.md)、[docs/PROCESS_PATH_CROSS_BITNESS.md](../PROCESS_PATH_CROSS_BITNESS.md)。
>
> 本文只留结论与待办。

---

## 0. 下一步第一件事

**本场改动全部未提交，且 AOT 新产物没回填。** 要收尾就先做这两件：

```bash
git status                    # 本场新增改动见 §3
ls -la AttnSoft.Upgrade/bin/Release/net10.0/win-x64/publish/Upgrade.exe
#   ↑ 回填到 AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe（嵌入资源）
```

另外 **B1 那批探针本场没跑**（用户中途打断，之后没回头）：`_probe_wd` 四组、`_probe_http461`、`_probe_cb`、`_probe_ct`、`_probe461`。跑法见 [HANDOVER-melshim-conflict.md §4](HANDOVER-melshim-conflict.md)。本场改了 `ProcessHelper` 与 csproj，这批没理由回归，但基线没跑就是没跑。

再往下的待查项是**问题 3「升级进程交接」**（见 §6 末条，本场只查清了它和问题 2 的边界，本体一行没查）。

## 1. 缺陷与证据（实测 + 源码双向对齐）

`ProcessHelper` 用 `p.MainModule?.FileName` 取别的进程路径。**32 位进程读 64 位进程必抛 `Win32Exception native=299`（`ERROR_PARTIAL_COPY`）**，被 `catch(Exception)` 吞掉 → 该杀的占用进程没杀掉，且无人知晓。

实测（`_probe_pm/`，x86 与 x64 两个探针，见 §4）：

| 通道 | 32→64 | 64→32 |
|---|---|---|
| `ProcessName`（来自 `GetProcesses()`） | **187/187 OK** | OK |
| `MainModule` / `Modules` | **0/187，必抛 299** | OK |
| `QueryFullProcessImageNameW` | **OK** | OK |
| `Kill()` | **OK**（`WaitForExit=True`） | OK |

源码侧对齐：dotnet/runtime `ProcessManager.Windows.cs:811-819` 注释原文「If we are running in WOW64 and we want to inspect the modules of a 64 bit process then psapi!EnumProcessModules will return false with **ERROR_PARTIAL_COPY (299)**」，`:834` 就是那句 `throw`；net461 referencesource `ProcessManager.cs:590-629` 逐字相同。**方向是单向的**（64 位读 32 位不抛，现代 runtime 用 `LIST_MODULES_ALL`）。

三条附带结论：

- `Modules` 走同一条 `GetModules`，一起废 → 「改用 `Modules`」救不了。
- `ProcessName` 从 `GetProcesses()` 拿的对象**从不抛**（370/370）→ `ProcessHelper.cs:24` 的过滤是安全的。（我一度推断它会抛、整个方法中断，**实测否掉了**：定向场景里 `ProcessName THROW 299` 是 `Process.Start` 起的对象走另一条路径，不适用。）
- 权限是另一条独立失败面：非管理员下全表 174 个进程 `native=5`（`ACCESS_DENIED`）。**这条修不了**——`QueryFullProcessImageName` 一样 `ERROR_ACCESS_DENIED`，没有 API 能绕过。

## 2. 改了什么

`AttnSoft.AutoUpdate/Common/ProcessHelper.cs`：

- 新增 `TryGetProcessPath(Process)`：Windows 走 `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` + `QueryFullProcessImageNameW`（`flags=0` 即 `PROCESS_NAME_WIN32`，传 1 会返回 `\Device\HarddiskVolumeN\` 形态，不能用于路径比较）；非 Windows 保持 `MainModule`。取不到返回 null，不抛。
- 两个调用点（`KillByNameInDir` / `KillAllInDir`）换成它。外层 `try/catch` 保留——`Kill()` 本身仍会因权限抛。
- 三个 P/Invoke 是最小闭环，砍不掉任何一个：不还句柄的话，`KillAllInDir` 遍历全表（实测 330+ 进程）每次调用泄漏 300+ 句柄。

**不做位数判断**——无条件用 `QueryFullProcessImageNameW`。参照全部零位数分支：`Squirrel/Squirrel.Windows` `src/Squirrel/Utility.cs`（只有 `:798` 一处，全文件 0 处位数判断）+ `NativeMethods.cs:60-68,:115`；`PSAppDeployToolkit` `ProcessUtilities.cs:429` 注释原文「**QueryFullProcessImageName is the standard API for this purpose**」，0 处位数分支；`dotnet/runtime` `Process.Windows.cs` grep `Is64Bit|Wow64|bitness` 零命中。**没找到反例。**

避开 P/Invoke 的两条路都被前提挡死：WMI 要 `System.Management` 包、`Vanara` 是运行时包——`ProcessHelper.cs` 被 `AttnSoft.Upgrade.csproj` 文件链接编进零依赖 + NativeAOT 的 `Upgrade.exe`。

**Unix 侧**（dotnet/runtime 源码，未实测）：`MainModule` 在 Unix 上**不抛异常而是返回 null**——`ProcessManager.Linux.cs:76` / `ProcessManager.BSD.cs:53` 把错误全吞掉。所以 `TryGetProcessPath` 里 Unix 分支必须对 null 记日志，只挂 `catch` 会完全静默。Unix 整条路径无 bitness 分支，不需要等价修复。

## 3. 磁盘状态

| 文件 | 状态 |
|---|---|
| `AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj` | net461 加 `Abstractions 3.1.32`；`HAS_MEL` 条件整个去掉 |
| `AttnSoft.AutoUpdate/Log/MelShim.cs` | 顶部注释改为「只编进 Upgrade.exe」 |
| `AttnSoft.AutoUpdate/Common/ProcessHelper.cs` | §2 的改动 |
| `docs/MEL_DEPENDENCY_STRATEGY.md` | 新建，跨项目参考（MEL 类型依赖策略） |
| `docs/PROCESS_PATH_CROSS_BITNESS.md` | 新建，跨项目参考（跨位数取进程路径的完整测试过程） |
| `docs/active/HANDOVER-melshim-conflict.md` | 状态改为已实施 |
| `docs/active/HANDOVER-processhelper-path.md` | 本文件，新建 |
| `AttnSoft.Upgrade/bin/Release/net10.0/win-x64/publish/Upgrade.exe` | AOT 重新 publish 过（含 P/Invoke），**未回填**到 `Upgrade/AOT/` |
| `_probe_pm/` | 新建，不进版本库 |

## 4. 探针跑法与基线

```bash
# 验收 ProcessHelper 修复：32 位调用方杀 64 位进程
dotnet build _probe_pm/fix/_probe_fix.csproj -c Debug && ./_probe_pm/fix/bin/Debug/net461/probefix.exe
#   基线（2026-10-20 实测）：
#   OLD CHANNEL  THROW Win32Exception native=299   <-- 改前的缺陷现场
#   A KillByNameInDir  exited=True  => PASS
#   B KillAllInDir     exited=True  => PASS
#   exit=0

# 位数事实（x86 / x64 两个探针，含 scan-all 分组表）
dotnet build _probe_pm/x86/_probe_pm32.csproj -c Debug && ./_probe_pm/x86/bin/Debug/net461/probepm32.exe 15000
dotnet build _probe_pm/x64/_probe_pm64.csproj -c Debug && ./_probe_pm/x64/bin/Debug/net461/probepm64.exe 15000

# AnyCPU 实际位数（SDK-style + net461 → 64 位）
dotnet build _probe_pm/anycpu/_probe_anycpu.csproj -c Debug && ./_probe_pm/anycpu/bin/Debug/net461/probeanycpu.exe
```

构建基线（本场全绿）：核心库四 TFM `--no-incremental` 0 错误；`AttnSoft.Upgrade` net461 0 错误；AOT publish exit 0（要 `export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/Installer"`）。

## 5. 坑（本场新增，都很实在）

- **`timeout /t` 不能用来挂住探针目标进程**：它要读控制台输入，`CreateNoWindow` 下立刻退出。之后测的是**已退出进程**，读 `MainModule` 同样报 299——**假信号，会把位数问题完全掩盖**。用 `ping -n N 127.0.0.1`。探针里加了 `alive=yes` 自证行。
- **Win11 的 `System32\notepad.exe` 是转发到 Store 版的 stub**，复制到别处运行会一起来就退出。用 `cmd.exe` 副本。
- **32 位进程里的 `System32` 被 WOW64 重定向到 `SysWOW64`**，要拿 64 位真身必须走 `sysnative`。
- **PE 头读 CorFlags 的位号**：权威定义在 dotnet/runtime `System/Reflection/PortableExecutable/CorFlags.cs`——`Prefers32Bit = 0x20000`（**bit 17**）。我写的 `(flags >> 3) & 1` 读到的是 `StrongNameSigned`，结论会完全反。`_probe_pm/pehead.py` 至今没修好（RVA→文件偏移那段也有 bug），**别用它下结论**；判断位数用运行时自报（`Environment.Is64BitProcess` / `IntPtr.Size`）。
- **`RuntimeInformation.OSArchitecture` 有权威记录在案的坑**：dotnet/runtime issue **#26612**（closed, won't fix）。ARM64 Windows 上跑 x86 代码时它报 `X86`、`Is64BitOperatingSystem` 报 `False`；而从 Win10 ARM64 **build 21277** 起同一场景改报 `X64`/`true`——**同一 API 在不同 Windows 版本给相反答案**。`jkotas`：「`OSArchitecture` is a questionable API… basically in arms race with how good the OS architecture emulation is」。macOS Rosetta 2 同样。
- **`Environment.Is64BitProcess` 的实现就是 `IntPtr.Size == 8`**（dotnet/runtime `Environment.cs:209-211`），所以判断当前进程位数不需要 `RuntimeInformation`。
- 增量构建会骗人：多目标不加 `--no-incremental` 常常只出一两个 TFM，看着像通过其实没编。

## 6. 仍未定 / 未处理

- **宿主进程位数没确认**。它只决定「这条缺陷现在踩没踩到」，不影响要不要修。本项目两个 `Upgrade.exe` 都是 64 位（AOT 是 win-x64；net461 那份 SDK-style + AnyCPU 实测 64 位）。核心库跑在宿主进程内，宿主若是 x86 就必踩。
- **`Prefer32Bit` 在 SDK-style 与非 SDK-style 里的默认值，两轮 GitHub 都没查到**（`dotnet/sdk` 的 props 路径全 404，`MicrosoftDocs/visualstudio-docs` 里没有那页）。所以「传统 csproj 的 AnyCPU 默认跑 32 位」**至今无依据，别说**。能证实的只有 MSBuild 与 Roslyn 都把它当真实开关处理（`Microsoft.Common.CurrentVersion.targets:868-873`、`CSharpCommandLineParser.cs:1843-1850`）。
- **Linux 升级链路是断的**（本场发现，未修）：`UpgradMiddleware.cs:26` 在非 Framework 目标上无条件取 `Upgrade.AOT.Upgrade.exe`（win-x64 Windows PE），`:27` 又把扩展名置空 → Linux 下写出一个名为 `Upgrade` 的 Windows PE，执行不了。要支持 Linux 缺的是原生升级器二进制。
- **Linux 侧两个未修的取路径问题**（dotnet/runtime 源码，未实测）：`/proc/<pid>/exe` 是解析过符号链接的真实路径 → `AppPath` 是符号链接时 `IsUnderDir` 前缀比较必然不匹配；`ParseMapModules.cs:127` 不剥 ` (deleted)` 尾缀 → 升级器换掉正在运行的 exe 后 `FileName` 带这个尾缀，前缀比较和存在性判断都会错。后者比前者更贴升级场景。
- **问题 3「升级进程交接」一行没查**（`StartUpgradMiddleware` 起 `Upgrade.exe` → `Environment.Exit(0)`；
  `UpgradApp` 装完 `Kill()` 自身）。本场查清了它和问题 2 的**边界**，别混淆：
  - 唯一交叠是 `StartUpgradMiddleware.cs:30` 那句「清掉滞留升级器」——它调的正是刚修的 `KillByNameInDir`，
    所以这一环现在真能杀 64 位进程了。那是**修好了问题 3 依赖的一个工具**，不是回答了问题 3。
  - 问题 3 真正要查的是 velopack / Squirrel 的**前提**：靠不靠「重启参数 + 待替换清单」、Windows 上运行中 exe
    怎么绕文件锁（rename-then-restore 还是 move-file-on-reboot）、装到一半失败怎么回滚。
  - 两个已确认存在的风险点（本场没动）：`Upgrade.exe` 写进 `AppPath` 且**全流程不删除**
    （`UpgradMiddleware.cs:48-52`），其输入（命令行 + `newVersionInfo.json`）完全无认证；
    `Environment.Exit(0)` 写在库代码里终止宿主，若 `Upgrade.exe` 启动失败或延迟则不可恢复
    （`POST_DOWNLOAD_FLOW_ANALYSIS.md:87` 早记过）。
- 待修清单第 8/9/10 项见 [HANDOVER-melshim-conflict.md §6](HANDOVER-melshim-conflict.md)。

### 问题 3 的 D + E（回滚）——2026-10-20 第四场看过，明确不修

> **开工第一件事：先读本地克隆的 `E:\本地克隆\AutoUpdate\FSLib.App.SimpleUpdater\FSLib.App.SimpleUpdater\SimpleUpdater\FSLib.App.SimpleUpdater\FileInstaller.cs`**（免联网，只读，别改）。要读四处：`:47-48`（两趟回滚的调用顺序）、`:509-520`（`DeleteInstalledFiles`）、`:525-545`（`RollbackFiles`，遍历 `_bakList`）、`:352-386`（删除动作自己登记进回滚清单）。下面「定下的修法」就是从这里推出来的，先核对再动手。

位置都在 `AttnSoft.Upgrade/Differential/DifferentialCore.cs`。

| | 缺陷 | 位置 |
|---|---|---|
| D1 | `Rollback` 的 `try` 包在 `foreach` **外面** ⇒ 第一个文件失败就放弃全部剩余回滚 | `:209` 对 `:211` |
| D2 | 它遍历**已安装清单**再反推备份路径；本次新增的文件备份里根本没有 ⇒ `File.Copy` 必抛 ⇒ 触发 D1。备份是宿主在安装**前**做的（`BackupMiddleware.cs:25`），新增文件必然不在备份里 | `:211`、`:220-221` |
| D3 | 空 `catch { }` ⇒ D1/D2 完全无痕，日志看不出目录现在是「回滚过了」还是「半回滚」 | `:224-226` |
| D4 | 差异线的 `installfiles` 存的是 `.patch` 路径，反推出的 `backupFile` 指向一个不存在的 `.patch` 备份 ⇒ 差异线回滚基本是空操作（**读代码推出，未实测**） | `:104` → `:213`、`:220` |
| D5 | 回滚只把旧文件覆盖回来，不删本次新增的文件，也不清理新建的目录 | `:186-190` |
| E | `HandleDeleteList` 删掉的文件不登记进任何清单 ⇒ 后续复制失败时被删的文件不回来，目录既不是旧的也不是新的。恢复有料（全量备份里就有），只是没人去拷 | `:94`、`:126-150`、`:207` |

主患是 **D2 + D1**：包里只要有一个新增文件排在前面，它后面所有文件都不会被恢复。

参照（已逐行读过）：SimpleUpdater `FileInstaller.cs:47-48` 回滚走两趟——先 `DeleteInstalledFiles`（`:509-520`，逐个 `File.Exists` 守卫后删）再 `RollbackFiles`（`:525-545`，**遍历 `_bakList` 而非已安装清单**，所以结构上踩不到 D2）；删除侧 `:357` 删前先自己拷一份备份 → `:366` 删 → `:380` `_bakList.Add(rPath)`，即删除动作自己登记进回滚清单。我们备份已是全量的，不必照搬删前拷贝，登记路径就够。

~~定下的修法：`Rollback` 接两个清单（安装清单 + 删除清单），**不要**改成遍历备份清单（那等于恢复整个目录，太重）；改两趟——先删本次安装的、再从备份恢复……~~

**2026-10-21 推翻，别再照这段做。** 用户定的方向恰恰是**全量恢复**：备份本来就是全量的（`BackupMiddleware.cs:25`），
失败即把备份整个拷回 app，回滚**不需要任何清单**——「接两个清单」这个思路本身被否掉了，D2 和 E 因此从根上消失。
完整方案（含「只覆盖不清空」这个前提和代价）见 [docs/ROLLBACK_REFACTOR_PLAN.md](../ROLLBACK_REFACTOR_PLAN.md)，且已明确**不在 4.0.0 实现**。
上面那段里仍然有效的部分：每个文件单独 `try/catch` 失败记 Warning 后继续、收尾汇总「恢复 N 个 / 失败 M 个」、文件操作复用 `FileBusyRetry`。

验证工装**没造**（2026-10-21 更正：这里原写「现成」是错的，`_probe_upg/run.sh` 只有单个 `locked.dll`）。
要造的三文件布局与判据已写进 [docs/ROLLBACK_REFACTOR_PLAN.md §5](../ROLLBACK_REFACTOR_PLAN.md)：
`a_new.dll` 新增 / `b_existing.dll` 已有 / `c_locked.dll` 被锁——按现状 `b` 停在 `new`（回滚在 `a` 处就断了），修完 `b` 应回到 `old`。E 再加一个删除清单条目验。

~~顺带一条：`generalupdate_delete_files.json` 会被 `DirtyUnknow` 当差异文件复制进 app 目录并留下。~~
**2026-10-21 实测推翻**：`_probe_upg/run_blacklist.sh` 跑完，`.patch`、`settings.json`、`generalupdate_delete_files.json` 都没进 app 目录——
`BlackListManager.cs:14,18` 的默认黑名单在 `DirtyUnknow:185` 挡住了。这条读代码推错了，别当事实引用。

### 问题 3 的 B（差异线替换主 exe）+ D4 ——2026-10-20 第四场看过，明确不修

`BinaryHandler.cs:375-377` 是 `SetAttributes → File.Delete(原) → File.Move(新→原)`，中间有个「原文件不存在」的窗口。新内容不会丢（那三步在两个 `using` 之外，新文件已写完并关闭，还在同目录的 `{随机名}_{原名}` 里，`DifferentialCore.cs:159`），但没人去捡，`Rollback` 也不管它（见 D4）。

参照已查到，不用再查一遍：

- **velopack 是换路线，不是可照搬的修法**：它不替换正在运行的 exe，而是整目录 rename——`velopack/src/bins/src/commands/apply_windows_impl.rs:35-49` `replace_current_dir` = rename(current→temp_old) → rename(temp_new→current) → 失败 rename 回来。应用装在 `app-<版本>\`，入口靠 locator/快捷方式指向新目录（`src/lib-csharp/Locators/WindowsVelopackLocator.cs`）。要改打包与快捷方式模型。
- **「rename 就不用杀进程」这个前提是假的**：velopack 自己先 `force_stop_package`（`src/bins/src/shared/util_windows.rs:81-93`，枚举该目录进程 + kill，外套 `retry_io`），之后才换目录（`apply_windows_impl.rs:170` 注释原文「we try _REALLY HARD_ to stop the package」）。`:37-38` 的失败文案原文「one or more running processes prevented it」——rename 同样会被运行中的进程挡住，它靠重试（10/30/10 次 × 1000ms，`util_common.rs:36-52`）。
- **rename-aside 的权威做法就是那三步**：失败重试 30 次 → 把旧的移回（`:41-44`，注释原文「restore the old version, otherwise the cleanup would delete the only copy of the app」）→ 移回也失败才报「app was left in a broken state」（`:45-48`）。有测试覆盖：`:289`、`:305`。
- **`ReplaceFileW` 没有任何主流 updater 在用**：velopack、Squirrel.Windows（61 源文件）、NetSparkle、GeneralUpdate（399 源文件）全部零命中。别当出路。Squirrel 挡不住时走 `MoveFileEx` + `DELAY_UNTIL_REBOOT`（`src/Squirrel/Utility.cs:687,694`、`UpdateManager.ApplyReleases.cs:601`）。
- 互证：上游 GeneralUpdate 的 `src/GeneralUpdate.Differential/` 里 `SetAttributes|File.Move|File.Delete` 零命中，Squirrel 的 `BinaryPatchUtility.cs` 只写流不管放置 ⇒ 我们的 delete-then-move 不是从这两处继承的。

一个**未验的前提**，动手前必须先验：Windows 上能不能**改名**一个正在运行的 exe（印象是能改名、不能删除/写入）。`_probe_pm` 那套现成工装（`cmd.exe` 副本 + `ping -n` 挂住）直接能验，别凭印象开工。
