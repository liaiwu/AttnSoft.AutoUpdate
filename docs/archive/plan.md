# 任务计划：4.0.0 日志重构与发布收口

> 由 planning-simple 技能创建/维护。恢复会话时先读本文件，再读 findings.md / progress.md。

## 当前任务
- **Slug:** refactor-logging-4-0-0
- **状态:** done（代码、文档、两份嵌入 exe 全部完成并验证；尚未 git commit）

## 目标
把 4.0.0 的日志从「`Console.SetOut` 劫持 + `#if DEBUG`」重构为基于 Microsoft.Extensions.Logging
类型体系的 `UpdateLog` 门面，使 Release 构建也有日志、且对宿主进程无侵略性；随后重新生成核心库
嵌入的两份 `Upgrade.exe`，让修复真正到达消费者。

## 范围
- In：核心库日志抽象、`Upgrade.exe` 的日志行为、三份文档同步、双目标（net461;net10.0）构建配置
- Out：差分主路径（`DifferentialCore.Dirty`）加日志、`upgrade.log` 轮转清理、net461 升级器的
  Newtonsoft 依赖修复（已决定用文档说明代替）、单元测试项目

## Todo / Backlog
- [x] refactor-logging-4-0-0：日志抽象与六个问题的修复（代码+文档，已验证）
- [x] regen-aot-upgrade-exe：重新生成 `AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe`
- [x] regen-framework-upgrade-exe：已用 net461 Release 产物覆盖 `Upgrade/Framework/Upgrade.exe`（用户确认）
- [ ] （未定）提交本轮全部改动 —— 全部仍在工作区，无 commit

代码审查（`.full-review/05-final-report.md`，基线 `cbf2904`）的 P0 逐条处理：
- [x] review-p0-7：删除 `#if WINDOWS` 的 `runas` 死分支（实测四目标均不定义 `WINDOWS`，零行为变更）
- [x] review-p0-4：`FileTree` BST → `RelativePath` 字典（假阳性归零、12000 文件不再栈溢出）
- [x] review-p0-3：Zip Slip —— `GetFullPath` + 带尾分隔符的前缀断言；顺带修掉一个从未生效的坏 Regex
- [ ] review-p0-6：`HandleDeleteList` 哈希提到循环外（K×N → N 次全文件 SHA256）—— 方案已给，待点头
- [ ] review-p0-2：空 `Hash` 即拒 —— 方案已给，**破坏性**（`Hash=""` 的服务端会失败），待明确认
- [x] review-p0-5：**用户否决，三处匹配均不改** —— 「命中即跳过」就是规则本身，详见「已做决策」
- [x] review-p0-1：TLS —— 按用户决定保留宽松默认（`=> true` 未动），已补上「打警告」那一半，
      挂在 URL scheme 而非回调上
- [x] download-hardening：下载失败改为 throw 且不进 next（D-1）、URL query 文件名（D-2）、
      半包清理（D-4）、缓冲区 10KB→64KB —— 实测 14 项全过
- [x] download-no-truncate（D-3）：**需求不成立，关闭。`HttpClient`/`WebClient` 都不动。**
      三条理由（详见 findings.md 同名节）：① 声明 10 实发 300 是**服务端违反 HTTP**，
      .NET 以 `Content-Length` 为帧边界是守规范，静态文件服务器（IIS/Kestrel/nginx/OSS 签名 URL）
      按实际文件大小算，不会报小；② 按 HTTP 语义，超出声明长度的字节**不属于这个资源**
      （是下一个 pipelined 响应的开头或垃圾），「全部收下」与「保证更新文件正确性」目标相反；
      ③ 即使真截断也拦得住 —— zip 的中央目录在文件末尾，`ZipCompressionStrategy.cs:156` 的
      `new ZipArchive(...)` 直接抛 `InvalidDataException`，`:191-195` 原样 rethrow，**不会装坏包**。
      实测数据（声明 10 实发 300 → 落盘 10 不抛；短读由 `HttpIOException` + D-1 + `TryDeletePartial`
      覆盖）保留在 findings.md 作依据。曾评估过的三条换传输层出路一并作废。
- [ ] **download-tls-timeout（新工作包，未开工）**：https 不校验服务器证书（**零配置项**）+
      停滞超时 + net461 事件双触发。**全部设计、实测证据、实施顺序、已知坑见
      `docs/active/HANDOVER-download-tls-timeout.md`**。要点：
      ① 现状证书校验**不对称** —— 取版本信息 `=> true` 不校验（`UpdateContextExtensions.cs:29`、`:77`），
      下载包却走系统默认校验（两个 `FileDownloader` 都无回调）→ 自签 https 会「取版本信息成功、
      下载失败」。**未实测，开工第一步先复现**；
      ② 停滞挂死**已实测**：`ResponseHeadersRead` 下 `HttpClient.Timeout` 不覆盖响应体读取；
      ③ net461 必须用**派生 `WebClient` 覆写 `GetWebRequest` 设实例级回调**，
      **禁用 `ServicePointManager.ServerCertificateValidationCallback`**（进程级全局，污染宿主）；
      ④ ~~不要顺手加 `ConfigureAwait(false)`~~ **此条已作废（2026-10-18）**：实测没有任何消费者依赖
      「回调在 UI 线程」这条隐式契约（示例与库自带 UI 都有 `InvokeRequired`）。现已全库加
      `ConfigureAwait(false)` + `StartUpdateAsync` 包 `Task.Run`，事件改在线程池触发，列为破坏性变更。
- [ ] download-stall-timeout / download-event-dup：已并入上面的 download-tls-timeout
- [ ] delete-hash-case：删除清单哈希比对是 `SequenceEqual`（Ordinal 逐字符），而
      `HashCheckMiddleware:34` 与 `FileNode.Equals` 都用 `OrdinalIgnoreCase`。手写/第三方生成的
      `generalupdate_delete_files.json` 若用大写十六进制 → **静默删不掉任何东西，无日志**。
      新发现，尚未与用户过
- [ ] skipdir-backup-leaf：`StorageManager.CopyDirectory:170`（Backup）按叶子目录名匹配，
      与另两处的完整路径口径不同。实测无危害（多备份，不损坏数据），用户未表态
- [ ] **upgrade-reliability-overhaul：升级器可靠性大修 —— 用户裁定「在适当时候进行」，
      不在当前 P0 逐条处理范围内。** 完整分析见 `findings.md`
      「`Dirty` 同名错配 —— 补丁打到错误文件上（损坏级，待大修）」一节（共 9 小节，含逐行推演、
      BSDIFF40 无基线校验的证明、后果链、触发条件、修法方向、以及第 9 节的关联项清单）。
      范围：`Dirty:98-99` 按相对路径配对、`Clean:48` 同键对齐、`.Replace` 改剥结尾、
      补丁前后加哈希校验、`Rollback:213` 未剥 `.patch` 导致回滚整体失效（**需先实测确认**）、
      被删文件纳入回滚、备份过早删除（`UpgradApp.cs:81`）、失败临时产物残留。
      **这是本轮审计里唯一会静默产出损坏二进制的问题，且异常检测/回滚/备份三道兜底全部失效。**
- [x] review-clean-dirty：已并入上面的 upgrade-reliability-overhaul（评级上调理由见 findings.md）

## 验收标准
- [x] MUST: 核心库 4 个 TFM（net461/net6.0/net8.0/net10.0）编译 0 错误，警告数不高于基线 223
- [x] MUST: `AttnSoft.Upgrade` 双目标（net461/net10.0）编译 0 错误，警告数不高于基线 136
- [x] MUST: AOT 的 trim 分析阶段无日志相关 IL/AOT 警告
- [x] MUST: 日志初始化失败不中断安装，且失败原因被留痕（实测）
- [x] MUST: 全仓无 `UpdateLogLevel` / `IUpdateLogger` 残留（`.full-review/` 历史报告除外）
- [x] SHOULD: 文档中的每个代码示例都实测可编译可运行
- [x] MUST: 核心库嵌入的两份 `Upgrade.exe` 是包含本轮修复的新产物

## 当前阶段
Phase 6 与 Phase 7 均已收口。**P0 七条现状**：4 条已修并实测（P0-1/3/4/7）、
1 条经用户裁定为设计而非缺陷（P0-5）、2 条仍待用户点头（P0-2 空 `Hash`、P0-6 重复算哈希）。
下载层 D-1~D-4 全部收口（D-3 判为需求不成立）。`Dirty` 同名错配不在报告的 P0 之列，
是本轮审计新上调的损坏级问题，已转大修。

## 下一个工作包（已立项，**开工先读交接文档**）

**`docs/active/HANDOVER-download-tls-timeout.md`** —— 下载层改造：https **不校验服务器证书**
（把取版本信息通道已有的 `=> true` 语义补到两条下载通道）+ 停滞超时 + 事件语义。
用户 2026-10-18 定的方向，本包**尚未写一行代码**。

**范围已收敛到最小**：用户原话「这个我也不太懂，我就是想从 https 能正常下载到文件即可」
⇒ **零配置项**，不做证书文件、不做指纹 pin、不做 mTLS。早先设计的
`ServerCertFile`/`ServerCertThumbprints`/`ServerCertValidator` 一套**已作废**。
安全性也没因此降低：版本信息通道早就 `=> true`，能中间人下载通道的人同样能改版本 JSON 连带换掉
`Hash` —— 给下载加校验挡不住任何人，只会挡住自签证书这种合法用法。

**开工前只剩一件事要问**：停滞超时默认值（建议 30s 无数据即失败；总时长上限建议不做）。

**开工第一步必须先实测复现的前提**：今天证书校验是不对称的 —— 取版本信息 `=> true` 完全不校验，
下载包却走系统默认校验，所以自签 https 服务器会「取版本信息成功、下载失败」。
这个推论是读代码得出的，**未实测**。

顺带实测确认：下载中途停滞会**永久挂死**（`ResponseHeadersRead` 下 `HttpClient.Timeout`
不覆盖响应体读取，停滞 120s 的探针要等服务端关连接才结束）。

## 剩下真正待办的只有 4 件
1. `git commit` —— 24 个改动文件 + 两份二进制 exe，至今零提交；
2. `review-p0-2` 空 `Hash` —— 破坏性，等用户定口径；
3. `review-p0-6` `HandleDeleteList` 重复算哈希 —— 纯性能，等点头；
4. `delete-hash-case` 删除清单哈希大小写 —— 新发现，等过一遍。

另有 `skipdir-backup-leaf`（实测无危害，倾向不动）与 `upgrade-reliability-overhaul`
（用户裁定「在适当时候进行」）两项挂账。

## 阶段

### Phase 1: 审查与问题定位
- [x] 审查 v4.0.0 未提交改动，产出 7 个问题
- **状态:** done

### Phase 2: 六个问题逐个修复（每个都先给方案、用户同意后再改）
- [x] 问题1 日志初始化失败中断安装（Release 回归）
- [x] 问题2 默认 sink 污染宿主 `Trace.AutoFlush`
- [x] 问题3 `MelUpdateLogger` 丢弃 `Category`
- [x] 问题4 README 示例丢堆栈、缺 try/catch（随文档迁移消解）
- [x] 问题5 `upgrade_logs` 无轮转 → 改为单文件 `upgrade.log` 消解
- [x] 问题6 v4.0.0 发布说明与实现不一致
- **状态:** done

### Phase 3: 日志文档独立
- [x] 新建 `docs/LOGGING.md`，README 缩为入口
- **状态:** done

### Phase 4: 类型体系对齐 MEL + 双目标
- [x] `AttnSoft.Upgrade` 恢复 net461 目标，`PublishAot` 条件化
- [x] 删除 `UpdateLogLevel`/`IUpdateLogger`/`MelUpdateLogger`，改用 MEL 的 `LogLevel`/`ILogger`
- [x] net461 与零依赖 Upgrade.exe 走 `Log/MelShim.cs` 兼容定义，`HAS_MEL` 常量区分
- [x] 三处文档同步
- **状态:** done

### Phase 5: 重新生成嵌入的 Upgrade.exe
- [x] `dotnet publish AttnSoft.Upgrade -c Release -r win-x64 -f net10.0`（把 vswhere 目录加进 PATH 即可）
- [x] 覆盖 `AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe`（2665984 → 3108864 字节）
- [x] 用户确认后覆盖 `Upgrade/Framework/Upgrade.exe`（68608 → 71168 字节，net461 Release 产物）
- [x] 覆盖后重新编译核心库：223 警告 0 错误，基线未变
- [x] 实测两份新 exe 的日志行为（隔离空目录内无参运行）
- **状态:** done

### Phase 6: 代码审查 P0 逐条处理（基线 `cbf2904`）
- [x] P0-7 删除 `#if WINDOWS` 的 `runas` 死分支（零行为变更）
- [x] P0-4 `FileTree` BST → `RelativePath` 字典：重写 `Compare`、删 `FileTree.cs`、
      同步 `AttnSoft.Upgrade.csproj` 的 Link、精简 `FileNode`
- [x] P0-3 Zip Slip（实测 12 项全过，顺带修掉一个从未生效的坏 Regex）
- [x] P0-1 TLS —— 保留宽松默认，补上「打警告」那一半
- [x] P0-5 目录跳过 —— 用户裁定为设计，三处匹配均不改
- [ ] P0-6 重复哈希 / P0-2 空 Hash —— 方案已交，仍待点头
- **状态:** done（P0 逐条处理收口；剩 P0-2、P0-6 两项待用户裁定，见「当前阶段」）

### Phase 7: 深度审计（2026-10-18，目录跳过 / 删除清单 / `Dirty` / 下载层）
- [x] 目录跳过六消费点口径审计 —— 临时探针实测三条路径计数（三场景），
      两条差异均经用户裁定为设计。`Restore` 无调用方、`DirtyUnknow:182` 实测行为正确
- [x] 删除清单机制研究 —— `Clean` 全仓无调用方、只认 Hash 不认路径、四条实际约束
- [x] `Dirty:98-99` 同名错配深度分析 —— 9 小节，含 BSDIFF40 无基线校验证明与后果链，
      连带查出 `Rollback` 未剥 `.patch` 导致回滚整体失效（未实测）。**转大修**
- [x] 下载层 `Content-Length` 实测 —— 截断行为确认，D-3 判为需求不成立
- [x] 三次自我错判全部实测推翻并撤回（`IsBlacklisted` 入参、`Path.GetExtension(".patch")`、
      「静默产出截断包」）
- **状态:** done（全部结论落 `findings.md`，未改任何代码）

## 已做决策
| 决策 | 理由 |
|------|------|
| 日志初始化失败时回退 `{TEMP}\upgrade_logs\upgrade.log` | 安装目录不可写与升级失败同源，只留 Trace sink 等于无痕 |
| 默认 sink 惰性创建（`_sink ??= TraceUpdateLogger.Instance`） | 自带 Sink 的消费者不该被改 `Trace.AutoFlush` |
| `Category` 在 MEL 下作为 category 名而非文本前缀 | 拼进 message 会让宿主无法按来源过滤路由 |
| 日志文件用单个 `upgrade.log` 追加，不按日期切分 | 升级器日志量极小，按天分只攒碎片；消解了轮转清理需求 |
| net461 缺 Newtonsoft 只做文档说明（方案 C） | 嵌入释放要覆盖用户 dll 有风险，ILMerge 要加构建依赖 |
| 删除 `UpdateLogLevel`/`IUpdateLogger`，直接用 MEL 的 `LogLevel`/`ILogger` | 4.0.0 未发布，改名零成本；全框架同一份消费者代码 |
| shim 用 `#if !HAS_MEL` 而非 `#if NETFRAMEWORK` | TFM 常量区分不了项目：核心库 net10 有真 MEL，Upgrade.exe 没有 |
| shim 的 `EventId` 完整实现（`IEquatable`+隐式转换+`==`） | 少 10 行会留下「net461 上莫名编不过」的跨框架坑 |
| 同时覆盖 Framework 版 exe | 旧产物是 `#if DEBUG` 那版，Release 零日志；Newtonsoft 缺失是既有问题，覆盖不新增风险 |
| 删除 `#if WINDOWS` 整块而非激活它 | 实测四个目标都不定义 `WINDOWS`，从未编译；激活后是「远端 JSON 驱动的静默提权 + 隐藏窗口」，恶意软件形态 |
| `FileNode.Id` 与 `GetId()` 保留 | 它是 `generalupdate_delete_files.json` 的契约字段；删它不属于「取代整棵树」必需 |
| `Compare` 的字典用 `StringComparer.Ordinal` | 与既有的 `Except`（`ToDictionary` 默认 Ordinal）保持一致，不给大小写变体留缝 |
| `GetAllFiles` 仅第一层判 skip 保持原样 | 用户裁定：设计原意就是只跳过目录的第一层。故它与逐层判定的 `ReadFileNode` 口径不同属正常——是 `Compare` 更宽，不是 `GetAllFiles` 更漏。实测的「`data\upgrade_logs\` 被 Compare 排除却被 `HandleDeleteList` 看见」也是预期行为 |
| P0-5 目录跳过保持原样，三处匹配都不动 | 用户规则：「配置了 `_skipDirectorys`，安装路径本身就不要包含，否则就是跳过——`_skipDirectorys` 高于安装路径」。「安装路径含 `app-` 导致静默不升级」是规则生效，不是误判。两种收窄方案都被否：分段全等会让 `app-1.0.0` 不再命中，而备份目录建在 appPath **里面**（`BackupMiddleware.cs:18`），不命中就把备份拷进自己直到 MAX_PATH；按目录名子串偏离 `_skipDirectorys` 本意 |
| D-3 关闭，`HttpClient`/`WebClient` 都不动 | 需求不成立：超出 `Content-Length` 的字节按 HTTP 语义不属于该资源，且截断包会被 `ZipArchive` 拦下（详见 backlog 该条三条理由）。曾按用户「不截断」的决策评估过换传输层的三条出路，代价（外部 curl 依赖 / 分发 libcurl / 自写 HTTP 栈）与该场景不成比例 |
| `Dirty` 同名错配不在本轮修，转「适当时候大修」 | 用户裁定。它是损坏级且三道兜底全失效（异常检测/回滚/备份），但修法要动补丁配对与回滚语义，风险面比当前 P0 逐条处理的定位大，宜独立成轮 |

## 遇到的错误
| 错误 | 尝试次数 | 处理方式 | 状态 |
|------|----------|----------|------|
| `TargetFrameworkIdentifier` 在 PropertyGroup 求值时为空，net461 也被判成非 Framework | 1 | 条件改用 `'$(TargetFramework)' != 'net461'` | 已修 |
| `BeginScope<TState>` 缺 `where TState : notnull` → CS8633 | 1 | shim 与两个实现一起补约束 | 已修 |
| `level is LogLevel.None or < MinimumLevel` → CS9135（关系模式要求常量） | 1 | 改为普通 `\|\|` 条件 | 已修 |
| 用 `sed` 原地改 `MelShim.cs` 做实验，还原失败污染了每一行 | 2 | 用 Write 整体重写该文件 | 已修，教训：不要用 sed 改源文件做实验 |
| 本机 AOT publish 在 native link 失败（`vswhere.exe` 不在 PATH） | 2 | **不需要** VS 开发者命令行：`vswhere.exe` 装在固定位置，把 `C:\Program Files (x86)\Microsoft Visual Studio\Installer` 加进 PATH 后 `dotnet publish` 直接成功 | 已解决 |
| 以为 `Path.GetExtension(".patch")` 返回空串，据此判定 `DirtyUnknow:182` 传参是 bug | 1 | 实测：.NET 返回 `".patch"`，`IsBlacklisted(".patch") = True`，行为正确 | 已撤回。教训：`Path.GetExtension` 对「整串就是扩展名」的返回值与直觉相反，必须实测 |
| 把 D-3 这个假设性场景当真需求求解，还在 `findings.md` 写了「静默产出截断包」 | 1 | 用户追问「两种下载方式到底存在什么问题」后才回头质疑需求本身：静态服务器不会报小、超出的字节不属于该资源、截断包被 `ZipArchive` 拦住 | 已纠正并撤回表述。教训：**给方案前先问「这场景在我的部署里怎么发生、下游拦不拦得住」**，否则会把不成比例的代价摆成待办 |

## 下次会话交接
0. **新会话开工先读 `docs/active/HANDOVER-download-tls-timeout.md`**（下载层 TLS + 停滞超时工作包）。
   它自带现状事实、设计、实施顺序、已知坑和环境命令，可冷启动；但里面第 1 节那两个问题
   **必须先问用户**，第 2.1 节那个前提**必须先实测复现**，都不要直接照着写代码。
1. 本任务已完成，**全部改动仍在工作区，无 commit**。下一步是提交（需用户同意）。
2. 重新生成 AOT 产物的完整命令（无需 VS 开发者命令行）：
   `export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/Installer"` 然后
   `dotnet publish AttnSoft.Upgrade -c Release -r win-x64 -f net10.0`，产物在
   `AttnSoft.Upgrade/bin/Release/net10.0/win-x64/publish/Upgrade.exe`。
3. Framework 产物：`dotnet build AttnSoft.Upgrade -c Release -f net461`，产物在
   `AttnSoft.Upgrade/bin/Release/net461/Upgrade.exe`（同目录的 `Newtonsoft.Json.dll` **不要**嵌入）。
4. **不要**擅自把 `#if !HAS_MEL` 改成 `#if NETFRAMEWORK` 或加 `NET10_0` —— 已实测会 CS0266，
   详见 findings.md。
5. **不要**擅自"修好" net461 升级器的 Newtonsoft 缺失问题 —— 用户已明确选择只写文档。
6. **不要**把目录跳过的两条差异当 bug 修：完整路径匹配（「`_skipDirectorys` 高于安装路径」）与
   `GetAllFiles` 仅第一层判定，**都是用户确认的设计**。复审报告会反复把它们列成 P0-5，别跟。
7. **不要**重提 D-3「下载超过 `Content-Length` 要不截断」—— 已判为需求不成立并关闭，
   理由三条见 backlog。若将来服务端确实自己拼 `Content-Length`，再重开。
8. `Dirty` 同名错配是本轮唯一未处理的损坏级问题，分析在 `findings.md` 第 1–9 小节，
   动它之前先读；`Rollback` 失效那条**标注了未实测**，要修先验。
9. 探针做法：仓库根建临时目录 + `ProjectReference` 核心库（`net10.0`，开 `ImplicitUsings`），
   跑完删。`rm -rf` 会因 dotnet 残留句柄报 `Device or resource busy` —— 先
   `dotnet build-server shutdown`，目录空了再 `rmdir`。
