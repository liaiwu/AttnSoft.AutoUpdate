# 交接：调研成熟开源项目如何处理「下载停滞超时」与「net461 取消异常归一」

> 创建：2026-10-18。上一会话把下载层改造**全部做完并实测通过**（见
> [HANDOVER-download-tls-timeout.md](HANDOVER-download-tls-timeout.md)，其第 6 节验收表 1–9 步全 ✅），
> 收尾时用户提出新要求：**把实现过程中偏离原设计的两处，拿去和成熟开源项目对照**。
> 本文档是下一个会话执行该调研的唯一依据。

---

## 0. 用户原话与要达成的东西

> 「关于上面的两处偏离原设计，你搜索下 github，看看成熟设计是怎么处理的。
> 在 GitHub 上找相关开源项目，从更新活跃度、Star 数等方面进行比较，筛选出最前面的开源项目进行参考」

⇒ 任务有两半，**都要做**：
1. **横向筛选**：找出 .NET 生态里做「自动更新 / 文件下载」的开源项目，用 **star 数 + 最近推送时间 +
   是否 archived** 排出梯队，明确「最前面的」是哪几个。
2. **纵向读码**：只针对排在前面的那几个，读它们下载相关的源码，回答第 2 节那两个具体问题。

**交付物**：`docs/active/findings-stall-cancel.md`（新文件），含排序表 + 每个项目的做法 +
最后一节「我们的实现该不该改」。改代码前**必须先问用户**（他全局 CLAUDE.md 明令：
「当用户质疑、询问、问为什么、怎么解决时，只找原因，给出解决方案，不准未经用户许可就改代码」）。

---

## 1. 两处偏离是什么（下一个会话不必重新推导，这些都已实测）

### D1 响应体停滞超时

**问题事实（已实测，非推测）**：`HttpClient.Timeout` 默认 100s，但在
`HttpCompletionOption.ResponseHeadersRead` 下**只计到响应头为止，不覆盖响应体读取**。
探针：`TcpListener` 发 `Content-Length: 1000` + 300 字节后既不续传也不关连接，停滞 **115s**
（故意 >100s 做区分）→ 下载在 **115.0s** 结束，即服务端关连接那一刻，**不是 100s**。
⇒ 对端只要不关连接（半死进程、静默丢包的防火墙），下载永久挂着：不报错、不超时、主程序不启动。

**我们的做法**：
- **net6/8/10**（`AttnSoft.AutoUpdate/Common/Download/HttpClientDownloader.cs:70-82`）：
  每次 `ReadAsync` 前新建一个 `CancellationTokenSource.CreateLinkedTokenSource(ct)` +
  `CancelAfter(stallMs)`，用完即弃。**不**复用单个 CTS 配 `Timer`——CTS 不能 Reset，
  复用会在「数据刚好到达」与「计时器已入队」之间互踩。
- **net461**（`Common/Download/WebClientDownloader.cs:45-57`）：
  `HttpWebRequest.ReadWriteTimeout` **实测不约束 `WebClient` 的异步读**
  （设 8s、服务端停滞 60s → 仍等满 **60.0s**），原设想作废；`WebClient` 又不透出响应流，
  包一层 Stream 得连 `WebResponse` 一起包，代价太大。
  ⇒ 退一步用**进度看门狗**：`Timer` 每次 `DownloadProgressChanged` 重新上弦，到点 `CancelAsync()`；
  **下载一开始就先上一次弦**，否则「连上就一句话不说」的服务端照样挂死。

**要调研的具体问题**：
| # | 问题 |
|---|---|
| Q1 | 成熟 .NET 下载库怎么给「响应体」上超时？是每次 read 挂 CTS，还是 `Stream.ReadTimeout`，还是别的？有没有已成惯例的写法？ |
| Q2 | 它们区分「停滞超时」和「总时长上限」吗？只做一个的话做哪个？为什么？ |
| Q3 | 停滞失败对外抛什么异常类型？`TimeoutException`？`OperationCanceledException`？自定义异常？ |
| Q4 | 有没有项目用「进度看门狗 + Cancel」这种间接办法？还是它们压根不在 net461 上支持取消？ |

### D2 net461 取消异常类型归一

**问题事实（已实测）**：net461 上 `WebClient.CancelAsync()` 撞出来的异常类型**不稳定**——
同一份代码连跑三次，观察到三种：
1. `TaskCanceledException`（`OperationCanceledException` 子类）
2. `WebException` + `Status = RequestCanceled`
3. `WebException` + 消息「在 WebClient 请求期间发生异常」（inner 是 IOException）

⇒ 按 `WebExceptionStatus` 归一**不可靠**。

**我们的做法**（`WebClientDownloader.cs:81-92`）：只要 `ct.IsCancellationRequested` 为真，
出来什么都不认，统一包成 `OperationCanceledException("下载已取消。", ex, ct)`。
理由：net6+ 那边天然抛 `TaskCanceledException`（OCE 子类），不归一的话
跨目标框架写 `catch (OperationCanceledException)` 的消费者在 net461 上时有时无。

**要调研的具体问题**：
| # | 问题 |
|---|---|
| Q5 | 成熟库在 .NET Framework 上支持 `CancellationToken` 吗？怎么把 token 桥接给 `WebClient`/`HttpWebRequest`？ |
| Q6 | 有没有人也遇到「取消异常类型不统一」，怎么处理的？归一？还是文档里写清「可能抛这几种」？ |
| Q7 | 有没有更干净的桥接方式（比如 net461 直接改用 `HttpClient`，彻底绕开 `WebClient`）？代价是什么？ |

---

## 2. 环境已就绪，**不要重复安装**

`gh` CLI 已装好并完成浏览器授权（2026-10-18 本会话做的）：

```
位置:  C:\Users\lawer\.dotnet\tools\gh.exe      ← 已在 PATH 里，直接敲 gh 即可
版本:  gh version 2.102.0 (2026-09-30)
账号:  liaiwu   Token scopes: gist, read:org, repo, workflow
```

- 官方 Windows 便携 zip 里**只有 2 个文件**（`LICENSE` + `bin/gh.exe`，Go 静态编译），
  不是装漏了。用户已把它移到 `.dotnet\tools`，我原先装的 `AppData\Local\Programs\gh` 已删除。
- 我下载的中间产物还在 `C:\Users\lawer\.cache\gh-install\gh.zip`（15MB），用户问过要不要删、
  还没答复。**别擅自删。**
- **GitHub MCP 插件没装**。插件市场里有 `github@claude-plugins-official`
  （连 `https://api.githubcopilot.com/mcp/`，要 `GITHUB_PERSONAL_ACCESS_TOKEN`，且 MCP 工具要重启会话才加载）。
  用户当时在「装 MCP」和「装 gh」之间选了 **gh**。
  ⚠️ 用户全局 `CLAUDE.md` 仍写着「如果访问 github 网站，优先使用 github mcp」——
  我提过要不要改成 `gh`，用户未答复。**别擅自改 CLAUDE.md。**

### 调研用命令速查

```bash
# 横向筛选：star + 最近推送 + 是否 archived
gh search repos "auto update" --language=csharp --sort=stars --limit 20 \
  --json fullName,stargazersCount,pushedAt,archived,openIssuesCount,description

gh search repos updater --language=csharp --sort=stars --limit 20 --json fullName,stargazersCount,pushedAt,archived
gh search repos download --language=csharp --sort=stars --limit 20 --json fullName,stargazersCount,pushedAt,archived

# 单个仓库详情
gh api repos/<owner>/<repo> --jq '{stars:.stargazers_count,pushed:.pushed_at,archived:.archived,issues:.open_issues_count}'

# 纵向读码：直接读公开源码，别开浏览器
gh api "repos/<owner>/<repo>/contents/<path>" --jq '.content' | base64 -d
gh search code "CancelAfter" --repo <owner>/<repo>          # 代码搜索
gh release list -R <owner>/<repo> --limit 5                  # 看是否真的还在发版
```

**注意**：`gh search` 有分页与限流；一次别拉太多字段，`--json` 只挑要的，省上下文。

---

## 3. 候选项目（**star/活跃度全是我的先验，未经测量，必须自己跑命令核实**）

| 项目 | 为什么相关 |
|---|---|
| **GeneralUpdate**（`niansheng666/GeneralUpdate`，owner 可能已变） | ⭐ **最该先看**。本仓库就是它的衍生分支——`AttnSoft.Upgrade/AttnSoft.Upgrade.csproj:29-45` 直接 Link 了它的同名文件，命名空间还留着 `GeneralUpdate.*`。它的下载器怎么写的，对我们最有直接参考价值 |
| **AutoUpdater.NET**（`rndusr/AutoUpdater.NET`） | .NET Framework 自动更新的事实标准之一，同样要面对 net4x 下载 |
| **Squirrel.Windows**（`Squirrel/Squirrel.Windows`） | 老牌，但**可能已 archived/停更**，务必核实 |
| **Velop**（`VelopCC/Velop`） | Squirrel 的现代替代，下载/校验链路完整 |
| **NetSparkle**（`NetSparkle/NetSparkle`） | 跨平台更新框架，有 net framework 目标 |
| **bezzad/Downloader** | 纯下载库，`Timeout` 语义、停滞处理是它的核心卖点，D1 最对口 |
| **App-vNext/Polly** | `TimeoutStrategy` 语义；重点看它文档怎么说「timeout 覆盖不到响应体」这个坑 |
| **Azure/azure-sdk-for-net** | `HttpClientTransport` 的请求/响应超时处理方式，工程化程度高 |
| **minio/minio-dotnet** | 大文件流式下载 + 超时 |

上面只是**起点**。以实测 star 与 `pushedAt` 为准重新排序，把真正「最前面的」挑出来精读；
表里停更或已 archived 的要明确标注，不要拿它当「成熟设计」的依据。

---

## 4. 已知坑（本仓库踩过或已确认的，别重犯）

1. **`#if !HAS_MEL` 不要改成 `#if NETFRAMEWORK`** —— 实测会 CS0266，TFM 常量区分不了项目。
2. **`AttnSoft.Upgrade.csproj` 的 `<Compile Include>` Link 列表**（`:29-45`）：新增被 Link 文件引用的
   文件必须同步加 Link。**本轮改的两个下载器、`UpdateContextExtensions`、`UpdateContext`、
   `DownloadMiddleware` 都不在列表里**，所以没动它。
3. ~~不要顺手加 `ConfigureAwait(false)`~~ **此条已作废（2026-10-18）**。原说法「没有它是事实上的特性，
   WinForms 消费者能直接碰 UI 控件」经查不成立——示例与库自带 UI 都有 `InvokeRequired` 保护。
   现已全库 29 处 `await` 加 `ConfigureAwait(false)`，`StartUpdateAsync` 再包 `Task.Run`，
   事件改线程池触发（破坏性变更）。详见 HANDOVER-download-tls-timeout.md 5.2。
4. **重新生成嵌入 exe 不能漏**：改完核心库若牵动 Link 列表里的文件，必须
   `dotnet publish AttnSoft.Upgrade -c Release -r win-x64 -f net10.0` +
   `dotnet build AttnSoft.Upgrade -c Release -f net461`，覆盖
   `AttnSoft.AutoUpdate/Upgrade/AOT/Upgrade.exe` 与 `Upgrade/Framework/Upgrade.exe`
   （同目录 `Newtonsoft.Json.dll` 不嵌入）。publish 前要
   `export PATH="$PATH:/c/Program Files (x86)/Microsoft Visual Studio/Installer"`（要 vswhere）。
5. **探针目录删不掉**：`rm -rf` 报 `Device or resource busy` → 先 `dotnet build-server shutdown`。
6. **Bash heredoc 写 C# 会被单引号打断**（`'\n'` 这种），用 Write 工具。
7. **自签证书喂 `SslStream` 服务端不能用 `X509KeyStorageFlags.EphemeralKeySet`**，
   Windows SChannel 报 `platform does not support ephemeral keys`；导出 PFX 再用
   `X509CertificateLoader.LoadPkcs12(..., Exportable)` 载入。
8. **net461 探针要直接跑 exe**（`bin/Debug/net461/probe461.exe`），`dotnet run` 对 net461 不可靠。

---

## 5. 本轮已完成的工作（**不要重做**）

改动文件：`HttpClientDownloader.cs`、`WebClientDownloader.cs`、`UpdateContext.cs`、
`UpdateContextExtensions.cs`、`DownloadMiddleware.cs`；文档 `docs/PROJECT_ANALYSIS.md`（3.8 下载层重写
+ 3.3.4）、`docs/LOGGING.md`（新增「传输安全警告」）、`README.md`（v4.0.0 更新日志 + 4.6.1 注意事项）、
`AttnSoft.AutoUpdate.csproj`（`PackageReleaseNotes`）。

实测验收结果（全部通过，细节见 HANDOVER-download-tls-timeout.md 第 6 节）：

| 项 | 结果 |
|---|---|
| 自签 https 四通道 | net10 A3/A4、net461 M0/M1 全部成功，200000 字节 SHA256 一致；对照组裸 `HttpClient` 仍失败 `UntrustedRoot` |
| 过期 + 域名不匹配证书 | net10 B1/B2 成功 |
| 对宿主零侵略 | 组件跑过后同进程裸 `HttpWebRequest` 仍失败；全局 `ServicePointManager.ServerCertificateValidationCallback` 全程 `null` |
| TLS 1.2-only 服务端 | net461 什么都不设即成功（宿主 ≥4.6 默认含 TLS 1.2）⇒ **一行 TLS 协议代码都没写** |
| 停滞超时 | net10 默认 30s → 30.0s 报 `TimeoutException`；配 5000 → 5.1s。net461 配 8000 → 8.0s。半包均清理 |
| 事件双触发 | net461 打 404：`OnDownloadException=1`（改前实测 =2） |
| CancellationToken | 两 TFM 均 3s 取消、报 `OperationCanceledException` 子类、半包清理 |
| 回归 | 核心库 4 TFM Rebuild **135 警告 0 错误**（=基线）；sln **11 警告 0 错误**；两份嵌入 `Upgrade.exe` 已重新生成覆盖，嵌入后哈希与构建产物一致 |

**关键配置项**：`UpdateContext.DownloadStallTimeoutMs`（默认 30000，`0` = 关闭）
+ `FileDownloader.DownloadStallTimeoutMs`，由 `DownloadMiddleware.cs:30` 从 context 复制。
消费者从不构造 `FileDownloader`（中间件内部 new），所以配置项**必须**挂在 `UpdateContext` 上才设得了。

**用户已定的三项**（2026-10-18）：① 客户宿主都 ≥4.6 / 现代 .NET ⇒ 不写 TLS 协议代码；
② 停滞超时 30s + `DownloadStallTimeoutMs`，不做总时长上限；③ 事件语义按方案 A 修。

---

## 6. 还挂着的事

1. ~~**本档的调研任务**（第 0 节）—— 下一个会话的主活。~~ **已完成 2026-10-18**，
   结论见 [findings-stall-cancel.md](findings-stall-cancel.md)。其中「该不该改」列了 A–E 五个选项，
   **尚未向用户确认选哪个**，代码除默认值 20s 外未动。
2. **探针目录：用户 2026-10-18 明确指示「不要删，保留以后测试」，但「不需要进版本库」**。
   ⇒ 留在磁盘、提交时**不要** `git add`（建议写进 `.gitignore`）。**别再按旧说法删掉它们。**
   `_probe/`（net10.0）与 `_probe461/`（net461）在仓库根，**不在 `.sln` 里**，
   所以 `dotnet build AttnSoft.AutoUpdate.sln` 不会带上。复用命令见
   HANDOVER-download-tls-timeout.md 第 8 节。
   本轮已给两者各加一个哨兵：`DownloadStallTimeoutMs` 传 `-1` 即不赋值，用来验**类型默认值**。
3. **git commit**：仓库至今**零提交**。改动文件 24+、两份二进制 exe，外加未跟踪的
   `docs/`、`Test/`、`WinFormUpdate/`、`ConsoleUpdate/`、`示例演示/`、`CLAUDE.md`、`NuGet.Config`、
   `.full-review/`、`imgs/` 等。**提交前要先和用户一起定哪些未跟踪目录该进版本库**，
   以及 `.full-review/`、`_probe*/` 这类该不该进。
4. **≤4.5.2 宿主的 https 下载**：本轮按「客户宿主都 ≥4.6」决定不处理，README 已写明限制与自助出路。
   若将来真有此类客户报障，唯一出路是全局 `ServicePointManager.SecurityProtocol`（污染宿主），
   **必须重新问用户**。
5. **包/清单签名**：真正的信任根，仍未做。证书校验放开后更**不能**把它说成已解决。
6. 挂账的技术债见 HANDOVER-download-tls-timeout.md 第 9 节
   （`Dirty:98-99` 同名错配、`Rollback:213` 未剥 `.patch`、空 `Hash` 即拒、删除清单哈希大小写等）。

---

## 7. 与用户协作的注意事项

- 全局 CLAUDE.md：**质疑/询问/问为什么/问怎么解决时只找原因给方案，未经批准不准改代码**；
  修改文件前确认目标在 CWD 之下；实事求是不准说谎。
- 他的决策风格（长期记忆 `user_decision_style.md`）：按**实际部署约束**权衡安全，
  要「代价和出路」，不要说教。讲安全时说「挡不住谁 / 会挡住谁」，别摆需要懂 PKI 才能选的选项。
- 他不懂 TLS/证书细节，但**工程判断力很强**——本轮他两次在我给出复杂方案后一句话把范围砍到最小
  （「我就是想从 https 能正常下载到文件即可」）。别过度设计。
- 编译：核心库是 SDK 风格，`dotnet build` 可用（基线 135 警告 0 错误）；
  本地 NuGet 包路径 `D:\Program Files\.nuget\packages\`。
- 用 PowerShell 前先加载 `powershell-expert` skill；联网按 CLAUDE.md 走 `web-access` skill
  （但**读 GitHub 用已装好的 `gh` 更省事**，见第 2 节）。
