# 回滚重构计划（不在 4.0.0 实现）

> 立档：2026-10-21。决定：**4.0.0 不重构回滚**，本文是留给后续版本的完整方案，
> 分析、参照、验证工装判据都已做完，下次照做即可，**不要重新分析一遍**。
>
> 相关：缺陷来源见 [HANDOVER-processhelper-path.md §6](active/HANDOVER-processhelper-path.md#6-仍未定--未处理)，
> 升级器可靠性 A/C 见 [HANDOVER-upgrad-robustness.md](active/HANDOVER-upgrad-robustness.md)。

---

## 1. 为什么不在 4.0.0 做

回滚是失败路径上的逻辑，正常升级不经过它。现有实现是坏的但**不留痕迹**（空 `catch {}`），
所以它没有制造可见故障，只是让失败时的目录状态不可预期。4.0.0 已完成的 A（失败也重启主程序）
和成功日志修复，已经让失败**可归因**了；把回滚重构压到后续版本，风险可控。

代价要认：4.0.0 里升级失败后，目录可能停在半新半旧状态，而 A 会把这个目录里的程序重启起来。
「D 修好之前 A 的重启质量上不去」这句仍然成立。

## 2. 现状：代码在哪、坏在哪

全在 `AttnSoft.Upgrade/Differential/DifferentialCore.cs`。

回滚入口两处，两条安装线各一处：

| 线 | 登记清单 | 回滚调用 |
|---|---|---|
| 差异线 | `installfiles`（`:88` 建、`:104` 存的是 **`.patch` 路径**） | `Dirty` 的 catch `:111` |
| 全量线 | `list`（`:177` 建、`:195` 存 patch 侧文件路径） | `DirtyUnknow` 的 catch `:205` |

`Rollback` 本体 `:210-230`：遍历清单 → 把 patch 相对路径反推成备份路径 → `File.Copy(备份→app)`。

| | 缺陷 | 位置 |
|---|---|---|
| D1 | `try` 包在 `foreach` **外面** ⇒ 第一个文件失败就放弃全部剩余恢复 | `:212` 对 `:214` |
| D2 | 遍历**已安装清单**再反推备份路径；本次**新增**的文件备份里根本没有 ⇒ `File.Copy` 必抛 ⇒ 触发 D1。备份是宿主在安装**前**做的全量备份（`BackupMiddleware.cs:25`），新增文件必然不在里面 | `:214`、`:223-224` |
| D3 | 空 `catch { }` ⇒ D1/D2 完全无痕，日志分不清「回滚过了」还是「半回滚」 | `:227-229` |
| D4 | 差异线清单存的是 `.patch` 路径，反推出的 `backupFile` 指向一个不存在的 `.patch` 备份 ⇒ 差异线回滚基本是空操作（**读代码推出，未实测**） | `:104` → `:216`、`:223` |
| D5 | 只把旧文件覆盖回来，不删本次新增的文件，也不清理新建的目录 | `:186-190` |
| E | `HandleDeleteList` 删掉的文件不登记任何清单 ⇒ 后续复制失败时被删的文件不回来 | `:142-152` |

**主患是 D2 + D1**：升级包里只要有一个新增文件排在失败点之前，它后面所有文件都不会被恢复。
升级包带新增文件（新依赖 dll）是常态。

**全部未实测**——D1/D2/D3/D5/E 是读代码确诊，D4 连读代码推出都算勉强。

## 3. 定下的新逻辑：失败即全量恢复

设计前提（用户 2026-10-21 明确）：

- 用户同意升级 = 授权升级的全部动作，**不在回滚里做任何"询问/保留列表"**。
- 备份已经是全量的（`BackupMiddleware.cs:25` 按 `SkipDirectorys` 过滤后备份整个 `AppPath`），
  那恢复就应当是全量的。**回滚不需要任何清单**——不需要"删除清单"，也不需要"本次动了哪些文件"。

### 改法

1. 新增 `RollbackAll(appPath, backupPath)`：遍历备份目录**全部**文件，逐个
   `FileBusyRetry.Run(() => File.Copy(备份→app, overwrite: true))`。
   每个文件**单独** `try/catch`，失败记 Warning 后继续；收尾汇总「恢复 N 个 / 失败 M 个」，`M > 0` 用 Warning。
2. 回滚入口收敛到**一处**：只留 `Dirty` 的 catch（`:111`）。`DirtyUnknow` 的 catch（`:205`）不再自己回滚、只 throw
   ——否则异常冒到 `Dirty` 会恢复两遍。
3. 删掉清单机制：`:88`、`:104`、`:177`、`:195`。**D2 和 E 一起消失**（没有清单就没有"清单里多了一个备份里没有的文件"）。
4. **只覆盖、不清空 app**。备份目录 `app-<版本>` 本身就在 app 里（`BackupMiddleware.cs:18`），
   清空会连备份一起删；app 里也可能有用户运行期数据。
   副作用：本次新增的文件留在原地。旧版本不引用它，通常无害——这是明确接受的取舍。
5. 文件操作复用 `AttnSoft.Upgrade/FileBasic/FileBusyRetry.cs`（C 那轮已建好，回滚时文件同样可能被锁）。

### 代价

失败时把备份整个拷回去，不是只拷动过的几个文件。要认的量：备份多大就拷多大。
（**未量过** SharpDevelop 宿主的发布目录尺寸——动手前先量一次，决定要不要加进度日志。）

## 4. 顺带一起处理的

- **删除清单按 hash 匹配是错的**：`HandleDeleteList:141` 只比 `del.Hash`，文件名不参与
  （`old` 是 `FileInfo`，它的 `Name` 没用上）。清单里明明存着路径（`FileNode.RelativePath`）。
  后果：app 里任何与清单某项**内容相同**的文件都会被删，包括用户自己的文件。
  改成按路径匹配即可，改动很小。注意 `FileNode.cs:48` 的 `Equals` 才是 hash+文件名，这条路径没走它。
- **差异线的 `BinaryHandler.cs:375-377`**（`SetAttributes → File.Delete(原) → File.Move(新→原)`）
  不走 `FileBusyRetry`，且中间有"原文件不存在"的窗口（B）。新内容不会丢——那三步在两个 `using` 之外，
  新文件已写完关闭，还在同目录的 `{随机名}_{原名}` 里（`DifferentialCore.cs:162`），但没人去捡。
  全量恢复会把备份里的旧文件拷回来，所以 B 的后果在新模型下变轻，但那个临时文件仍会残留。
- **`DirtyPatch:162` 的临时文件写在 app 目录**，失败时没人清理。

## 5. 验证方案（先拿到 FAIL，再改）

工装 `_probe_upg/`（不进版本库）。**三文件布局还没造**——
`HANDOVER-processhelper-path.md:149` 写的"验证工装现成"是不对的，现在的 `run.sh` 只有单个 `locked.dll`。

要造的场景：patch 目录里放

- `a_new.dll` —— app 里**没有**（本次新增）
- `b_existing.dll` —— app 里**有**（会被覆盖）
- `c_locked.dll` —— app 里有且被一个 app 目录**之外**的进程攥着（`_probe_upg/locker/`），复制必失败

判据：

| | 改前（预期） | 改后（预期） |
|---|---|---|
| `a_new.dll` | 已装进 app | 仍在 app（只覆盖不清空） |
| `b_existing.dll` | **停在 `new`** ← 回滚在 `a_new` 处就断了 | 回到 `old` |
| `c_locked.dll` | `old` | `old` |
| 日志 | 无任何回滚痕迹 | 有「恢复 N 个 / 失败 M 个」汇总 |

E 再加一个删除清单条目验：被删的文件在改后应被拷回来。

**必须先跑改前拿到 `b_existing=NEW`**，才能证明这工装能 FAIL——照 `_probe_upg/run_once.sh` 那次的做法。

## 6. 参照（已逐行读过，别再查一遍）

- **SimpleUpdater**（本地克隆 `E:\本地克隆\AutoUpdate\...\FileInstaller.cs`，只读）：
  回滚走两趟——先 `DeleteInstalledFiles`（`:509-520`，逐个 `File.Exists` 守卫后删），
  再 `RollbackFiles`（`:525-545`，**遍历 `_bakList` 而非已安装清单**，所以结构上踩不到 D2）。
  删除侧 `:352-386`：删前先 `File.Copy` 备份（`:357`）→ `File.Delete` 带 10 次重试（`:366`）→ `_bakList.Add(rPath)`（`:380`）。
  **注意**：它的两趟是"按清单恢复"，我们改成全量恢复后**不需要照搬**；它证明的是"遍历备份清单而非安装清单"这个方向。
  它的 `PreservedFiles` / `DeleteMethod` 规则式保留列表**不照搬**——见 §3 的设计前提。
- **velopack**：不替换正在运行的 exe，而是整目录 rename（`apply_windows_impl.rs:35-49`），
  应用装在 `app-<版本>\`。这是"新版本=完整快照"模型，**天然不需要删除清单**。
  要换这个模型得改打包和快捷方式/locator，不是删代码——本文不采用。
  它自己也是先 `force_stop_package` 杀进程再换目录（`util_windows.rs:81-93`），
  "rename 就不用杀进程"这个前提是假的。
- **`ReplaceFileW`** 没有任何主流 updater 在用（velopack、Squirrel.Windows、NetSparkle、GeneralUpdate 全部零命中），别当出路。

## 7. 动手前必须先验的一件事

Windows 上能不能**改名**一个正在运行的 exe（印象是能改名、不能删除/写入）。
`_probe_pm` 那套现成工装（`cmd.exe` 副本 + `ping -n` 挂住）直接能验。别凭印象开工。
