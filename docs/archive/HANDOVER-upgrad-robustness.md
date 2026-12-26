# 本场交接（2026-10-20 第四场）：升级器可靠性 A + C

> 上一场见 [HANDOVER-processhelper-path.md](HANDOVER-processhelper-path.md)。下一场见 [HANDOVER-rollback-plan-and-log.md](HANDOVER-rollback-plan-and-log.md)。
>
> 本场把问题 3「升级进程交接」拆成 A/B/C/D/E 五条逐个过。**A 和 C 已改并实测**；B、D、E 明确不修，
> 完整分析（含参照与定下的修法）已写进上一场的
> [§6](HANDOVER-processhelper-path.md#6-仍未定--未处理)，本文不重复。

---

## 0. 下一步第一件事

1. **本场改动全部未提交**，且和前三场混在同一批工作区改动里；AOT 新产物仍未回填到 `AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe`（跑法见上一场 §0）。
2. 提交前跑这四组，全绿才提：
   ```bash
   bash _probe_upg/run.sh                                    # 本文 §4，A + C 失败路径
   bash _probe_upg/run_once.sh                               # 本文 §4，§2.1 双启
   dotnet build _probe_pm/fix/_probe_fix.csproj -c Debug \
     && ./_probe_pm/fix/bin/Debug/net461/probefix.exe         # 上一场 §4，ProcessHelper 跨位数
   dotnet build _probe_pm/warn/_probe_warn.csproj -c Debug \
     && ./_probe_pm/warn/bin/Debug/net461/probewarn.exe       # 本文 §4，lastErr 分流
   ```
3. **C2 没有实测**（本文 §4 末），要提交就得先承认这点，或者补一个能扛住 `Kill()` 的进程去触发它。
4. §5 那条既有缺陷（成功日志永远写不出来）**已在 2026-10-21 修掉**，见 [HANDOVER-rollback-plan-and-log.md](HANDOVER-rollback-plan-and-log.md)。

## 1. 问题 3 拆出来的五条

| | 内容 | 本场结论 |
|---|---|---|
| A | 安装失败后主程序不会被拉起 | **已修**（§2） |
| B | 差异线替换主 exe 用 delete-then-move，中间有「exe 不存在」的窗口 | 不修，分析在上一场 §6 |
| C | 文件被占用时没有任何重试，一次抛就整批中断 | **已修**（§3） |
| D | 回滚：`try` 在 `foreach` 外、遍历错清单、空 catch | 不修，分析在上一场 §6 |
| E | 删除清单删掉的文件不回滚 | 不修，分析在上一场 §6 |

**只有 B 和 D4 是差异线专属**——A/C/D/E 与走哪条安装策略无关。判据：全量线走 `File.Copy(..., overwrite: true)`（`DifferentialCore.cs:191`），不会先删原文件，所以没有 B 那个窗口。

## 2. A：安装失败也要重启主程序

宿主在 `StartUpgradMiddleware.cs:98` 立刻 `Environment.Exit(0)`，**`Upgrade.exe` 是唯一能把主程序拉回来的进程**。它不拉，用户看到的就是「双击图标没反应」。

三条失败路径（都读过代码）：

| # | 触发 | 改前结果 |
|---|---|---|
| 1 | `DifferentialCore.Dirty` 抛 | `Program.cs` 只记一行 `Critical` → 进程正常退出，`StartApp()` 不执行 |
| 2 | `Dirty` 成功但收尾三行抛（`Clear(patchPath)` / `File.Delete(Version.json)` / `File.Move`） | **文件已装好、版本号没写、程序没启动** |
| 3 | `StartApp` 自己失败（exe 不存在 / `Process.Start` 抛） | 只记 `Error`，且 `Clear(BackupPath)` 和 `Kill()` 都被跳过 |

改法：`StartApp` 原来把三件事捆在一起（启动主程序带成功标记、清备份、`Kill()` 自身），失败路径只要第一件，所以先拆语义。

- `UpgradApp.cs`：`StartApp(bool succeeded)`。`false` 时**不带** `AttnSoft.AutoUpdate.Successful`、不清备份、不 `Kill()`。
  不带标记是硬要求——那个参数的唯一作用是让 `CheckCompletionMiddleware.cs:16-19` 触发宿主的 `OnUpdateCompleted`，失败时带上等于对消费者谎报成功。
- `Program.cs`：`upgradApp` 提到 try 外，catch 里 `StartApp(false)`。

**覆盖不到两条**：`new UpgradApp()` 自身抛时（`UpgradContext.cs:56`、`:60`，`newVersionInfo.json` 缺失或为空）`upgradApp` 是 null，救不了——`StartAppCmd` 只存在于那个 json 里，升级器不知道该启动谁。用户 2026-10-20 明确**不加** `--startAppCmd` 参数补这个洞（json 丢失场景罕见：宿主每次都先删再写 `StartUpgradMiddleware.cs:37-41`、`:62`，写完才 `Process.Start`）。

### 2.1 复查后补的两处（同日）

**A 自己带出来的缺陷：成功路径会把主程序起两次。** `StartApp(true)` 里 `Clear(Context.BackupPath)` 排在 `Process.Start` **之后**（`UpgradApp.cs:84`），而 `StorageManager.DeleteDirectory`（`StorageManager.cs:82-96`）不吞异常——备份目录里有个删不掉的文件就抛 → 冒到 `Program.Main` 的 catch → `StartApp(false)` → **第二个实例**。改前不会（catch 里不调 `StartApp`），是 A 引入的。修法是把 `Clear` 单独兜住记 Warning：备份没清掉是收尾瑕疵，不该反过来否定一次已成功的升级。不加「已启动」标志位。

**上一场末那条 Warning 有良性噪声。** 进程在 `GetProcesses()` 和 `OpenProcess` 之间退出时报 `lastErr=87`（实测 `pid=0` 走的就是 87），无害，却也被记成 Warning。改法：`TryGetProcessPath` 加 `out int lastErr`，`KillByNameInDir` 里 87 走 Debug、其余（含 5 = 权限不足）走 Warning 并把码带进日志。`KillAllInDir` 传 `out _`，行为不变。

## 3. C：文件锁重试

新建 `AttnSoft.Upgrade/FileBasic/FileBusyRetry.cs`：5 次 × 1000ms，**只重试 `IOException` 且 HResult 是 sharing/lock violation（32 / 33）**，其余直接抛。

不照搬参照的 `catch (Exception)` 全重试——磁盘满、路径不存在、权限不足重试不会变好，只是把失败推迟 5 秒再抛一个包过两层的异常。`ex.HResult` 在 net461 上编得过（已编译验证，不是推断）。

三个调用点：`DifferentialCore.cs:191`（全量复制）、`:147-148`（删除清单）、`UpgradApp.cs` 的两处版本文件操作。

**C2**：`ProcessHelper` 两处 `WaitForExit(5000)` 的返回值原先被丢——等不到也照样往下走，然后 `File.Copy` 必抛。现在超时记 Warning，把原因从「File.Copy 抛了」变成「某个进程没退出」。这条不降低失败率，只让失败可归因。

重试必须带日志：`Upgrade.exe` 是 `CreateNoWindow = true` 启动的（`StartUpgradMiddleware.cs:78`），没有界面，静默等 5 秒对用户就是「程序没反应」。

参照：SimpleUpdater `FileInstaller.cs:420-444`（备份+删除重试 20 次）、`:448-467`（复制重试 10 次），每次 `Thread.Sleep(1000)`；velopack `util_common.rs:36-52` 的 `retry_io` 10/30/10 次 × 1000ms。5 次是用户定的，比两个参照都短，理由是「进程已经被 Kill 过一轮」。

## 4. 实测

工装 `_probe_upg/`（不进版本库）：`fakeapp/` 假主程序，把收到的命令行落盘到 `fakeapp_args.txt`，用来验「有没有带升级成功标记」；`locker/` 以 `FileShare.Read` 攥住文件——读得到（`Compare`/`Hash` 不受影响），写或覆盖必抛 `ERROR_SHARING_VIOLATION`，这就是杀软或别的进程攥着文件时的形态。locker 在 app 目录**之外**，所以 `KillAllInDir` 杀不到它。

```bash
bash _probe_upg/run.sh
```

失败路径（patch 里的目标被锁）：

```
升级器耗时 4s（5 次重试 ≈ 4s）
重试行: 4   放弃行: 1   Critical: 1   补救重启行: 1
args=...\fakeapp.exe          带成功标记: 0
备份目录: 还在    Version.json: 还在    locked.dll=old
```

成功路径回归（同一套工装去掉锁）：

```
args=...\fakeapp.exe|AttnSoft.AutoUpdate.Successful   ← 标记仍在
备份目录: 已清    Version.json 内容已是新的    newVersionInfo.json 已消费
locked.dll=new
```

两条合起来：失败时不带标记、不清备份、主程序仍被拉起；成功时这三样与改前一致。

构建：核心库四 TFM、升级器两 TFM 均 0 错误，警告数与改前一致（135 / 92）。

`_probe_upg/run_once.sh` 验 §2.1 的双启：升级成功，但 `backup/keep.bin` 被 app 外的 locker 攥着 ⇒ `Clear(BackupPath)` 必抛。假主程序改成**追加**写（一行一次启动），行数就是被起了几次。

```
清理失败 Warning: 1
行数=1  => PASS      带成功标记的行: 1
```

**这条 PASS 是验过探针能 FAIL 的**：把 `Clear` 的 try/catch 临时撤掉重跑，得到 `清理失败 Warning: 0` / `行数=2 => FAIL`——双启是真的，不是推测。撤掉的那次改回原样了。

`_probe_pm/warn/` 复跑验 lastErr 分流：`[Warning] ... (lastErr=5)，未结束它: svchost (pid=4104)`，84 行照旧。**87 那条分支没有实测**——探针里没有名字命中的进程会在枚举和取路径之间退出。

**没跑到的**：C2 和上面那条 87。C2 是探针里没有进程能扛住 `Kill()`；两者都只是把已有信息读了一次或改了级别，风险很低，但没验过就是没验过。

## 5. 顺带发现（未修）

**升级器日志里永远不会有 `Installation is complete`。——2026-10-21 已修。**
原缺陷：`StartApp(true)` 末尾的 `Process.GetCurrentProcess().Kill()` 在 `StartInstall` 内部就把进程干掉了，`Program.Main` 那行轮不到执行
⇒ 日志里「装成功了」和「装到一半崩了」看起来一样，只有 `Critical` 在不在这一条区别。
改法：`Kill()` 移出 `StartApp` 成 `UpgradApp.KillSelf()`，由 `Program.cs` 在成功日志**之后**调用。
实测：成功路径（`run_once.sh`、`run_blacklist.sh`）各 1 行，失败路径（`run.sh`、`run_budget.sh`）0 行且 `Critical` 1 行。

另两条见上一场 §6 与本文 §7，其中一条已被实测推翻：
**`generalupdate_delete_files.json` 不会被复制进 app 目录**——`_probe_upg/run_blacklist.sh` 实测，`.patch`、`.json`、`generalupdate_delete_files.json`
都没进 app 目录，`BlackListManager.cs:14,18` 的默认黑名单挡住了（上一场 §6 那条写反了，已去更正）。
`UpgradApp.cs:22` 的死变量仍在，按规矩只提不改。

### 5.1 A 和 C 自身的残留（复查时列过，用户 2026-10-20 只批了修 1、2，这两条没批）

- **C 的重试预算是按文件算的，不是按整次安装——但由此推的「N × 4 秒」是错的（2026-10-21 实测推翻）。**
  原推法看 `DifferentialCore.cs:194`（原写 `:191`，已漂）在 `foreach` 里、每次 `Run` 独立计数，就得出「N 个文件全被锁 = N × 4 秒，50 个文件 200 秒」。
  **漏了控制流**：`FileBusyRetry.Run` 重试满 5 次就抛，抛出的异常直接中断调用方的 `foreach`。
  `_probe_upg/run_budget.sh` 锁死 5 个文件实测——耗时 4s、重试行 4、放弃行 1，而日志里**只有 `locked1.dll` 被尝试过**，另外 4 个文件一次都没碰到。
  即：等待累加不起来，第一个撞锁的文件就把整次安装判死了。
  唯一会累加的是「每个文件都被**短暂**锁住、都在 5 次内成功」（`_probe_upg/retry/` 实测 6 个文件累计 18 次等待、全部复制成功），
  而那种场景重试正在起作用——**加整次安装预算等于打断一次本来会成功的安装，所以不加**。试过了又撤掉，`FileBusyRetry.cs` 里留了条注释挡着后来人。
  SimpleUpdater 每文件 20 次 ≈ 20 秒同样只在短暂锁下才累加，**别拿它当「这样没问题」的依据**。
- **A 只消掉了「完全起不来」，没消掉「起来就崩」。** 失败时重启的是一个半新半旧的目录（部分文件已覆盖、部分没恢复，而回滚本身还是坏的——见 D）。新旧 dll 混在一起可能启动即崩，比不启动更难排查。这是选 A1 时明确接受的取舍，但它没解决，且和 D 绑在一起：**D 修好之前，A 的重启质量上不去。**

两条不算缺陷但记着：`File.Delete(Version.json)` 成功后 `File.Move` 失败 5 次 ⇒ `Version.json` 没了、`newVersionInfo.json` 还在——这个序列改前就有，下次宿主会重写 json（`StartUpgradMiddleware.cs:37-41`），能自愈。`IsBusy` 只认 32/33，`appPath` 在网络共享上时 `ERROR_NETWORK_BUSY`(55) 这类不重试——**有没有人从网络共享跑应用我不知道**，所以不列成缺陷。

## 6. 坑（本场新增）

- **`cygpath -w` 传相对路径会骗人**：`cygpath -w _probe_upg/_tmp/app` 出来的是相对 Windows 路径，`Upgrade.exe` 在 URI 解析处就炸（`无效的 URI: 未能确定 URI 的格式`），看着像代码坏了。**必须传绝对路径**（`$PWD` 拼出来再转）。
- **别对整段输出 `iconv -f GBK`**：脚本自己的 echo 是 UTF-8，会被转坏（`cannot convert`）。只有 Windows exe 直接写到 stdout 的内容才是 GBK，而探针里那部分已经 `>/dev/null`。
- **`Upgrade.exe` 的日志落在 exe 自己目录**（`Program.cs:19` 用 `AppContext.BaseDirectory`），不是 `--appPath`。找日志要去 `AttnSoft.Upgrade/bin/Debug/net461/upgrade_logs/`。
- 默认 `UpdateLog.MinimumLevel` 是 `Information`（`UpdateLog.cs:29`），但 `Upgrade.exe` 自己设成 `Debug`（`Program.cs:14`），所以升级器日志里 Debug 行全在——`KillAllInDir` 全表遍历一次约 170 行 `OpenProcess 失败 lastErr=5`，属正常噪声。

## 7. 磁盘状态

| 文件 | 状态 |
|---|---|
| `AttnSoft.Upgrade/UpgradApp.cs` | A：`StartApp(bool succeeded)`；C：两处版本文件操作走重试；§2.1：`Clear(BackupPath)` 单独兜住（治双启） |
| `AttnSoft.Upgrade/Program.cs` | A：catch 里 `StartApp(false)` |
| `AttnSoft.Upgrade/FileBasic/FileBusyRetry.cs` | 新建（C） |
| `AttnSoft.Upgrade/Differential/DifferentialCore.cs` | C：`:191`、`:147-148` 走重试 |
| `AttnSoft.AutoUpdate/Common/ProcessHelper.cs` | C2：两处 `WaitForExit` 读返回值；上一场没记的那处——`KillByNameInDir` 里「进程名已命中但读不到路径」记 Warning（默认级别下唯一能看见「该杀的没杀掉」的入口）；§2.1：`TryGetProcessPath` 加 `out int lastErr`，87 走 Debug、其余走 Warning 并带上码 |
| `_probe_upg/run_once.sh` | 新建，验 §2.1 双启（不进版本库） |
| `docs/active/HANDOVER-processhelper-path.md` | §6 追加 B、D+E 两条分析（上一场文档，内容标了「第四场」） |
| `docs/active/HANDOVER-upgrad-robustness.md` | 本文件 |
| `_probe_upg/` | 新建，不进版本库 |

**2026-10-21 追加**（详见 [HANDOVER-rollback-plan-and-log.md](HANDOVER-rollback-plan-and-log.md)）：
`UpgradApp.cs` / `Program.cs` 成功日志修复；`FileBusyRetry.cs` 加了一条「别加整次安装总预算」的注释（改动试过又撤了）；
新探针 `_probe_upg/run_budget.sh`、`run_blacklist.sh`、`retry/`（均不进版本库）；新文档 `docs/ROLLBACK_REFACTOR_PLAN.md`。

未修但已确认的既有项：`UpgradApp.cs:22` 的 `var version = Context.UpdateVersion;` 后面没用到（死变量，按规矩只提不改）。

## 8. 未处理清单在哪

- **回滚（D1–D5、E、D4）已立重构计划并明确不在 4.0.0 实现** → [docs/ROLLBACK_REFACTOR_PLAN.md](../ROLLBACK_REFACTOR_PLAN.md)。
  方向改成「失败即全量恢复」，不再是「按清单逐个恢复」——那份计划里缺陷、改法、参照、工装判据都齐了，别重新分析。
  分析过程仍在 [HANDOVER-processhelper-path.md §6](HANDOVER-processhelper-path.md#6-仍未定--未处理)，但其中两条已被实测推翻（见该节更正）。
- **B（差异线 delete-then-move 窗口）**：未修，参照与前提在上一场 §6；动手前必须先验「Windows 能否改名运行中的 exe」。
- **本文 §4 的 C2 未验**：仍未验（探针里没有进程能扛住 `Kill()`）。
- **§5 的成功日志**：已修（见 §5 更正）。
- 待修清单第 8/9/10 项：[HANDOVER-melshim-conflict.md §6](HANDOVER-melshim-conflict.md)。
