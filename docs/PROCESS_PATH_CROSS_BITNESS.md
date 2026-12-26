# 跨位数取进程可执行路径：实测记录与结论

> 独立文档，记录 AttnSoft.AutoUpdate 在 v4.0.0 排查并修复 `ProcessHelper` 取进程路径缺陷的**完整测试过程**与结论。
> 创建：2026-10-20。文中每条结论都标了来源：**实测** / **源码** / **推断** / **未验证**。
> 代码改动与交接见 [docs/active/HANDOVER-processhelper-path.md](active/HANDOVER-processhelper-path.md)。

---

## 1. 问题

`AttnSoft.AutoUpdate/Common/ProcessHelper.cs` 的两个方法——`KillByNameInDir`（杀应用目录下指定名的进程）和
`KillAllInDir`（杀应用目录下所有进程）——用 `p.MainModule?.FileName` 取**别的进程**的可执行路径，
再按目录前缀决定杀不杀。两处都包在 `try/catch (Exception)` 里，catch 只写日志。

怀疑：32 位进程读 64 位进程的 `MainModule` 会抛异常 → 被 catch 静默吞掉 → 该杀的占用进程没杀掉，且无人知晓。
这条落在「升级器杀掉占用进程」主链路上（`StartUpgradMiddleware.cs:30`、`UpgradMiddleware.cs:37`）。

**这条怀疑当时没有验证。** 按「先确认问题存不存在，再谈解法」的顺序，先写探针。

## 2. 探针设计

全部在 `_probe_pm/`，不进版本库，**不引核心库**（测的是纯 BCL 行为；只有验收探针引）。

| 工程 | 位数 | 作用 |
|---|---|---|
| `_probe_pm/x86/` | x86 | 定向场景 + 全表扫描 |
| `_probe_pm/x64/` | x64 | 同上，做对照 |
| `_probe_pm/anycpu/` | 不设 `PlatformTarget` | 回答「AnyCPU 实际以几位运行」 |
| `_probe_pm/fix/` | x86，引核心库 | 验收修复：32 位调用方能否杀掉 64 位进程 |

定向场景要「已知位数的活目标进程」。这里有个 WOW64 细节：**32 位进程里的 `System32` 被重定向到 `SysWOW64`**，
要起真 64 位进程必须走 `sysnative`：

```csharp
self64 ? Path.Combine(win, @"System32\cmd.exe")   // 64 位探针
       : Path.Combine(win, @"sysnative\cmd.exe")  // 32 位探针要拿 64 位真身
```

同时用 `IsWow64Process` 实测目标位数，不靠路径猜。

## 3. 测试过程——量具翻车的四次，比结论更值得记

### 3.1 `timeout /t` 挂住目标进程 → 假信号

第一版定向场景用 `cmd /c "timeout /t 15 /nobreak"` 让目标进程活着。加了 `Thread.Sleep(1500)` 之后重跑，
**所有格子都抛 299**——连之前 OK 的 64→64 也抛了。

根因不在被测代码：`timeout` 要读控制台输入，`CreateNoWindow = true` 下它**立刻退出**。sleep 之后测的是
**已退出进程**，而「对已终止进程读模块」同样报 299。**这个假信号会把位数问题完全掩盖掉。**

换成 `ping -n N 127.0.0.1`（不需要交互），并加一行存活自证：

```csharp
Console.WriteLine($"... alive={(child.HasExited ? "NO-exited" : "yes")}");
```

### 3.2 一次 NRE 引发的误判

同一轮里，64 位探针读 32 位目标的 `MainModule` 抛 `NullReferenceException`，而**同一进程的 `Modules` 却 OK**。
两条互相矛盾 → 说明测的不是位数行为，而是竞态或进程退出。修好 §3.1 之后这条消失，64→32 稳定 OK。

**教训**：一个通道抛、另一个不抛，先怀疑量具，别急着给被测代码找解释。

### 3.3 编译失败却跑了旧 exe

三次改动（插值里的条件表达式 `CS8361`、`foreach` 单语句体里放声明 `CS1023`、多写一个 `}`）编译失败，
但命令行是 `build && run` 串起来的，grep 只过滤了 `error` 行——**跑的是上一版 exe**，输出看着像新结果。

**教训**：`build` 后必须确认 `0 个错误` 再看输出；否则「实测」是假的。

### 3.4 一条推断被实测否掉

我一度推断 `ProcessHelper.cs:24` 的 `p.ProcessName`（在 `try` **之外**）也会抛 299 → 那么
`KillByNameInDir` 不是「静默杀不掉」而是整个方法中断、异常冒到调用方。依据是定向场景里确实看到
`ProcessName THROW native=299`。

补了一格全表扫描后**否掉了**：

```
ProcessName total: ok=370 failed=0
target64 MainModule ok=0/187   ProcessName ok=187/187
```

从 `Process.GetProcesses()` 拿的对象，`ProcessName` **从不抛**。定向场景那个 299 是 `Process.Start`
起的对象走另一条取名字的路径，不适用。**推断不能跨对象类型外推。**

## 4. 结论（实测）

x64 Windows 11，x86 与 x64 两个探针各跑一遍：

| 通道 | 32 位调用方 → 64 位目标 | 64 位 → 32 位 |
|---|---|---|
| `ProcessName`（来自 `GetProcesses()`） | **187/187 OK** | OK |
| `MainModule` / `Modules` | **0/187，必抛 `Win32Exception native=299`** | OK |
| `QueryFullProcessImageNameW` | **OK** | OK |
| `Kill()` | **OK**（`WaitForExit=True`） | OK |

三条附带结论：

- **`Modules` 走同一条通道，一起废** → 「不用 `MainModule`、改用 `Modules`」救不了。
- **`Kill()` 跨位数生效** → 换掉取路径的通道之后真能杀掉，不是「修了个还是杀不掉」的空修。这一格是
  专门补的，它决定方案值不值得做。
- **权限是另一条独立失败面**：非管理员下全表 174 个进程 `native=5`（`ACCESS_DENIED`），另有 166 个连
  `PROCESS_QUERY_LIMITED_INFORMATION` 都打不开。**这条修不了**——`QueryFullProcessImageName` 一样
  `ERROR_ACCESS_DENIED`，没有 API 能绕过。

全表扫描的分组表（不依赖子进程，独立于定向场景的第二条证据）：

```
32 位探针：target32 ok=13/13   target64 ok=0/187   unknown ok=0/170
64 位探针：target32 ok=12/12   target64 ok=178/188  unknown ok=0/170
```

## 5. 源码侧对齐

实测与源码互相印证，且源码收窄了实测的表述（**方向是单向的**）：

- dotnet/runtime `ProcessManager.Windows.cs:811-819` 注释原文：
  > If we are running in WOW64 and we want to inspect the modules of a 64 bit process then psapi!EnumProcessModules
  > will return false with **ERROR_PARTIAL_COPY (299)**. In this case we can't do the enumeration at all.

  `:834` 就是 `throw new Win32Exception(ERROR_PARTIAL_COPY, SR.EnumProcessModuleFailedDueToWow)`。
  64 位调用方读 32 位目标不抛（现代 runtime 用 `LIST_MODULES_ALL`，`:808`）。
- net461 的 referencesource `ProcessManager.cs:590-629`，注释与 throw 逐字相同。
- `Process.Modules` 与 `MainModule` 都进 `GetModules`，所以一起受影响。
- **别指望 BCL 自己修好**：dotnet/runtime issue **#14319** 提过给 `MainModule` 换
  `QueryFullProcessImageName` + `PROCESS_QUERY_LIMITED_INFORMATION`，API 评审反问「为什么不直接让 MainModule 能用」，
  最终**没实现**——现 `Process.Windows.cs` 里 grep 不到任何 `QueryFullProcessImageName`。

## 6. 候选方案与参照

| 方案 | 参照 | 前提 |
|---|---|---|
| **P/Invoke `QueryFullProcessImageNameW`** | `Squirrel/Squirrel.Windows` `src/Squirrel/Utility.cs:776-809` + `NativeMethods.cs:60-68,:115` | 零依赖；net461 可用；NativeAOT 可用；跨位数可用 ✅ |
| 同上 + 四级 waterfall | `PSAppDeployToolkit` `src/PSADT/ProcessManagement/ProcessUtilities.cs:419-455` | 用 CsWin32 源生成 + `Span<char>`/C#12，**net461 编不过** |
| `Vanara` 封装 | dahall/Vanara | 运行时 NuGet 依赖 → 被零依赖约束排除 |
| WMI `Win32_Process.ExecutablePath` | 未找到主流 updater 用它 | 要 `System.Management` 包；AOT 下**未验证** |

**是否要按位数分流：不要。** 三个参照全部**零位数分支**（grep `Is64Bit|Wow64|bitness`）：Squirrel `Utility.cs`
只有 `:798` 一处调用、全文件 0 处位数判断；PSAppDeployToolkit `:429` 注释原文「**QueryFullProcessImageName is
the standard API for this purpose**」、0 处位数分支；dotnet/runtime `Process.Windows.cs` 零命中。
**没找到反例。**

`flags` 参数要传 `0`（`PROCESS_NAME_WIN32`，返回 `C:\...`）；传 `1` 返回 `\Device\HarddiskVolumeN\` 形态，
不能用于路径比较。

## 7. 最终改动与验收

`ProcessHelper.cs` 新增 `TryGetProcessPath(Process)`：Windows 走 `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)`
+ `QueryFullProcessImageNameW`，非 Windows 保持 `MainModule`；取不到返回 null 不抛。两个调用点换成它，
外层 `try/catch` 保留（`Kill()` 本身仍会因权限抛）。

三个 P/Invoke 是最小闭环：不 `OpenProcess` 就没句柄；不 `CloseHandle` 的话 `KillAllInDir` 遍历全表
（实测 330+ 进程）每次调用泄漏 300+ 句柄。

验收（`_probe_pm/fix/`，32 位调用方 + 64 位目标，同一次跑给改前对照）：

```
self Is64BitProcess=False IntPtr.Size=4        ← 32 位调用方
target pid=29644 IsWow64Process says=64bit     ← 64 位目标
OLD CHANNEL  THROW Win32Exception native=299   ← 改前的缺陷现场
A KillByNameInDir  exited=True  => PASS
B KillAllInDir     exited=True  => PASS
```

构建基线：核心库四 TFM `--no-incremental` 0 错误；`AttnSoft.Upgrade` net461 0 错误；
**NativeAOT publish exit 0**（`ProcessHelper.cs` 被文件链接编进零依赖的 `Upgrade.exe`，P/Invoke 在 AOT 下编得过）。

## 8. 非 Windows 侧（源码，**未实测**）

- Unix 上 `MainModule` **不抛异常而是返回 null**：`ProcessManager.Linux.cs:76` / `ProcessManager.BSD.cs:53`
  把错误全吞掉（`catch { } // eat all errors`）。所以 `TryGetProcessPath` 的 Unix 分支必须对 null 记日志，
  **只挂 `catch` 会完全静默**。
- Unix 整条路径**无 bitness 分支**（WOW64 判断只存在于 `ProcessManager.Windows.cs`）→ 不需要等价修复。
- 两个未修的 Linux 取路径问题：`/proc/<pid>/exe` 是解析过符号链接的真实路径 → `AppPath` 是符号链接时
  前缀比较必然不匹配；`ParseMapModules.cs:127` **不剥 ` (deleted)` 尾缀** → 升级器换掉正在运行的 exe 后
  `FileName` 带这个尾缀，前缀比较和存在性判断都会错。后者比前者更贴升级场景。
- 但 Linux 升级链路本身是断的（`UpgradMiddleware.cs:26` 无条件取 win-x64 的 Windows PE，`:27` 又把扩展名置空），
  所以这两条修了也观测不到。

## 9. 顺带查清的位数判断问题

- **`Environment.Is64BitProcess` 的实现就是 `IntPtr.Size == 8`**（dotnet/runtime `Environment.cs:209-211`），
  `Is64BitOperatingSystem => Is64BitProcess || Is64BitOperatingSystemWhen32BitProcess`，后者在
  `Environment.Windows.cs:119-120` 就是 `IsWow64Process(GetCurrentProcess())`。
  → 「当前进程是 WOW64 下的 32 位」⟺ `!Is64BitProcess && Is64BitOperatingSystem`（一步推导，非原文）。
- **`RuntimeInformation.OSArchitecture` 有权威记录在案的坑**：dotnet/runtime issue **#26612**（closed, won't fix）。
  ARM64 Windows 上跑 x86 代码时它报 `X86`、`Is64BitOperatingSystem` 报 `False`；从 Win10 ARM64 **build 21277**
  起同一场景改报 `X64`/`true`——**同一 API 在不同 Windows 版本给相反答案**。`jkotas`：
  「`OSArchitecture` is a questionable API… basically in arms race with how good the OS architecture emulation is」。
  macOS Rosetta 2 同样。**判断位数别用它。**
- **AnyCPU 不能推定位数**：Roslyn 把 `anycpu` 与 `anycpu32bitpreferred` 当两个不同平台值
  （`CSharpCommandLineParser.cs:1843-1850`），MSBuild 也因 `Prefer32Bit` 改变工具解析
  （`Microsoft.Common.CurrentVersion.targets:868-873`）。实测：**SDK-style + AnyCPU + net461 在 x64 上跑 64 位**
  （`Environment.Is64BitProcess=True`、`IntPtr.Size=8`）。
- **`Prefer32Bit` 在 SDK-style 与非 SDK-style 里的默认值，两轮 GitHub 都没查到**（`dotnet/sdk` 的 props 路径全 404）。
  所以「传统 csproj 的 AnyCPU 默认跑 32 位」**无依据**，不要当结论用。

## 10. 坑清单

- **`timeout /t` 不能挂住探针目标进程**（`CreateNoWindow` 下立刻退出 → 测到已退出进程 → 同样报 299，假信号）。用 `ping`。
- **Win11 的 `System32\notepad.exe` 是转发到 Store 版的 stub**，复制到别处运行会一起来就退出。用 `cmd.exe` 副本。
- **32 位进程里的 `System32` 被 WOW64 重定向到 `SysWOW64`**，拿 64 位真身要走 `sysnative`。
- **PE 头 `CorFlags` 的位号**：权威定义在 dotnet/runtime `System/Reflection/PortableExecutable/CorFlags.cs`，
  `Prefers32Bit = 0x20000`（**bit 17**）。用 `(flags >> 3) & 1` 读到的是 `StrongNameSigned`，**结论会完全反**。
  `_probe_pm/pehead.py` 至今没修好（RVA→文件偏移也有 bug），**别用它下结论**——判断位数用运行时自报。
- **多目标构建不加 `--no-incremental` 会骗人**：常常只出一两个 TFM，看着像通过其实没编。
- **`build` 失败时别跑输出**：`build && run` 串起来、grep 只看 `error` 行，很容易跑的是上一版 exe。

## 11. 复跑命令

```bash
dotnet build _probe_pm/fix/_probe_fix.csproj -c Debug && ./_probe_pm/fix/bin/Debug/net461/probefix.exe
dotnet build _probe_pm/x86/_probe_pm32.csproj -c Debug && ./_probe_pm/x86/bin/Debug/net461/probepm32.exe 15000
dotnet build _probe_pm/x64/_probe_pm64.csproj -c Debug && ./_probe_pm/x64/bin/Debug/net461/probepm64.exe 15000
dotnet build _probe_pm/anycpu/_probe_anycpu.csproj -c Debug && ./_probe_pm/anycpu/bin/Debug/net461/probeanycpu.exe
```

关键输出用 ASCII：net461 exe 的中文在 Git Bash 下是乱码（要 `| iconv -f GBK -t UTF-8`）。
