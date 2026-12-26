# 本场交接（2026-10-21 第五场）：重试预算的否证 · 成功日志 · 回滚重构计划

> 上一场见 [HANDOVER-upgrad-robustness.md](HANDOVER-upgrad-robustness.md)（那份的 §0/§5/§7/§8 已按本场结果更正）。
> **下一场见 [HANDOVER-4.0.0-pack-and-changelog.md](../active/HANDOVER-4.0.0-pack-and-changelog.md)** —— 本文 §0 的两条（回填两个 `Upgrade.exe`、跑五组探针）已在下一场结，
> 前五场的改动也已拆成 14 个提交（`2740a77..d6bc8f4`）；本文 §5 的未处理清单仍然有效。

---

## 0. 下一步第一件事

1. **本场代码改动净量很小**（见 §4），但和前面四场混在同一批未提交的工作区改动里；
   **AOT 与 Framework 两个 `Upgrade.exe` 仍未回填**——成功日志的修复不重新 publish 就进不了 NuGet 包。
2. 提交前跑这五组，全绿才提：
   ```bash
   bash _probe_upg/run.sh          # 失败路径：重试行 4 / 放弃 1 / Critical 1 / 补救重启 1 / 成功日志 0
   bash _probe_upg/run_once.sh     # 成功路径：行数=1 => PASS / 带成功标记 1 / 成功日志 1
   bash _probe_upg/run_budget.sh   # 5 文件全锁死：耗时 4s / 重试行 4 / 总预算放弃 0
   bash _probe_upg/run_blacklist.sh# 黑名单：.patch 与 .json 都不进 app 目录 / a.dll=NEW / 成功日志 1
   dotnet build _probe_upg/retry/_probe_retry.csproj -c Debug \
     && ./_probe_upg/retry/bin/Debug/net461/probetry.exe   # 预期 成功=6 放弃=0；出现放弃＝有人又加了总预算
   ```
   另有上一场的 `_probe_pm/fix`、`_probe_pm/warn` 两组（本场未跑，改动不涉及 ProcessHelper）。
3. **回滚重构已立计划、明确不在 4.0.0 做** → [docs/ROLLBACK_REFACTOR_PLAN.md](../ROLLBACK_REFACTOR_PLAN.md)。
   要动 `DifferentialCore.Rollback` 先读它，缺陷/改法/参照/工装判据都在里面，**别重新分析**。
4. 4.0.0 期间**别把「回滚会救场」当任何设计的依据**——它现在大概率不完整且无痕（空 `catch {}`）。

## 1. 三件事

### 1.1 「整次安装重试总预算」——试了，撤了

交接 §5.1 原写「N 个文件全被锁 = N × 4 秒」，据此做了 `TotalAttempts = 15`。做完实测，**两种场景都不支持这个改动**：

| 场景 | 会累加吗 | 预算触发后 |
|---|---|---|
| 文件被**锁死** | **不会**——`FileBusyRetry.Run` 抛就中断调用方的 `foreach` | 永不触发 |
| 文件被**短暂**锁、都在 5 次内成功 | 会（实测 6 个文件累计 18 次等待、全部复制成功） | **误杀一次本来会成功的安装** |

第二行是关键：那种场景重试正在起作用，砍预算等于把「慢但会成功」换成「快且失败」，还要走坏掉的回滚。已撤，
`FileBusyRetry.cs` 里留了一条注释挡后来人。**我上一场说「交接那条准确」是错的**——只数了调用点，没追控制流。

### 1.2 成功日志修复（本场唯一的净改动）

`Kill()` 原本在 `StartApp(true)` 末尾、排在 `Installation is complete.` 之前 ⇒ 那行永远落不了盘。
改成 `UpgradApp.KillSelf()`，由 `Program.cs` 在成功日志**之后**调用。实测见 §2。

### 1.3 两条安装分支的审查

- **全量线（补丁包）实测没问题**：`run_blacklist.sh` 里 `.patch`、`settings.json`、`generalupdate_delete_files.json`
  都没进 app 目录（`BlackListManager.cs:14,18` 的默认黑名单在 `DirtyUnknow:185` 挡住了）；`a.dll` 正确更新；patch 目录清空。
  这**推翻了上一场 §6 那条**「delete_files.json 会被复制进 app 目录」。
- **差异线只读了代码、未实测**（用户 2026-10-21 说先不管）：`BinaryHandler.cs:375-377` 的
  `SetAttributes → File.Delete → File.Move` 不走 `FileBusyRetry`（C 没覆盖差异线收尾三行）；
  `DirtyPatch:162` 的 `{随机名}_{原名}` 临时文件写在 app 目录、失败不清理；
  bsdiff 只 sanity-check `newSize`（`:320`、`:351`），**不校验 app 里的旧文件与补丁基线一致**。
- **删除清单的匹配方式是错的**：`HandleDeleteList:141` 只比 `del.Hash`，文件名不参与（`old` 是 `FileInfo`，`Name` 没用上），
  清单里明明存着路径（`FileNode.RelativePath`）。后果：app 里任何与清单某项内容相同的文件都会被删。
  `FileNode.cs:48` 的 `Equals` 才是 hash+文件名，这条路径没走它。**未修**。

## 2. 实测

| 探针 | 路径 | 结果 |
|---|---|---|
| `run_once.sh` | 成功 | `Installation is complete` **1 行**；仍 `行数=1 => PASS`（没引入双启） |
| `run_blacklist.sh` | 成功 | **1 行**；`a.dll=NEW`；patch 已清空；`.patch`/`.json` 未进 app |
| `run.sh` | 失败 | **0 行**；`Critical: 1`；重试行 4 / 放弃 1 / 补救重启 1 |
| `run_budget.sh` | 失败 | **0 行**；`Critical: 1`；耗时 4s；重试行 4；日志里**只有 `locked1.dll` 被尝试过** |
| `_probe_upg/retry/` | 短暂锁 | 撤预算后 `成功=6 放弃=0`、重试行 18、总预算行 0 |

`retry/` 探针**验过能 FAIL**：把 `TotalAttempts` 临时改 999 时得 `成功=6 放弃=0` / 重试行 18 / 总预算行 0；
改回 15 时（撤销前）得 `成功=5 放弃=1` / 重试行 15 / 总预算行 1。它现在用本进程 `FileShare.Read` 造真实
`ERROR_SHARING_VIOLATION`（放弃行带「正由另一进程使用」原文），不是伪造 HResult。

构建：升级器两 TFM 0 错误 92 警告（与基线一致）。核心库那次显示 0 警告是**增量构建 up-to-date 骗人**，不是真的没警告。

## 3. 坑（本场新增）

- **看到 `foreach` 里的重试就推「N × 每次预算」之前，先问抛出去之后循环还在不在。** 本场这个错就是这么来的。
- **`Path.GetExtension(".json")` 返回 `".json"`，不是空串**（点不是最后一个字符就返回从点起的子串）。
  我按「返回空串」推了一整条「黑名单形同失效」，实测直接推翻。凡是要判 `GetExtension`/`GetFileName` 的边界，跑一行再说。
- **`UpdateLog` 的 Trace sink 在 net461 控制台里不落任何地方**——探针要数日志必须自己 `UpdateLog.Sink = new FileUpdateLogger(...)` 落盘，
  否则 grep 到 0 行会误判成「没有重试发生」。

## 4. 磁盘状态

| 文件 | 状态 |
|---|---|
| `AttnSoft.Upgrade/UpgradApp.cs` | `Kill()` 移出 `StartApp` → `KillSelf()`；`succeeded=false` 的注释去掉「不结束自身」 |
| `AttnSoft.Upgrade/Program.cs` | 成功日志之后调 `upgradApp.KillSelf()` |
| `AttnSoft.Upgrade/FileBasic/FileBusyRetry.cs` | 回到只有每文件 5 次上限；新增一条「别加整次安装总预算」的注释 |
| `docs/ROLLBACK_REFACTOR_PLAN.md` | 新建，回滚重构完整方案（不在 4.0.0 实现） |
| `_probe_upg/run_budget.sh` | 新建，锁死 N 个文件验「会不会累加」（不进版本库） |
| `_probe_upg/run_blacklist.sh` | 新建，验全量线的黑名单过滤（不进版本库） |
| `_probe_upg/retry/` | 新建，链 `FileBusyRetry.cs` 直接验计数（不进版本库） |
| `_probe_upg/mkpatch/` | 造过又删了——差异线端到端需要真补丁，用户说先不管 |
| `HANDOVER-upgrad-robustness.md` | §0/§5/§7/§8 按本场更正 |
| `HANDOVER-processhelper-path.md` | §6 三处更正：工装没造、`delete_files.json` 不会进 app、「接两个清单」的修法被否 |
| `HANDOVER-melshim-conflict.md` | §6 第一条（`MainModule` 跨位数）标为已在第三场结 |

## 5. 未处理清单在哪

- **回滚（D1–D5、E、D4）** → [docs/ROLLBACK_REFACTOR_PLAN.md](../ROLLBACK_REFACTOR_PLAN.md)，含验证工装判据与参照。
- **删除清单按 hash 匹配 → 应按路径** → 本文 §1.3，未修。
- **差异线四条**（B 窗口、`BinaryHandler` 收尾无重试、临时文件残留、无基线校验）→ 本文 §1.3，未实测未修。
- **B（差异线替换主 exe）** → [HANDOVER-processhelper-path.md §6](HANDOVER-processhelper-path.md#6-仍未定--未处理)，动手前先验「Windows 能否改名运行中的 exe」。
- **C2 未验**（`WaitForExit` 超时记 Warning）→ [HANDOVER-upgrad-robustness.md §4](HANDOVER-upgrad-robustness.md)。
- Linux 升级链路断的、`Upgrade.exe` 落地不删且输入无认证、`Environment.Exit(0)` 在库代码里、待修清单 8/9/10
  → [HANDOVER-processhelper-path.md §6](HANDOVER-processhelper-path.md#6-仍未定--未处理) 与 [HANDOVER-melshim-conflict.md §6](HANDOVER-melshim-conflict.md)。
