# 进度日志：4.0.0 日志重构

## 会话：2026-10-17

### 审查（Phase 1）
- 审查 v4.0.0 全部未提交改动，产出 7 个问题（1 日志初始化中断安装、2 AutoFlush 副作用、
  3 Category 丢失、4 README 示例缺陷、5 无轮转、6 发布说明失真、7 嵌入 exe 陈旧）
- 全程未使用子代理（用户要求）

### 修复（Phase 2/4）
- 创建/修改的文件：
  - `AttnSoft.AutoUpdate/Log/MelShim.cs` — 新建，`#if !HAS_MEL` 下的 LogLevel/EventId/ILogger
  - `AttnSoft.AutoUpdate/Log/UpdateLog.cs` — 改用 `ILogger`/`LogLevel`，惰性 sink，`None` 静默
  - `AttnSoft.AutoUpdate/Log/TraceUpdateLogger.cs` — 实现 `ILogger` 三成员
  - `AttnSoft.AutoUpdate/Log/FileUpdateLogger.cs` — 同上
  - `AttnSoft.AutoUpdate/Log/UpdateLogExtensions.cs` — 新建（替代 MelUpdateLogger.cs），
    `UseMicrosoftLogging` 退化为直接赋值
  - `AttnSoft.AutoUpdate/Log/IUpdateLogger.cs` — **删除**
  - `AttnSoft.AutoUpdate/Log/MelUpdateLogger.cs` — **删除**
  - `AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj` — `HAS_MEL` 常量 + `PackageReleaseNotes`
  - `AttnSoft.Upgrade/AttnSoft.Upgrade.csproj` — `net461;net10.0` 双目标、`PublishAot` 条件化、
    Link 列表 `IUpdateLogger.cs` → `MelShim.cs`
  - `AttnSoft.Upgrade/Program.cs` — 日志初始化拆出 try、回退 TEMP、单文件 `upgrade.log`、`LogLevel.Debug`
  - `README.md` — 日志节缩为入口、发布说明三条修正、`### WinAppClient运行示例` 归位到快速开始、
    新增 net461 Newtonsoft 注意事项
  - `docs/LOGGING.md` — 新建
  - `CLAUDE.md` — 「重要文档」加一行指向 `docs/LOGGING.md`

### 文档（Phase 3）
- `docs/LOGGING.md` 章节：默认行为 / 类型来源与撞名边界 / 五种拦截方案 / 区分来源 /
  Upgrade.exe 日志 / Newtonsoft 症状 / 3.x 迁移

## 验证结果
| 验证项 | 命令/方式 | 预期 | 实际 | 状态 |
|--------|-----------|------|------|------|
| 核心库 4 TFM 全量重建 | `dotnet build AttnSoft.AutoUpdate -t:Rebuild` | 0 错误，≤223 警告 | 223 警告 0 错误 | ✅ |
| Upgrade 双目标 | `dotnet build AttnSoft.Upgrade -t:Rebuild` | 0 错误，≤136 警告 | 136 警告 0 错误 | ✅ |
| 整个解决方案 | `dotnet build AttnSoft.AutoUpdate.sln` | 0 错误 | 0 错误 | ✅ |
| AOT trim 阶段 | `dotnet publish -c Release -r win-x64` 后筛 IL/AOT 警告 | 无日志相关警告 | 无（仅既有 DefaultJsonConvert IL2026/IL3050） | ✅ |
| AOT 仍只对 net10.0 生效 | `publish -f net10.0` | 走到 native link | 走到 link.rsp，仅卡 vswhere | ✅ |
| net461 不被 AOT 污染 | `publish -f net461` | 无 native/ILLink 步骤 | 干净产出 exe | ✅ |
| 日志初始化失败不中断安装 | 安装目录放同名 `upgrade_logs` 文件后运行 exe | 回退 TEMP 且带原因 | `{TEMP}\upgrade_logs\upgrade.log` 含 Warning + 完整 IOException | ✅ |
| 单文件追加 | 连跑两次 exe | 同一 `upgrade.log`，2 次 starting | 10 行、`starting to install` ×2 | ✅ |
| net461 版升级器日志 | 同上，用 net461 产物 | 行为一致 | 回退/追加/`[Upgrade]` 全对 | ✅ |
| 自带 Sink 不改宿主 AutoFlush | file-based app 检查 `Trace.AutoFlush` | 全程 False | False | ✅ |
| 默认 sink 才设 AutoFlush | 同上 | True | True | ✅ |
| `Category` 作 MEL category | `AddFilter("MyApp", Warning)` | `warn: MyApp[0]`，Information 被拦 | 完全符合 | ✅ |
| 不设 Category 回落 | 同上 | `AttnSoft.AutoUpdate` | 符合 | ✅ |
| 文档示例可运行 | file-based app 跑 LOGGING.md 全部示例 | 编译并输出正确 | 全部通过，`LogLevel.None` 确实静默 | ✅ |
| net461 缺 Newtonsoft | 单独运行 net461 exe（不带 dll） | 复现失败 | `TypeInitializationException` → `FileNotFoundException` | ✅（确认为既有 bug） |
| 无旧 API 残留 | grep `UpdateLogLevel\|IUpdateLogger` | 零（`.full-review/` 除外） | 零 | ✅ |
| 嵌入 exe 已更新 | `ls -la Upgrade/AOT/` | 新产物 | ~~仍是 7 月 29 日~~ → 见下方 Phase 5 | ✅ |

## 会话：2026-10-17（续）— Phase 5 收口

### 阻塞的真实原因
上次判定「需用户在 VS 开发者命令提示符中执行」是**误判**。`vswhere.exe` 一直装在固定位置
`C:\Program Files (x86)\Microsoft Visual Studio\Installer\`，只是不在 PATH 里。把它加进 PATH 后
`dotnet publish` 在普通 Git Bash 里直接成功，native link 全程无错。

工具链实测齐备：VS 18 Enterprise 在 `D:\Program Files\Microsoft Visual Studio\18\Enterprise`，
MSVC 14.51.36231（含 `bin/Hostx64/x64/link.exe`），Windows SDK 10.0.26100.0。

### 产物与覆盖
| 目标 | 命令 | 产物 | 覆盖到 | 体积变化 |
|------|------|------|--------|----------|
| net10.0 AOT | `dotnet publish -c Release -r win-x64 -f net10.0` | `bin/Release/net10.0/win-x64/publish/Upgrade.exe` | `Upgrade/AOT/Upgrade.exe` | 2665984 → 3108864 |
| net461 | `dotnet build -c Release -f net461` | `bin/Release/net461/Upgrade.exe` | `Upgrade/Framework/Upgrade.exe` | 68608 → 71168 |

Framework 版覆盖经用户确认。同目录的 `Newtonsoft.Json.dll` 不嵌入（保持既有释放策略）。

### 本轮新增验证
| 验证项 | 方式 | 实际 | 状态 |
|--------|------|------|------|
| AOT publish 成功 | 加 vswhere 到 PATH 后 publish | exit 0，走到 native code 生成 | ✅ |
| AOT 无日志相关警告 | 筛 publish 日志的 IL/AOT 警告 | 仅既有 `DefaultJsonConvert` IL2026/IL3050 | ✅ |
| AOT 新 exe 日志行为 | 隔离空目录无参运行 | `[Upgrade]` + 时间戳 + 完整堆栈，写 `upgrade_logs\upgrade.log` | ✅ |
| AOT 新 exe TEMP 回退 | 安装目录放同名 `upgrade_logs` 文件 | 回退成功，Warning 带完整 IOException，安装未中断 | ✅ |
| net461 Release 日志 | 同上（不带 Newtonsoft.dll） | Release 下日志正常 —— 旧产物正是 `#if DEBUG` 零日志那版 | ✅ |
| 覆盖后核心库基线 | `dotnet build AttnSoft.AutoUpdate -t:Rebuild` | 223 警告 0 错误，基线未变 | ✅ |
| 整个解决方案 | `dotnet build AttnSoft.AutoUpdate.sln` | 0 错误 | ✅ |
| 新 exe 确实嵌入 dll | 在产物 dll 中搜 UTF-16 `upgrade_logs` | net10.0 与 net461 两个 dll 均命中，体积吻合 | ✅ |

## 会话：2026-10-18 — 代码审查 P0 逐条处理

### 前置发现：`#if WINDOWS` 为何从不生效（实测，非推断）
`Microsoft.NET.Sdk.BeforeCommon.targets:211-215` 的 `GenerateTargetPlatformDefineConstants` 要求
四个条件同时成立，本项目四个目标各卡在不同条件上：

| 目标 | 卡住的条件 |
|------|-----------|
| `net461` | `TargetFrameworkIdentifier == '.NETCoreApp'` —— .NET Framework 永远不满足，加 `-windows` 后缀也没用 |
| `net6.0/8.0/10.0` | `TargetPlatformIdentifier != ''` —— 不带 `-windows` 后缀则为空 |

用 `#error` 探针实测确认：`WINDOWS` 在 net461 与 net10.0 上都不定义。

### P0-7 删除 `runas` 死分支
`StartUpgradMiddleware.cs` 删掉 `#if WINDOWS` 整块（`UseShellExecute = true`、`Verb = "runas"`、
`WindowStyle = Hidden`）。这些行从未编译，删除是**零行为变更**——`processStartInfo` 保持
`UseShellExecute = false` + `CreateNoWindow = true`，与删除前实际编译结果一致。
用户判断依据：死块至今无人提 issue，说明真不需要。

### P0-4 `FileTree` BST → `RelativePath` 字典
机制比审查报告更明确：`FileNode.Add` 按 `Id` 比较，而 `Id` 来自 `Interlocked.Increment` 自增，
插入顺序严格递增 → `node.Id < Id` 恒为 false → **永远只往 Right 挂**，退化成一条纯右链，
树高 = 文件数。这同时解释了栈溢出阈值与位置锁步比对的假阳性。

| 文件 | 改动 |
|------|------|
| `StorageManager.Compare` | 左目录建 `Dictionary<string,FileNode>(Ordinal)`，遍历右目录按 `RelativePath` 判定；不再建树 |
| `FileTree.cs` | **整文件删除** |
| `AttnSoft.Upgrade.csproj` | 移除 `FileTree.cs` 的 `<Compile Include>` Link（否则 Link 指向不存在的文件） |
| `FileNode.cs` | 删 `Left/Right/LeftType/RightType` 与 `Add/InfixOrder/Search/SearchParent`；保留 `Id`（`generalupdate_delete_files.json` 的契约字段）与 `Equals` |

`StorageManager.Except` 早就用 `RelativePath` 做字典键，是身份键选择的现成佐证。

### 本轮验证
| 验证项 | 实际 | 状态 |
|--------|------|------|
| 核心库 4 TFM Rebuild | 135 警告 0 错误（基线 223；删掉的 BST 成员本身就是 CS8618 来源） | ✅ |
| Upgrade Rebuild | 92 警告 0 错误（基线 136） | ✅ |
| 整个解决方案 Rebuild | 0 错误，无 FileTree 残留引用 | ✅ |
| 1500 文件集插入 1 个 | `Different=1`（旧实现实测 1506） | ✅ |
| 完全相同的两个目录 | `Different=0`（旧实现实测 1） | ✅ |
| 改 1 个文件内容 | `Different=1` | ✅ |
| `x86/a.dll` 改、`x64/a.dll` 未动 | `Different=1`，命中 `x86/a.dll` | ✅ |
| 仅左目录有的文件 | `Different=0`，`Except` 返回 1 | ✅ |
| 12000 文件不崩 | `Different=0`，进程存活（旧实现约 9500 处 StackOverflow 不可捕获） | ✅ |

验证用临时控制台程序（`ProjectReference` 核心库），跑完即删。测试项目仍在 plan.md 的 Out 范围。

### P0-3 Zip Slip（`ZipCompressionStrategy.Decompress`）
`destRoot = Path.GetFullPath(directoryInfo.FullName).TrimEnd(sep)`，逐条
`Path.GetFullPath(Path.Combine(destRoot, entryFilePath))` + `StartsWith(destRoot + sep, Ordinal)` 断言。
断言**必须带尾分隔符**，否则 `dest_evil` 会被当成 `dest` 之内——已写成独立测试用例。
绝对路径条目靠 `Path.Combine` 丢弃第一参再由断言拒绝。`Decompress` 加
`catch (InvalidDataException) { throw; }`，让恶意拒绝不被外层 catch 包成通用 Exception，
消费者才能把「包是恶意的」和「包损坏」区分开。

**顺带修掉一个坏 Regex**：`pattern = $"^{dirSeparatorChar}*"` 求值为 `^\*`，在正则里是
「行首的字面星号」，**从未去掉过前导分隔符**。旧代码靠字符串拼接把多余的 `/` 吸收掉才没暴露；
改用 `Path.Combine` 后第二参以 `\` 开头会丢弃 destRoot，前导斜杠条目立刻被误拒——
是测试里「正常包必须照常解压」这一条抓出来的回归。改为
`TrimStart(Path.DirectorySeparatorChar)`，并删掉孤儿 `using System.Text.RegularExpressions`。

教训：安全修复会改变路径构造语义，所以回归测试必须包含**原本能工作的边界**，
不能只测恶意输入。

验证 12 项全通过：`../../` 逃逸被拒且文件不落盘、异常类型保持 `InvalidDataException`、
正常包（含深层子目录）照常解压、绝对路径条目被拒、`dest_evil` 前缀陷阱被拒、
前导斜杠条目恢复正常。核心库 135 警告 0 错误，解决方案 0 错误。

### P0-1 TLS：补上「打警告」那一半
2026-10-17 定的方向是「默认不严格 + 打警告」，当时只定了方向就转去做日志重构，警告一直没落地。
现在用重构后的 `UpdateLog` 补上：`UpdateContextExtensions.WarnIfInsecureTransport`，
`GetVersionInfoFromOss` 与 `GetVersionInfoFroWebApi` 各在方法首行调用，放在 `#if` 之外，
net461 的 `WebClient` 分支同样覆盖。`=> true` 本身按用户决定保留未动。

**警告挂在 URL scheme 上，不是回调里**——回调只在 TLS 握手时触发，`http://` 下永不执行，
挂在那里等于永远不响。http 与 https 给不同措辞：https 下的问题是证书可被伪造，不是明文。

实测 4 项全过：http 出警告、https 出另一条、WebApi 通道出、空地址不出（避免空洞消息）。

测试程序自身有个值得记的 bug：拿 `FileInfo.Length`（**字节**）当 `Substring` 的**字符**索引，
中文 UTF-8 每字符 3 字节，偏移直接算飞，一度误判「警告没打出来」。按行 diff 才对。

### 下载路径改进（D-1 / D-2 / D-4 / 缓冲区）

**D-1 下载失败被吞 → 管道继续**，是这几条里最危险的。两个下载器都是
`catch { OnDownloadException?.Invoke(ex); }` 不 rethrow，`DownloadMiddleware` 于是无条件
`await next(context)`。危险点不是「报错难看」：`Hash` 为空时（P0-2 现状）
`ZipCompressionStrategy.Decompress` 对不存在的文件是 `if (!fileInfo.Exists) return;`——
**静默返回不抛**，于是半个升级包会被当成有效内容一路解压、安装下去。

改法：两个下载器 catch 里 `throw`（事件照发）；`totalBytes == -1` 那条 `return` 改成
`throw new InvalidDataException`——它不在 catch 里，光改 catch 不够；`DownloadMiddleware`
包 try/catch，失败走 `OnUpdateException` 并 `return`，不进 `next`。
`FileDownloader` 是 public 类，「永不抛」的行为变更已获用户确认。

**D-2 `Path.GetFileName(url)` 遇 query 直接炸**（实测）：`pkg.zip?t=123` 得到带 `?` 的文件名
→ IOException；OSS/SAS 签名 URL 同样中招；`http://host/` 得到空名 → UnauthorizedAccessException
（拼出来是目录本身）。改用 `Uri.AbsolutePath` + `UnescapeDataString`，空名或残留非法字符
兜底为 `update_package.zip`。这两个 bug 叠加时 IOException 被 D-1 吞掉，用户只看到
「未找到升级包文件」——所以必须一起修。

**D-4** 失败后删除部分文件（`TryDeletePartial`，两个 TFM 各一份，匹配既有双实现风格）。
**缓冲区** 10 KB → 64 KB（`BufferSize` 常量，读缓冲与 FileStream 共用）。

实测 14 项全过（TcpListener 手工构造响应）：正常下载进 next 且 200000 字节完整、404 不进 next、
带 query 的 URL 解析出 `pkg.zip`、chunked 无长度报 `InvalidDataException`、
声明 1000 只发 300 的半包被清理且不进 next。
net461 的 `WebClient` 版只验证了编译，逻辑与 HttpClient 版对称。

测试脚手架自身栽过两个坑：HTTP 响应漏了 header 与 body 之间的空行；
以及 TLS 那次记过的「字节数当字符索引」。

### 正式文档同步（`docs/PROJECT_ANALYSIS.md`）
本轮改动让这份「开发前必读」的文档出现多处与代码不符，已逐处修正：

| 位置 | 原状态 | 处理 |
|------|--------|------|
| `FileNode` / `FileTree` 小节 | 仍描述二叉树与 `Compare(node, node0, …)` | 删 `FileTree` 小节，`FileNode` 去掉 `Left`/`Right`，加 v4.0.0 变更说明（右链退化 + 位置比对） |
| 3.10 日志系统 | **整节还在写 `LoggerFactory` / `TimestampWriter` / 重定向 `Console.Out`** | 重写为 `UpdateLog` 门面 + 四个日志文件，指向 `LOGGING.md` |
| 关键代码索引表 | `日志重定向 → Log/LoggerFactory.cs:34` | 改为 `UpdateLog` 门面，并补一行 Zip Slip 防护 |
| 特性列表「安全加固」 | 把 `runas` 提权当**特性宣传** | 删掉；`.exe` 后缀的归因从 `#if WINDOWS` 改为 `OperatingSystem.IsWindows()` |
| `StartUpgradMiddleware` 细节 | 描述 `Verb = "runas"` + `WindowStyle = Hidden` | 改为实际配置，加「从未编译、已删除」说明 |
| 13.1 变更摘要两条 | 陈述 runas 与 `#if WINDOWS` 为既有能力 | 划掉并注明从未生效、v4.0.0 已删（保留条目本身，历史变更不该抹掉） |
| 下载层 / `DownloadMiddleware` / `ZipCompressionStrategy` | 10KB 缓冲、无失败处理描述 | 更新行号 + 64KB + 失败 rethrow + Zip Slip 断言 |

**上一轮日志重构漏了这份文档**：当时只写了 `LOGGING.md` 和 README，`PROJECT_ANALYSIS.md`
的 3.10 节整节没动，于是它花了十几行描述两个已被删除的类。

历史 changelog（如「新增 `LoggerFactory` / `TimestampWriter`」）保持原样——那是当时确实发生的事。

## 会话：2026-10-18（续）— Phase 7 深度审计（**本轮零代码改动**）

用户要求逐条先给方案、同意后再改。整轮只读代码 + 跑探针 + 写文档，**未动一行源码**。

### 目录跳过口径审计
临时探针（`ProjectReference` 核心库，三棵构造目录，跑完已删）实测三条路径的真实计数：

| 场景（磁盘各 3 文件） | `Compare`/`ReadFileNode` | `GetAllFiles` | `Backup`/`CopyDirectory` |
|---|---|---|---|
| A 安装路径含 `app-` | 1 | 1 | **3** |
| B `upgrade_logs` 在第二层 | 2 | **3** | 2 |
| C `upgrade_logs` 在第一层（对照） | 2 | 2 | 2 ✅ |

枚举出六个消费点。**两条差异经用户裁定均为设计**：完整路径匹配（「`_skipDirectorys` 高于
安装路径」）、`GetAllFiles` 仅第一层（设计原意）。承重事实：备份目录建在 appPath **里面**
（`BackupMiddleware.cs:18`），`app-` 不命中就把备份拷进自己直到 MAX_PATH。
`Restore` 无调用方；`DirtyUnknow:182` 实测行为正确。

### 删除清单机制研究
`Clean` **全仓无调用方**、README 零提及 —— 是留给打包侧自调的 public API，没有开关。
`HandleDeleteList` **只认 Hash 不认路径**，JSON 里 `RelativePath`/`Name`/`FullName`/`Path`/`Id`
匹配时一个都不读。四条实际约束记在 findings.md，其中一条是新发现候选问题
（哈希比对 `SequenceEqual` 大小写敏感，与 `HashCheckMiddleware:34`、`FileNode.Equals` 的
`OrdinalIgnoreCase` 不一致 → 大写十六进制的清单静默删不掉任何东西）。

### `Dirty:98-99` 同名错配深度分析
读完 `BinaryHandler`（BSDIFF40 移植）后确认是**损坏级**：补丁头无基线校验，
x86/x64 同尺寸下错配**不抛异常**，`:375-377` 删原文件顶上垃圾产物，
随后 `UpgradApp.cs:81` 把备份删掉 —— 报告「升级成功」，下次启动才崩。
连带查出 `Rollback:213` 未剥 `.patch` 后缀，**回滚在任何失败场景下都是空操作**（标注未实测）。
用户裁定「在适当时候大修」，已写入 plan.md 的 `upgrade-reliability-overhaul`。

### D-3 从「打警告」查到「需求不成立」
`TcpListener` 手工构造响应实测：声明 10 实发 300 → 落盘恰好 10 且不抛异常（close 与
keep-alive 一致）；短读由 `HttpIOException` + D-1 rethrow + `TryDeletePartial` 覆盖。
先按用户「不截断」的决策评估了换传输层的三条出路，被用户一句
「两种下载方式到底存在什么问题」问回原地 —— 静态服务器不会报小、超出的字节不属于该资源、
截断包被 `ZipArchive` 拦住。**判为需求不成立并关闭。**

### 三次自我错判，全部实测推翻后撤回
| 错判 | 实测结论 |
|------|---------|
| `DirtyUnknow:182` 传扩展名给 `IsBlacklisted` 是 bug | `Path.GetExtension(".patch")` 返回 `".patch"` 而非空串，行为正确 |
| 「配错 `Content-Length` 会静默产出截断包」 | 下载这一步静默，但 `new ZipArchive` 必抛，整条管道不静默 |
| P0-5 应改成按目录名匹配 | 用户两次纠正：完整路径匹配与仅第一层都是设计 |

教训：**给方案前先问「这场景在真实部署里怎么发生、下游拦不拦得住」**。

### 本轮文档改动
`plan.md`：D-3 关闭、P0-5 与 `GetAllFiles` 两条裁定入「已做决策」、新增
`upgrade-reliability-overhaul` 与两条新挂账、Phase 6 收口 + 新增 Phase 7、
「当前阶段」重写、错误表补两行、交接补 4 条。
`findings.md`：新增目录跳过审计、删除清单机制、`Dirty` 深度分析（9 小节）、
`Content-Length` 实测四节，并撤回两处过头表述。

## 未验证 / 待办
- **git commit** —— 24 个改动文件 + 两份二进制 exe，至今零提交（需用户同意）
- `PROJECT_ANALYSIS.md` 的行号只校准了改过的文件；其余文件的行号引用未全面复核
- P0-4 的 API 破坏需写进 4.0.0 发布说明：`FileTree` 类消失、`FileNode` 少 6 个 public 成员
- **待用户点头**：P0-2 空 `Hash`（破坏性）、P0-6 `HandleDeleteList` 重复算哈希（纯性能）、
  `delete-hash-case` 删除清单哈希大小写（新发现）
- **挂账**：`upgrade-reliability-overhaul`（用户裁定「适当时候」）、
  `skipdir-backup-leaf`（实测无危害，倾向不动）
- `Rollback` 未剥 `.patch` 导致回滚整体失效 —— **读代码得出，未实测**，大修动手前必须先验
- net461 的 `WebClient` 下载路径只验证了编译，未做与 `HttpClient` 对称的响应实测

---

## 2026-10-18（会话 2）下载层改造完成

**已完成并实测**：https 四通道不再校验服务器证书（含自签/过期/域名不匹配）；停滞超时
`DownloadStallTimeoutMs`（默认 30s，0=关闭）；net461 `OnDownloadException` 双触发修为恰好一次；
`DownloadFileAsync` 增加可选 `CancellationToken`。回归 135 警告 0 错误（=基线），sln 0 错误，
两份嵌入 `Upgrade.exe` 已重新生成覆盖。

**实测推翻原设计两处**：
1. `HttpWebRequest` / `ServicePoint` 在 net461 **没有** `SecurityProtocol` 实例属性（原设计 3.3.1 整块作废）；
   用户确认客户宿主都 ≥4.6，默认已含 TLS 1.2 ⇒ 一行 TLS 协议代码未写。
2. `HttpWebRequest.ReadWriteTimeout` **不约束** `WebClient` 的异步读（设 8s、停滞 60s 仍等满 60.0s）
   ⇒ net461 改用进度看门狗 `Timer` → `CancelAsync()`。

**环境变更**：装了 `gh` CLI 2.102.0（便携 zip，用户移至 `~/.dotnet/tools`，已浏览器授权，
账号 `liaiwu`）。GitHub MCP 插件未装。

**未完成**：调研成熟开源项目如何处理上述两处 → 见
[HANDOVER-stall-cancel-research.md](HANDOVER-stall-cancel-research.md)；
探针 `_probe/`、`_probe461/` 未删；git 仍零提交。
