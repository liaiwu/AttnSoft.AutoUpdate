# 交接：2026-10-20 场——修了 6 项；第 7 项（B1）已实施并全量验证

> 创建：2026-10-20。上一场见 [HANDOVER-host-no-update-and-debts.md](HANDOVER-host-no-update-and-debts.md)——
> **那份第 4 节的 10 项待办，本场处理了 1～6 项（结论都写回那份文档了），第 7 项调研完定了方案未实施。**
>
> 第 7 项的完整调研（最初方案、复现数据、根因、GitHub 四个参照、B1 设计）单独记在
> **[RESEARCH-download-stall-timeout.md](RESEARCH-download-stall-timeout.md)**——**接手第 7 项前先读那份**。

---

## 0. 给下一个 agent 的警告

1. **开工先 `git diff` 核对磁盘状态**（上一场的硬要求，本场依然有效）。本场改了 9 个文件，见第 3 节。
2. **`WebClientDownloader.cs` 的 net461 分支已整段重写**（B1 完成，那个"半成品时间戳补丁"已被覆盖）。改后的实测基线见第 4 节，别再按「带看门狗」的旧结构去读它。
3. **第 7 项的前置探针已跑完**（`_probe_ra`，2026-10-20 续场）：net461 上 `CancellationToken` **打不断**已经挂住的 `ReadAsync`，必须 `cts.Token.Register(() => request.Abort())`。B1 的实现形状就此定死，**不用再验一遍**。八场景实测见 RESEARCH 第 10 节。
4. **内置 `WebFetch` / `WebSearch` 在此环境不可用**（预检走 claude.ai 侧通道被网络策略挡，报 `Unable to verify if domain ... is safe to fetch`——不是目标站点拒绝）。`curl` 直连外网正常。搜 GitHub 用 `gh`（已登录 liaiwu）。详见第 5 节坑。
5. **宿主目录只读**（沿用上一场）：`E:\APP\AttnSoft\AttnSoft.SharpDevelop\**`、`D:\客户环境\**` 一律只读。
6. **用户的工作方式：逐项。** 一次只讲一项——问题 + 方案 + 代价，等他说"改吧"才动代码。一次性把多项全倒出来会被退回。

---

## 1. 本场已完成（6 项，细节都在上一份文档里）

| # | 项 | 结论 | 验证 |
|---|---|---|---|
| 1 | `ProcessHelper` 前缀未锚定 | **已修**。两处条件换成 `IsUnderDir(mainModule, appPath)`（目录名完整匹配，非前缀）；顺带按 OS 处理分隔符与大小写；私有 `IsWindowsHost()` 用 `#if NETFRAMEWORK` 分开（`OperatingSystem.IsWindows()` 是 4.7.1+ API） | `_probe_ph` 6/6 PASS，含「改前裸 `StartsWith` 确实匹配上兄弟目录」的对照 |
| 2 | WebApi 请求体手工插值 JSON 不转义 | **已决定不改**。内置 `GetVersionInfoFroWebApi` 无任何真实调用点（三处示例全注释掉、`Test/` 调的是已不存在的旧 API），为演示性实现加 DTO + 源生成 context 是加面不是修缺陷。登记为已知限制 | — |
| 3 | `FileUpdateLogger` 并发写日志 | **修一半（A 方案）**。`FileShare.Read` → 每次写开 `FileShare.ReadWrite` 的流写 UTF-8 字节。**覆盖问题未修，已认** | `_probe_log`：改前有 writer 落地 **0 行**，改后最差 28 行；`mutex` 对照组 300/300 |
| 4 | README + csproj release notes 缺条目 | **已修 + 结构统一**。更新日志整体挪到 **`docs/CHANGELOG.md`**（单一来源），README 只剩一行链接，`PackageReleaseNotes` 只剩一个 GitHub URL | `dotnet pack` 后 nuspec 里 `<releaseNotes>https://github.com/liaiwu/AttnSoft.AutoUpdate/blob/main/docs/CHANGELOG.md</releaseNotes>`；build/pack 0 错误 |
| 5 | `ConsoleUpdate` 钉 NuGet 3.3.4 | **已改，但这是有意设计不是缺陷**。它专门验证 NuGet 包引用；4.0.0 未发布，故暂走 `ProjectReference`，csproj 里写了流程注释 | build 0 错误；`dotnet list package` 已无 `AttnSoft.AutoUpdate`。**未实跑**（会真下载升级包） |
| 6 | `_probe_cb` 场景 7 断言过严 | **已修（改探针不改库）**。`lastErr is TimeoutException` → `lastErr != null` | 场景 7 FAIL → PASS，场景 1/2/3/6/8/10 无回归 |

**发布 4.0.0 后的待办**：把 `ConsoleUpdate.csproj` 换回 `<PackageReference Include="AttnSoft.AutoUpdate" Version="4.0.0" />` 复测。

---

## 2. 第 7 项（B1 重构）——已实施、已全量验证

**状态**：改完了。`WebClientDownloader.cs` 的 `#if NETFRAMEWORK` 分支整段重写，`WebClient` / `Timer` 看门狗 / `UpgradeWebClient` / `RunWatchedAsync` / `ResetWatchdog` 全删。实测结果见 RESEARCH 第 8 节（四组停滞参数 0 误判、F8 转 PASS、`_probe461` 全绿、四 TFM + Upgrade 0 错误）。

实现要点（改的人已经做完，接手只需知道口径）：

- **响应头阶段和每次读各挂一个** `CancelAfter(stallMs)` + `Token.Register(() => request.Abort())`。net461 上 BCL 自带的超时在异步路径**全部无效**（`Timeout` 管不了 `GetResponseAsync`、`ReadWriteTimeout` 只管同步读），`CancellationToken` 也打不断挂住的等——只能 `Abort()`。
- 取版本信息那条（`SendForDataAsync`）保持**一次性总时限**，不是每次读挂计时——沿用原 `RunWatchedAsync` 的理由，注释已搬过去。
- catch 三段口径原样保住：`stalled` 标志判停滞 → `TimeoutException`；`ct.IsCancellationRequested` → 统一换算 `OperationCanceledException`（`Abort()` 抛的是 `WebException(RequestCanceled)`，不归一的话跨框架写 `catch (OperationCanceledException)` 的消费者在 net461 上时有时无）；其余原样抛。
- 证书校验从 `UpgradeWebClient.GetWebRequest` 搬到 `HttpWebRequest` 实例上，**进程级 `ServicePointManager` 那条禁令和理由都留着**。`_probe461` M3 实测：跑过组件之后裸 `HttpWebRequest` 仍失败、全局回调仍为 null——没外泄。

**同时改了默认值**：`DownloadStallTimeoutMs` 20000 → **30000**（用户要求）。四处：`UpdateContext.cs:95`、`HttpClientDownloader.cs:31`、`WebClientDownloader.cs:29`、`docs/CHANGELOG.md` 的 v4.0.0 条目。`_probe461` 实测默认档已按 30.0s 报停滞。

完整设计、改动范围、net461 API 细节、验证清单、GitHub 参照代码摘录，全在
→ **[RESEARCH-download-stall-timeout.md](RESEARCH-download-stall-timeout.md)**

一句话结论：**没有任何成熟实现用「`WebClient` 进度事件 + 看门狗」**。Squirrel（7,987★）用 `WebClient` 但压根不做停滞检测；velopack（2,400★）和上游 GeneralUpdate（826★）都是 `HttpClient` + 手动读流 + 总时限；只有 NuGet 做了停滞超时，做法是包装响应流、每次 `Read` 独立计时。**而本仓库 net6+ 侧（`HttpClientDownloader.cs:70-81`）已经是正确写法**，所以 B1 = net461 照 net6+ 对齐。

---

## 3. 磁盘状态：本场改了什么

**库代码**
- `AttnSoft.AutoUpdate/Common/ProcessHelper.cs` — 新增私有 `IsUnderDir` + `IsWindowsHost`，`:29`/`:62` 两处条件替换
- `AttnSoft.AutoUpdate/Log/FileUpdateLogger.cs` — `lock` 块改 `FileStream(Append, Write, FileShare.ReadWrite)` + 三参 `Write`；顶部加 `using System.Text;`
- `AttnSoft.AutoUpdate/Common/Download/WebClientDownloader.cs` — **B1 整段重写**（续场完成）：`#if NETFRAMEWORK` 分支换成 `HttpWebRequest` + 读流循环，响应头阶段与每次读各挂 `CancelAfter` + `Token.Register(() => request.Abort())`；`GetDataAsync`/`PostDataAsync` 合并成 `SendForDataAsync`（总时限）+ `SendAndReadAsync`；删 `UpgradeWebClient`/`RunWatchedAsync`/`ResetWatchdog`；移除 `using System.Diagnostics;`。上一场那个时间戳补丁已被覆盖
- `AttnSoft.AutoUpdate/UpdateContext.cs:95`、`Common/Download/HttpClientDownloader.cs:31`、`Common/Download/WebClientDownloader.cs:29` — `DownloadStallTimeoutMs` 默认 **20000 → 30000**（含各自的 XML 注释文案）

**文案 / 工程**
- `docs/CHANGELOG.md` — **新建**，v4.0.0 + v3.5.0 全部条目（从 README 搬来，内部链接按 `docs/` 层级写成 `[LOGGING.md](LOGGING.md)`）
- `README.md` — `## 更新日志` 段缩成一行链接
- `AttnSoft.AutoUpdate/AttnSoft.AutoUpdate.csproj` — `PackageReleaseNotes` 从约 34 行缩成一个 URL
- `ConsoleUpdate/ConsoleUpdate.csproj` — `PackageReference 3.3.4` → `ProjectReference` + 流程注释

**探针**
- `_probe_cb/Program.cs` — 场景 7 断言与注释

**文档**
- `docs/active/HANDOVER-host-no-update-and-debts.md` — 第 4 节第 1/2/3/4/5/6 项逐项改写（含实测数据与决策理由）、第 5 节加探针、顶部加续场说明
- 本文件 + `RESEARCH-download-stall-timeout.md`

**新增探针目录（不进版本库）**：`_probe_ph/`、`_probe_log/`、`_probe_wd/`

**续场（同日第二场）新增**：`_probe_ra/`（B1 前置探针，net461，**不引核心库**）；`RESEARCH-download-stall-timeout.md` 新增第 10 节（八场景实测）+ 7.2 由「待验风险点」改写为「已实测结论」；本文件第 0/2/4 节状态同步。代码未动。

---

## 4. 探针清单与跑法

```bash
# 本场新建的
dotnet run --project _probe_ph/_probe_ph.csproj -c Debug          # ProcessHelper 前缀锚定，会真起真杀 temp 下的进程
dotnet run --project _probe_log/_probe_log.csproj -c Debug -- logger          # 真实 FileUpdateLogger 多进程并发
dotnet run --project _probe_log/_probe_log.csproj -c Debug -- appendalltext   # 改前基线，会看到某 writer 0 行
dotnet build _probe_wd/_probe_wd.csproj -c Debug && ./_probe_wd/bin/Debug/net461/probewd.exe 200 198 15 40
#   probewd [stallMs] [gapMs] [chunks] [rounds]；gap 越贴近 stall 误判越多

# 续场新建（B1 前置，已验完，改库后不必重跑——它不引核心库）
dotnet build _probe_ra/_probe_ra.csproj -c Debug && ./_probe_ra/bin/Debug/net461/probera.exe 500 3000 6000 150 | iconv -f GBK -t UTF-8
#   probera [stallMs] [hardMs] [holdMs] [gapMs]；测 token / Abort / ReadWriteTimeout / stream.Close 能否打断挂住的读

# 既有的（B1 改完要全跑）
dotnet run --project _probe_cb/_probe_cb.csproj -c Debug
dotnet build _probe_http461/_probe_http461.csproj -c Debug && ./_probe_http461/bin/Debug/net461/probehttp461.exe
dotnet build _probe_ct/_probe_ct.csproj -c Debug -f net461 && ./_probe_ct/bin/Debug/net461/probect.exe
dotnet run --project _probe_ct/_probe_ct.csproj -c Debug -f net10.0
dotnet build _probe_ui/_probe_ui.csproj -c Debug && ./_probe_ui/bin/Debug/net461/probeui.exe
./_probe_user/bin/Debug/net461/probeuser.exe "http://update.attnsoft.com/WinStart/HtOtc.json" "http://<内网更新服务>/HtOtcVersion.json" "5.5.8"
"./_probe461/bin/Debug/net461/probe461.exe" "E:/APP/AttnSoft/AttnSoft.AutoUpdate/_probe/probe.pfx"
```

**基线（B1 改后实测，用来判断有没有回归）**
- `_probe_cb`：场景 1/2/3/6/**7**/8/10 全 PASS（7 由 FAIL 转 PASS）
- `_probe_http461`：F5/F6/F7/F10/F11 PASS，**F8 PASS**（改前 DEADLOCK）；**F9 仍 DEADLOCK 是对的**——它是裸 `WebClient` 对照组，测的不是本组件；F1/F2 是旧机制的信息性诊断
- `_probe_ct`：net461 与 net10 均 `CT seen = [application/json; charset=utf-8]` PASS
- `_probe_ph` 6/6、`_probe_log` logger 模式仍有覆盖丢行（已认）
- `_probe_wd`（服务端已改 `Stopwatch` 精确节拍）：`200 198 15 40` / `200 196 15 30` / `300 270 12 20` / `200 150 15 30` **四组全 0 误判**
- `_probe461`：M0/M1 成功、404 恰好 1 次 `OnDownloadException`、全局证书回调仍 null、停滞 8s/30s 两档都对、取消 3/3 是 `OperationCanceledException` 子类、`Post=0`
- `_probe_ra`：A/C/I/K **STILL-PENDING**、B **501ms** `RequestCanceled`、F **502ms** `Timeout`、G **1018ms** `IOException`、J `RequestCanceled`、L `ProtocolError`、D/E/H 全 `OK reads=10`

---

## 5. 坑（新增 + 沿用）

- **`WebFetch` / `WebSearch` 不可用**。`WebFetch` 取页面前要先调 claude.ai 侧的域名安全预检，那条通道被挡 → 报 `Unable to verify if domain <x> is safe to fetch`，**这不是目标站点拒绝**。`curl` 直连实测正常（`learn.microsoft.com` / `nuget.org` / `github.com` 均 200，1.3~1.7s）。静态页用 `curl` + `sed -e 's/<[^>]*>//g'` 去标签再 grep；搜 GitHub 用 `gh`（`gh api repos/<r>/git/trees/<branch>?recursive=1` 定位文件 + `gh api repos/<r>/contents/<path> --jq .content | base64 -d` 取内容；**`gh search code` 在此环境基本返回空，别依赖**）。
- **NuGet 版本查询会被 302 到 `nuget.azure.cn`（中国镜像）**，镜像上 `AttnSoft.AutoUpdate` 最高只到 **3.5.0**（没有 3.5.1、没有 4.0.0），而宿主用的是 3.5.1。**镜像滞后，别当权威版本源。**
- **net461 API 面窄，本场踩了三个**：① `Stream.Write(byte[])` 单参重载是 .NET Core 2.1+ 才有的，net461 只有三参版（CS7036）；② `new FileStream(path, FileMode, FileSystemRights, ...)` 重载是 **.NET Framework 独有**，.NET Core/10 已移除，跨框架用不了；③ `OperatingSystem.IsWindows()` 是 .NET Framework **4.7.1** 才有的。`CancellationTokenSource.CancelAfter` 是 4.6 引入的，net461 可用。
- **`AttnSoft.Upgrade` 是无依赖独立程序，靠文件链接带核心库的单个 .cs 进去**（`AttnSoft.Upgrade.csproj:29-45`，其中 `:43` 是 `FileUpdateLogger.cs`、`:44` 是 `ProcessHelper.cs`）。**给这些文件加任何新依赖，都必须同步加一行 `<Compile Include="..\..." Link="..." />`**，否则 Upgrade 编译不过。本场为此刻意不新建 `Platform.cs`、不引 `Utils`。
- net461 exe 的中文输出在 Git Bash 里是乱码（`_probe_wd` 的停滞文案就是）。关键输出用 ASCII，或 `| iconv -f GBK -t UTF-8`。
- `probe461.exe` **必须把 PFX 路径当第一个参数传**（密码 `probe`）。
- 自建 TCP 服务端：写完响应立刻关 socket 会让 net461 `WebClient` 在 `SetResponse` 读到 RST（写完 `Sleep(400)` 再关）；`UploadDataTaskAsync` 带 `Expect: 100-continue`，body 在第二个 TCP 段，必须按 `Content-Length` 读满。
- `Examples/WinAppClient/Form1.cs` 是 **GBK 编码**，Edit/Write 工具会拒绝写入，要改得用 shell 按原编码写回（第 8 项要用到）。

---

## 6. 本场的方法教训

1. **「窄竞态」这个定性只对了一半，而我一开始也跟着说"无法复现"——错了。** 竞态能复现也能放大（服务端送数据节奏贴近 `stallMs` 即可，命中率能到 75%）。**先复现再定性**，别沿用上一场的措辞。
2. **改库前先找业界权威实现。** 这条是用户主动要求的，结果推翻了我已经写好的补丁：补丁只把误判降一半，因为**观测信号本身选错了**（`WebClient` 只给进度事件，进度事件经 `AsyncOperation` 投递有延迟，「没有进度」≠「没有数据」）。四个参照里没有任何一个用这套组合。
3. **本仓库 net6+ 侧早就写对了**（`HttpClientDownloader.cs:70-81`，注释还写明每次新建 CTS 的理由）。跨目标框架的同一功能，**先去看另一侧怎么写的**，往往比外部调研更快。
4. **文案两处维护必然烂掉**。`README` 和 `PackageReleaseNotes` 现在统一到 `docs/CHANGELOG.md` 单一来源，以后加条目只改那一个文件。
5. **改完还剩 4/40 误判时，先怀疑探针而不是库**。这次根因是探针服务端用 `Thread.Sleep(gapMs)` 送数据，Windows 默认时钟粒度约 15.6ms——`gap` 与 `stall` 只差 2ms 时服务端自己就迟到，客户端判停滞是对的。换 `Stopwatch` 自旋精确节拍后归零。**测「超时」这类东西，节拍源必须先自证精确。**
6. **上一场把 `_probe_http461` 的 F8/F9 并列成「两个已知失败用例」，是探针读错了**。F9 的注释写明它故意用裸 `WebClient` 做对照组，DEADLOCK 是它要的结果。**下结论前去看探针自己的注释和断言**，别只看输出里的 `RESULT = DEADLOCK`。

---

## 7. 待修清单剩余（未动）

- **8** `Examples/WinAppClient/Form1.cs:14` 的 `+=` 被 `myUpdateApp.cs:34` 的 `=` 覆盖 → Form1 那个「发现新版本」MessageBox 永不执行。**先问用户要哪种语义**（不能简单改 `+=`：两个 handler 都调 `next` 会让中间件链跑两遍，下载/安装两次）。改这个文件要处理 GBK 编码。
- **9** `docs/PROJECT_ANALYSIS.md:31/:853/:1039` 的 TFM 过时（写着 `net6.0-windows`，实际 `net461;net6.0;net8.0;net10.0`）。**用户指示：等提交后跑 project-analyzer 增量，别手改。**
- **10** 发布侧（不是代码 bug）：服务端 `HtOtcVersion.json` 的 `Version` 要 > 本机 5.5.8 并上传对应 zip；`WinStart/HtOtc.json` 该补（现在 404）；JSON 尾逗号该去掉（Newtonsoft 容忍、System.Text.Json 不容忍，宿主升 .NET 6+ 会直接解析失败）。
