# 交接：宿主「取不到版本」真因确诊 + 今天修掉的三处 + 一叠待修债

> 创建：2026-10-19（同日第二场）。上一场见 [HANDOVER-versioninfo-channel.md](HANDOVER-versioninfo-channel.md)——
> **那份的第 5 节待办里，5.2（charset）与 5.5 的问题 1（示例会崩）本场已修**，其余仍未动。
>
> **2026-10-20 续场**：第 4 节第 1 项（`ProcessHelper` 前缀未锚定）已修并实测；
> 第 2 项（WebApi 请求体不转义）**已决定不改**，理由写在该项里；
> 第 3 项（`FileUpdateLogger` 并发写日志）修了一半——`FileShare` 那半修了，**覆盖那半登记为已知限制**，实测数据与根因都在该项里。第 4 项起未动。
>
> 本场主线：用户报「无法下载版本信息 / 获取不到版本」→ 先修掉库里一处真实缺陷，
> 再把宿主真实场景一层层剥开，**确诊真因不在本仓库**（服务端版本低于本机）。
> 顺带修了 charset 与随包示例的跨线程缺陷。剩下的债清单化，见第 4 节。

---

## 0. ⚠️ 给下一个 agent 的警告（用户明确要求，先读这段）

用户原话：「**怎么这么多问题**」「**越修问题越多!**」「**能不能一次性写好!!**」「**认真修!**」

今天新增的问题里有 **两处是上一轮自己引入的**，不是发现的：

| 引入点 | 后果 | 根因 |
|---|---|---|
| 「方案 A」去掉 net461 取版本信息的 try/catch | 宿主两级 URL 兜底失效，升级静默失败 | 改公开方法的**失败语义**前没要一个真实调用点 |
| `PostDataAsync` 用 `ByteArrayContent` + `"application/json"` | 丢了 `charset=utf-8`，`UseWebApi()` 可能 415 | 重构时顺手改了请求头，没对照原实现 |

**所以，认真修的硬要求：**

1. **开工先 `git diff` 核对磁盘状态。** 本场开头就踩了一次：`UpdateContextExtensions.cs` 的 catch 在 17:10:17 被改回去过（我本场第一次 Read 还在，第二次就没了）。**别假设上一轮的修复还在磁盘上。**
2. **改任何公开方法的失败语义 / 请求头 / 事件行为前，先拿到真实调用点。** 宿主写法抄在第 2 节，别再猜。
3. **每改一项就跑对应探针，把实测输出贴出来。** 说「应该没问题」不算验证。基线见第 5 节。
4. **别把窄竞态和历史问题顺手扩大成重构。** 只动清单指定的行。第 4 节第 7 项（看门狗竞态）尤其谨慎——它是窄竞态，不是必现 bug，别为了消除它把超时机制改松。
5. **宿主目录只读。** 用户明令「别动我的宿主」：`E:\APP\AttnSoft\AttnSoft.SharpDevelop\**`、`D:\客户环境\**` 一律只读，要改先问。
6. 未决语义（第 4.6）要用户点头再改，别自己定。

---

## 1. 本场已完成并实测的三处

| # | 问题 | 改法 | 位置 | 实测 |
|---|---|---|---|---|
| 1 | `GetVersionInfoFromOss` **缺 catch** → 第一个 URL 404 时抛出，冒到 `StartUpdateAsync` → 触发 `OnUpdateException`（宿主 handler 已注释）→ **兜底分支根本没执行** | 补回 `catch → UpdateLog.Error("取版本信息失败", ex) → return null`，catch 里**不**触发 `OnUpdateException`（`CheckUpdateMiddleware.cs:26-30` 的 null 分支会触发一次） | `UpdateContextExtensions.cs:20-38`（catch 在 :31） | `_probe_http461` F10/F11 由 **FAIL → PASS**（`found=1 errs=0`） |
| 2 | POST 的 `Content-Type` 丢了 `charset=utf-8`（上一轮引入） | contentType 串改成 `"application/json; charset=utf-8"`。两条通道都原样透传（net6+ `TryAddWithoutValidation`，`HttpClientDownloader.cs:147`；net461 `Headers[ContentType]`，`WebClientDownloader.cs:129`），改调用处一处即可 | `UpdateContextExtensions.cs:58`（注释在 :56-57） | `_probe_ct`（自建 TCP 服务端抓请求头）net461 与 net10 均 `CT seen = [application/json; charset=utf-8]` **PASS** |
| 3 | 随包 WinForms 示例跨线程访问控件（上一轮清单的问题 1） | `OnFindNewVersion` 用 `TaskScheduler.FromCurrentSynchronizationContext()` 把 `ShowUpdateInfo` 整个归位到 UI 线程 | `Examples/WinAppClient/myUpdateApp.cs:29-36` | `_probe_ui` 四场景实测（见下）；示例工程编译 **0 错误**。**GUI 完整流程未实跑**（会真下载包并启动 `Upgrade.exe`），这点如实说明 |

**第 3 项的关键事实（实测，别再当推断）**——`InvokeRequired` 守卫在**窗体句柄未创建时返回 false**，守卫形同虚设：

```
A 句柄未创建 + InvokeRequired 守卫      → IsHandleCreated=False InvokeRequired=False → 实际操作在池线程（且不抛异常）
B UI 调度器归位 / 句柄未创建            → 实际操作在 UI 线程 ✅
C 句柄已在 UI 线程建好 + 守卫           → InvokeRequired=True → Invoke → UI 线程 ✅
D B 之后再走守卫                        → InvokeRequired=True → UI 线程 ✅   ← 后续 ChangProgress/DownloadComplet 的守卫由此才成立
```

`ShowUpdateInfo` 恰恰是在窗体还没 `Show` 过时被调用的，所以**光加 `InvokeRequired` 守卫没用**。`FmUpdate.ChangProgress`（`:145`）/`DownloadComplet`（`:165`）本来就有守卫，但此前句柄建在池线程上，守卫归错位——修好 `ShowUpdateInfo` 才连带修好它们。

附带：`_probe_ct` 也确认 net461 现在**带上** charset（3.5.1 时代 net461 发的是不带 charset 的 `application/json`）。这是两框架口径统一的结果，若你们有 net461 宿主走 `UseWebApi()` 且服务端按精确 media type 匹配，这是唯一可能被影响的点。

---

## 2. 宿主侧事实（都在本仓库外，下个会话必须知道）

**真实发布/运行目录**（用户明确指定）：`D:\客户环境\Codes\HtOtc\Ht.WinApp\HtOtc`

| 项 | 实测值 |
|---|---|
| 运行期 config（该目录 `AttnSoft.WinStart.exe.config`） | `AppId=HtOtc`、`UpdateUrl=http://<内网更新服务>/HtOtcVersion.json` ← **是对的** |
| 宿主 exe FileVersion | **5.5.8** |
| 该目录里的 `AttnSoft.AutoUpdate.dll` | FileVersion **4.0.0.0**，md5 与本地构建**完全一致** → 宿主跑的是新库，但**是手工拷进去的** |
| 宿主工程 | `E:\APP\AttnSoft\AttnSoft.SharpDevelop\src-express\AttnSoft.Workbench\AttnSoft.WinStart`，`<PackageReference Include="AttnSoft.AutoUpdate" />` 不带版本，版本来自 `Directory.packages.props:7` = **3.5.1** → **编译产物与运行产物不一致**，容易误判 |
| 该工程自己的 `app.config` | `UpdateUrl=http://<内网更新服务>/OtcVersion.json` → **404**（另一份 config，不是运行期那份；别混） |
| 宿主取版本写法 | `Startup/UpdateApp.cs:35-55`：第一个 URL `http://update.attnsoft.com/WinStart/{AppId}.json` → 判 `GetUpdateVersion != null` → 否则走 config 的 `UpdateUrl` 兜底 |
| 宿主 `OnUpdateException` | `Startup/UpdateApp.cs:62-65` **注释掉的** → 任何失败全静默。今天两轮排查都被它拖慢 |

**服务端实测**：

| URL | 结果 |
|---|---|
| `http://<内网更新服务>/HtOtcVersion.json` | 200 / 511 B，最新 **5.5.6.27**，`IsForcibly: true` |
| `http://<内网更新服务>/HtOtc5.5.6.27.zip` | 200 存在 |
| `http://<内网更新服务>/OtcVersion.json` | **404** |
| `http://update.attnsoft.com/WinStart/HtOtc.json` | **404**（宿主第一级，预期走兜底） |
| `http://update.attnsoft.com/WinStart/PlateNoCheck.json` | 200，但停在 **5.5.5.0** |

### 「获取不到版本」的真因（不是库的问题）

```
服务端最新 5.5.6.27  ≤  本机 exe 5.5.8
→ GetUpdateVersion（UpdateApp.cs:79 要求 verinfo.Version > clientVersion）返回 null
→ CheckUpdateMiddleware 走 "No update required!"
→ 用户看到「获取不到版本」
```

实测（`_probe_user`，net461，完全照宿主写法，本机版本 5.5.8）：

```
first    = http://update.attnsoft.com/WinStart/HtOtc.json   → NULL   (404，靠 catch 才走兜底)
fallback = http://<内网更新服务>/HtOtcVersion.json      → 1 items (5.5.6.27)
U2 GetUpdateVersion = null (no update)
U3 found = 0  errs = 0
```

**出路**（都在宿主/服务端，本场未动）：服务端 `HtOtcVersion.json` 的 `Version` 提到 **> 5.5.8**（如 5.5.9.0）并上传对应 `HtOtc5.5.9.0.zip`（现在 404）；或把本机降到 5.5.6.x 验证。
**重新编译发布到那个目录不会触发升级**——那个目录是被升级的客户端本身。

**埋着的雷**：服务端 JSON 有**尾逗号**（`},` 紧跟 `]`）。Newtonsoft 容忍（实测 U1 解析出 1 条），**System.Text.Json 不容忍** → 宿主哪天升 .NET 6+ 直接解析失败。

---

## 3. 本场核实过的既有事实（当基线用，别重新推断）

- 核心库全 TFM 编译 **0 错误**（`net461;net6.0;net8.0;net10.0`）。
- `_probe_cb`（net10）：场景 1/2/3/6/8/10 **PASS**，场景 7 **FAIL**（断言问题，见 4.6，非回归）。
- `_probe_http461`（net461）：F1/F2/F5/F6/F7 **PASS**，F10/F11 修后 **PASS**，F8/F9 **DEADLOCK**（BCL 固有：`WebClient` 异步捕获宿主 `SynchronizationContext`，**不是本次引入**）。
- 上一轮三处审查修复仍在位：`HttpClientDownloader.cs:120/124/190` 的 `NotifyDownloadException`、`WebClientDownloader.cs:172`、`UpdateLog.cs:67-76` 的 sink 兜底。

---

## 4. 待修清单（按优先级，每项都给了验证方法——改完必须跑）

1. **【已修 2026-10-20】`ProcessHelper.cs:29` 与 `:62` 前缀未锚定**。`mainModule.StartsWith(appPath)` → 安装目录 `C:\Program Files\Foo` 会误杀 `C:\Program Files\FooBar\tool.exe`。两处同一毛病，`:62` 的 `KillAllInDir` 不限进程名，杀伤面更大。
   改法：两处条件都换成 `mainModule != null && IsUnderDir(mainModule, appPath)`。私有 `IsUnderDir` = `appPath` 去尾分隔符后要求 `mainModule.Length > dir.Length && mainModule[dir.Length] == Path.DirectorySeparatorChar`，即**目录名完整匹配**而非前缀匹配。
   顺带修的两处既有问题（同一判定里，用户要求按当前 OS 走）：Windows 下把 `appPath` 的 `/` 归一为 `\`（宿主从配置传 `C:/...` 原先直接匹配不上）；大小写按平台——Windows `OrdinalIgnoreCase`、Unix `Ordinal`，原先写死忽略大小写在 Linux 上会误杀。
   **平台判断按框架分开**：`IsWindowsHost()` 里 `#if NETFRAMEWORK → true`，否则 `OperatingSystem.IsWindows()`。原因：后者是 .NET Framework **4.7.1** 才有的 API，本类要编 net461。
   **重要约束**：`ProcessHelper.cs` 是被 `AttnSoft.Upgrade.csproj:44` 以**文件链接**方式带进 Upgrade.exe 的（Upgrade 是无依赖独立程序，不引用核心库项目）。给它加任何新依赖都必须同步加一行 `<Compile Include="..\..." Link="..." />`，否则 Upgrade 编译不过。本次刻意不新建 `Platform.cs`、不引 `Utils`，就是为了不动那个 csproj。
   实测（新建 `_probe_ph`，net10，temp 下造 `app` 与 `appBar` 两目录各放一份 `cmd.exe` 起真实进程）：**6/6 PASS**——含「改前裸 `StartsWith` 确实匹配上兄弟目录」的对照用例，以及带尾分隔符、`/` 形式、大小写混合三种 `appPath`。核心库四 TFM + `AttnSoft.Upgrade`（net461 与 net10 AOT）均 0 错误。
2. **【已决定不改 2026-10-20】`UpdateContextExtensions.cs:54` JSON 手工插值不转义**。`AppSecretKey` 含 `"` 或 `\` 就生成畸形 JSON。
   **不改的理由**：内置的 `GetVersionInfoFroWebApi` **没有任何真实调用点**。`UseWebApi()` 在三处示例里全是注释掉的（`Examples/WinAppClient/myUpdateApp.cs:26`、`Examples/WinAppClient/Program.cs:26`、`ConsoleUpdate/myUpdateApp.cs:26`）；`Test/WinAppClient/Form1.cs:86` 调的 `UseWebApiGetVersionInfo()` 是当前核心库里**不存在**的旧 API；只剩 `_probe_ct` 在调。真实宿主走 OSS 通道 + 自己写的 `OnGetUpdateVersionInfo`（`UpdateContext.cs:20` 那个公开委托）。为一个演示性质的默认实现加 DTO 类 + 源生成 context，是加面不是修缺陷。
   **已知限制（就这样认了）**：谁要用 `UseWebApi()`，`AppSecretKey` 就不能含 `"` 或 `\`；要正确转义自己重写 `OnGetUpdateVersionInfo`。服务端契约见 `Examples/Server/DTOs/VerifyDTO.cs`（`Version`、`AppKey` 都是 `string?`）。
   将来若要修，最小改法（不新增类型）：`DefaultJsonConvert.JsonConvert.Serialize(new Dictionary<string, string> { ["Version"] = ..., ["AppKey"] = ... })`，两条通道都走 `Serialize(object)`。字段别用 `Version` 类型——net6+ 的 `DefaultJsonConvert.Options` 不带转换器，System.Text.Json 在 net6/net8 默认不支持 `Version`，直接抛。
3. **【已修一半 2026-10-20，另一半登记为已知限制】`FileUpdateLogger.cs:37` 用 `File.AppendAllText`**（内部 `FileShare.Read`），与 `Upgrade.exe` 并发写同一 `{安装}\upgrade_logs\upgrade.log` 时后开者拿 `IOException`，被 `:41` 的空 catch 吞掉 → **升级窗口内的日志静默丢失**。

   **并发成立条件（先核实过，别重新推断）**：`FileUpdateLogger` 在当前仓库里**只有一个构造点**——`AttnSoft.Upgrade/Program.cs:41`（Upgrade.exe 自己）。核心库默认 sink 是 Trace，不写文件。所以只有**宿主自己把 `UpdateLog.Sink` 设成 `FileUpdateLogger` 并指向同一路径**时才会并发；这个类是 public、路径约定也是组件定的，宿主这么用很自然。窗口每次升级都有：`StartUpgradMiddleware.cs:86` 启动 Upgrade.exe → `:98` `Environment.Exit(0)`；`UpgradApp.cs:49`/`:68` 启动主程序 → `:82` `Process.GetCurrentProcess().Kill()`。

   **实测把根因拆成了两个独立问题**（`_probe_log`，5 个进程各写 60 行到同一文件，每 2ms 一行）：

   | 写法 | 各 writer 落地行数 | 总行数（期望 300） |
   |---|---|---|
   | `File.AppendAllText`（改前） | 60 / 30 / 7 / **0** / 4 | 101 |
   | `FileStream(Append, Write, FileShare.ReadWrite)`（改后，走真实 `FileUpdateLogger`） | 45 / 28 / 35 / 38 / 33 | 185 |
   | 同上 + 跨进程命名 Mutex | 60 / 60 / 60 / 60 / 60 | **300** |

   - **问题①（已修）**：`FileShare.Read` 让后来者**一行都写不进**（表里那个 0），`IOException` 被空 catch 吞掉。已改成每次写开一个 `FileShare.ReadWrite` 的流 + 写 UTF-8 字节。
   - **问题②（未修，已认）**：**覆盖**。`FileMode.Append` 在 .NET 里是 `GENERIC_WRITE` + 打开时 seek 到当时 EOF，**不是** Win32 的 `FILE_APPEND_DATA`。两个进程几乎同时打开就拿到同一个 EOF，后写的盖掉先写的。每次写都重开文件只把窗口缩到微秒级，消不掉。

   **为什么做不到原子追加**：`new FileStream(path, FileMode, FileSystemRights.AppendData, ...)` 那个重载是 **.NET Framework 独有**，.NET Core/5+/10 已移除——本库要同时编 net461 与 net10，用不了。剩下的干净解法只有跨进程命名 Mutex，**用户看过数据后选择不加**（每次写日志多一次内核对象等待、要处理 `AbandonedMutexException`、Mutex 名必须从路径派生否则不同应用互相阻塞）。

   **别照本文旧写法改**：原建议的「`FileStream` + `StreamWriter`」有两个坑——长期持句柄时 `FileShare.ReadWrite` 不含 `FileShare.Delete`，日志文件在进程存活期间删不掉也重命名不了；`new StreamWriter(fs)` 默认写 UTF-8 BOM，追加时会往文件中间插 BOM（`File.AppendAllText` 用的是无 BOM UTF-8）。直接 `fs.Write(bytes, 0, bytes.Length)` 两个坑都避开。
   另一个 net461 坑：**`Stream.Write(byte[])` 单参重载是 .NET Core 2.1+ 才有的**，net461 只有三参版，写单参会 CS7036。

   注意：`FileUpdateLogger.cs` 也被 `AttnSoft.Upgrade.csproj:43` 文件链接进 Upgrade.exe，改一处覆盖两个进程。
4. **【已修 2026-10-20】README + csproj `PackageReleaseNotes` 缺条目**。README 的 v4.0.0（`README.md:160` 起）和 `AttnSoft.AutoUpdate.csproj:15` 的 notes 里都缺：①取版本信息改走与下载升级包同一套通道、受 `DownloadStallTimeoutMs` 约束（**此前 net461 完全没有超时**，net6+ 用的是 `HttpClient` 默认 100 秒）；②net461 取版本信息失败时 `OnUpdateException` 由两次变一次。
   **核实改前实现挖出的第三条（原文档没有，`git show HEAD:AttnSoft.AutoUpdate/UpdateContextExtensions.cs` 为证）**：改前 net6+ 分支**根本没有 try/catch**，取版本失败直接抛出、冒到 `UpdateApp.cs:59-63` 触发 `OnUpdateException`，但**不返回 null**——所以「第一个 URL 取不到就走备用 URL」的两级兜底在 .NET 6+ 上**从来没通过**，不只是缺超时。这条已一并写进两处文案。
   事件清单也已补全：原来只点 4 个名字加「等事件」，现在 7 个全点名（`OnFindNewVersion`/`OnBeforeInstall`/`OnUpdateCompleted`/`OnDownloadProgressChanged`/`OnDownloadCompleted`/`OnDownloadException`/`OnUpdateException`，声明见 `UpdateContext.cs:24/27-40`，触发点分别是 `CheckUpdateMiddleware.cs:41`、`StartUpgradMiddleware.cs:114`、`CheckCompletionMiddleware.cs:18`）。另单列一条**注意**：`OnFindNewVersion` 不能用 `InvokeRequired` 守卫（句柄未创建时返回 false），要用 `TaskScheduler.FromCurrentSynchronizationContext()`。
   **文案已统一到单一来源（2026-10-20，用户定的做法）**：更新日志整体挪到 **`docs/CHANGELOG.md`**，README 的 `## 更新日志` 段只剩一行链接，csproj 的 `PackageReleaseNotes` 只剩一个 URL——**不再有两份手工同步的文案**。nuspec 实测：
   ```xml
   <releaseNotes>https://github.com/liaiwu/AttnSoft.AutoUpdate/blob/main/docs/CHANGELOG.md</releaseNotes>
   ```
   （`dotnet pack` 后 `unzip -p *.nupkg AttnSoft.AutoUpdate.nuspec` 取到的，pack 与 build 均 0 错误。）
   **已核实**（`curl` 直连官方 nuspec 参考取到的原文）：`releaseNotes` 是 `(1.5+) A description of the changes made in this release...often used in UI like the Updates tab of the Visual Studio Package Manager`，**nuget.org 上传时上限 35,000 字符**——旧那一大段中英混排约 2~3 KB，本来就远没超，"太长"从来不是问题。文档**完全没提 URL，也没提 markdown 渲染**。所以放 URL 不报错、不超限，但在 VS 的 Updates 一类的界面里多半是裸文本，内网也打不开。
   **用户看过后仍决定只放链接**（直连 GitHub 仓库里的 `docs/CHANGELOG.md`），不加摘要。发布后自己看一眼包详情页的实际显示效果即可。
   以后加条目的正确做法：只改 `docs/CHANGELOG.md`。注意该文件在 `docs/` 里，内部相对链接要按这个层级写（已有的 `[LOGGING.md](LOGGING.md)` 就是这么改的）。
5. **【已改 2026-10-20，但这是有意设计、不是缺陷——别当 bug 修】`ConsoleUpdate` 的引用方式**。
   **它的用途**（用户明确说明）：`ConsoleUpdate` 专门用来**验证 NuGet 包引用**。固定流程是——先改用 `ProjectReference` 编译通过 → 发布新包 → 再把引用换回 `PackageReference` 测包。所以「钉着旧 NuGet 版本」是流程的中间态，不是遗漏。
   **本场处理**：4.0.0 尚未发布，所以暂时换成 `ProjectReference` 跟本地代码走，并在 csproj 里写了注释固化上面那个流程。实测：`dotnet build ConsoleUpdate` 0 错误；`dotnet list ConsoleUpdate/ConsoleUpdate.csproj package` 输出 `[net10.0]: 未找到此框架的任何包`（`AttnSoft.AutoUpdate` 已不是包引用）。**没有实跑**——它的 `UpdateUrl` 是 `http://update.attnsoft.com/demo/v4/version.json`，跑起来会真下载升级包并启动 `Upgrade.exe`。
   **留给发布时的待办**：4.0.0 上 NuGet 之后，把 `ConsoleUpdate.csproj` 换回 `<PackageReference Include="AttnSoft.AutoUpdate" Version="4.0.0" />` 复测一遍。
   **查版本时的坑**：`https://api.nuget.org/v3-flatcontainer/attnsoft.autoupdate/index.json` 会被 302 到 **`nuget.azure.cn`（中国镜像）**，镜像上最高只到 **3.5.0**——没有 3.5.1，也没有 4.0.0。而宿主那边用的是 3.5.1（`Directory.packages.props:7`）。**镜像滞后，别拿它当权威版本源。**
   对照：`Examples/WinAppClient/WinAppClient.csproj:41` 一直是 `ProjectReference`，所以「跟本地代码走」的示例始终有，两个示例分工清楚，只是原先没写在任何地方。
6. **【已修 2026-10-20，改的是探针不是库】`_probe_cb` 场景 7 断言（`_probe_cb/Program.cs:333`）**：`lastErr is TimeoutException` 已改成 `lastErr != null`，注释同步说明「不断言异常类型」的理由。
   **为什么改探针而不是改库**：断言要求异常类型是 `TimeoutException` 本来就是探针写太严，不是库缺陷。真实异常也没丢——`UpdateContextExtensions.cs:35` 的 `UpdateLog.Error("取版本信息失败", ex)` 带完整异常，宿主设了 `UpdateLog.Sink` 就能看到。事件里只有笼统文案，是 null 契约的必然结果（`CheckUpdateMiddleware.cs:26-30` 的 null 分支只能自己造一句）。
   实测：场景 7 由 FAIL → **PASS**，`端到端耗时=926ms；OnUpdateException=1 次；异常=Exception: Failed to retrieve version information from server!`；场景 1/2/3/6/8/10 无回归。
   **若将来要做 B 方案**（用户本场明确不做）：给 `UpdateContext` 加 `public Exception? VersionFetchError { get; internal set; }`，catch 里赋值，中间件 null 分支用 `context.VersionFetchError ?? new Exception("Failed to retrieve...")`。三个代价必须一起处理——公开面扩大；**跨调用状态残留**（宿主连跑两次 `StartUpdateAsync` 时上一次的异常会串到下一次，必须在每次取版本前清）；这个属性的语义得写进文档。目前没有任何宿主在事件里按异常类型分支，所以缺公开面的依据。
7. **【已调研完 + 前置探针已验，代码未动 2026-10-20】net461 下载看门狗竞态（`WebClientDownloader.cs:45-49`）**。原先写的「窗口很窄」**只对了一半**：竞态能复现也能放大——服务端送数据节奏贴近 `stallMs` 时命中率 62~75%（`_probe_wd`，`stall=200 / gap=198`）。根因也不是竞态，而是**观测信号选错**：`WebClient` 只给进度事件，进度事件经 `AsyncOperation` 投递本身有延迟，「没有进度」≠「没有数据」，所以拿进度事件当停滞判据永远修不到零（时间戳补丁只把误判从 62~75% 降到 45%）。
   **已定方案 B1**（用户选定）：net461 放弃 `WebClient`，改 `HttpWebRequest` + 读流循环 + 每次 Read 挂停滞计时，与本仓库 net6+ 侧对齐（`HttpClientDownloader.cs:70-81` 已经是正确写法）。GitHub 四家参照——Squirrel 7,987★、velopack 2,400★、上游 GeneralUpdate 826★、NuGet 821★——**没有任何一家**用「`WebClient` 进度事件 + 看门狗」这个组合。
   **前置探针已跑完**（`_probe_ra`）：net461 上 `CancellationToken` **打不断**已经挂住的 `ReadAsync`，必须 `cts.Token.Register(() => request.Abort())`；`HttpWebRequest.ReadWriteTimeout` 只对**同步**读生效。
   完整调研、改动范围、实测数据、验证清单 → [RESEARCH-download-stall-timeout.md](RESEARCH-download-stall-timeout.md)；本场做了什么 → [HANDOVER-download-stall-refactor.md](HANDOVER-download-stall-refactor.md)。
   **别把 `_probe_http461` F2（「停滞能被中止」的正向用例）改坏**；换掉 `WebClient` 之后 F8/F9 那两个 DEADLOCK 应转 PASS。
8. **`Examples/WinAppClient/Form1.cs:14` 的 `+=` 被 `myUpdateApp.cs` 的 `=` 覆盖** → `Form1.ShowNewVersion` 那个「发现新版本」MessageBox 永不执行。这是示例既有的行为缺陷（非线程问题）。**先问用户要哪种语义**再改。
9. **`docs/PROJECT_ANALYSIS.md` 有过时段落**。①TFM：`:31`、`:853`、`:1039` 三处写着 `net6.0-windows`，实际是 `net461;net6.0;net8.0;net10.0`。②**B1 改完之后新增的**：`:209`、`:220`、`:515-525`、`:667` 还在描述 net461 用 `WebClient` + `UpgradeWebClient` + `Timer` 停滞看门狗 + `ct.Register(() => client.CancelAsync())`——那套已经整段换掉（现在是 `HttpWebRequest` + 读流循环 + `CancelAfter` + `Token.Register(() => request.Abort())`），`UpgradeWebClient` 类也删了。
   用户指示：**等提交后跑 project-analyzer 增量，别手改。**
10. **发布侧（不是代码 bug）**：服务端 JSON 版本要 > 本机 5.5.8；`WinStart/HtOtc.json` 该补（现在 404）；JSON 尾逗号该去掉。

---

## 5. 探针工装（保留、不进版本库）

`.gitignore` 里**没有** `_probe` 条目——靠不 `git add` 保证。本场新增三个，2026-10-20 续场再加两个，同日第二场（下载停滞重构那场）再加 `_probe_wd/`、`_probe_ra/`：

| 目录 | TFM | 用途 |
|---|---|---|
| `_probe_user/` | net461 | 打**真实 URL** 的三级诊断：U1 裸 `WebClient`+Newtonsoft（绕开组件）、U2 只调组件取版本、U3 照宿主两级写法走完整管道（`OnFindNewVersion` 不调 `next`，**不会真下载/安装**）。参数：`<第一个URL> <兜底URL> <本机版本>` |
| `_probe_ct/` | net461 + net10（多目标） | 走真实 `GetVersionInfoFroWebApi`，自建 TCP 服务端抓请求头，断言 `Content-Type` |
| `_probe_ui/` | net461 WinForms | 跨线程归位四场景 A/B/C/D（见第 1 节）。会闪窗，已设 `Opacity=0` + 移出屏幕 |
| `_probe_ph/` | net10 | `ProcessHelper` 前缀锚定（第 4 节第 1 项）。在 `%TEMP%\probe_ph\` 下造 `app` 与 `appBar` 两个目录、各复制一份 `cmd.exe` 起真实进程，调 `KillAllInDir`/`KillByNameInDir` 断言只杀前者；含「改前裸 `StartsWith` 会匹配上兄弟目录」的对照，以及带尾分隔符 / `/` 形式 / 大小写混合三种 `appPath`。**会真起真杀进程**，但只杀它自己在 temp 下造的那些，跑完自删 temp |
| `_probe_log/` | net10 | `FileUpdateLogger` 多进程并发写同一文件（第 4 节第 3 项）。5 个进程各写 60 行到 `%TEMP%\probe_log\upgrade.log`，跑完读回统计每个 tag 的行数与总行数。`mode` 参数切换写法：`appendalltext`（改前基线）/ `fs`（裸 `FileStream`）/ `mutex`（跨进程命名 Mutex 对照）/ `logger`（**走真实 `FileUpdateLogger`**）。跑法见下 |
| `_probe_wd/` | net461 | 放大 net461 下载看门狗的竞态（第 4 节第 7 项）。自建 TCP 服务端按 `gapMs` 分块送 body，`gapMs` 略小于 `DownloadStallTimeoutMs` → 每块都「应该」续命成功，出现 `TimeoutException` 就是误判。**走真实 `FileDownloader`** |
| `_probe_ra/` | net461 | B1 前置探针：`HttpWebRequest` 响应流的 `ReadAsync` 能否被打断。**不引核心库**（测的是纯 BCL 行为）。服务端只发响应头、body 一字节不发 = 真停滞；反向对照场景按 `gapMs` 正常送数据。八场景结论见 [RESEARCH 第 10 节](RESEARCH-download-stall-timeout.md) |

既有的：`_probe_cb/`（net10，场景 1-10）、`_probe_http461/`（net461，F1-F11）、`_probe461/`（TLS/停滞/取消/线程归属）、`_probe/`。

**跑法**：

```bash
dotnet run --project _probe_cb/_probe_cb.csproj -c Debug
dotnet build _probe_http461/_probe_http461.csproj -c Debug && ./_probe_http461/bin/Debug/net461/probehttp461.exe
dotnet build _probe_ct/_probe_ct.csproj -c Debug -f net461 && ./_probe_ct/bin/Debug/net461/probect.exe
dotnet run --project _probe_ct/_probe_ct.csproj -c Debug -f net10.0
dotnet build _probe_ui/_probe_ui.csproj -c Debug && ./_probe_ui/bin/Debug/net461/probeui.exe
dotnet run --project _probe_ph/_probe_ph.csproj -c Debug
dotnet run --project _probe_log/_probe_log.csproj -c Debug -- logger          # 走真实 FileUpdateLogger
dotnet run --project _probe_log/_probe_log.csproj -c Debug -- appendalltext   # 改前基线，会看到某个 writer 0 行
dotnet build _probe_wd/_probe_wd.csproj -c Debug && ./_probe_wd/bin/Debug/net461/probewd.exe 200 198 15 40
#   probewd [stallMs] [gapMs] [chunks] [rounds]；gap 越贴近 stall 误判越多
dotnet build _probe_ra/_probe_ra.csproj -c Debug && ./_probe_ra/bin/Debug/net461/probera.exe 500 3000 6000 150 | iconv -f GBK -t UTF-8
#   probera [stallMs] [hardMs] [holdMs] [gapMs]
./_probe_user/bin/Debug/net461/probeuser.exe "http://update.attnsoft.com/WinStart/HtOtc.json" "http://<内网更新服务>/HtOtcVersion.json" "5.5.8"
"./_probe461/bin/Debug/net461/probe461.exe" "E:/APP/AttnSoft/AttnSoft.AutoUpdate/_probe/probe.pfx"
```

**坑**（沿用上一场，都还有效）：

- **内置 `WebFetch` 在此环境不可用，别反复试**。它取页面前要先调 claude.ai 侧的域名安全预检，那条通道被网络策略挡，报 `Unable to verify if domain <x> is safe to fetch`——**这不是目标站点拒绝访问**。`curl` 直连外网完全正常（`learn.microsoft.com` / `nuget.org` / `github.com` 实测均 200，1.3~1.7 秒）。要读网页：静态页用 `curl`（配 `sed -e 's/<[^>]*>//g'` 去标签再 grep 就够用），JS 渲染的页走 Web Access skill（本地浏览器，不经那条预检通道）。`WebSearch` 走同一条服务端通道，估计同样不可用（未单独验证）。
- net461 exe 的中文输出在 Git Bash 里是乱码。新探针的关键输出用 ASCII，或管道接 `| iconv -f GBK -t UTF-8`。
- `probe461.exe` **必须把 PFX 路径当第一个参数传**（密码 `probe`）。漏参数不报「缺参数」，只吐一句「由于 Exception.ToString() 失败，因此无法打印异常字符串」。
- `_probe461` 的 M2/M3/M4 显示 `[失败]` 是探针 `Try()` 的机械标记，真实断言都满足；M4 探针自己标注「预期失败」。
- 自建 TCP 服务端：写完响应立刻关 socket 会让 net461 `WebClient` 在 `SetResponse` 读到 RST（写完 `Sleep(400)` 再关）；`UploadDataTaskAsync` 带 `Expect: 100-continue`，body 在第二个 TCP 段，**必须按 `Content-Length` 读满**。

---

## 6. 本场的方法教训

1. **报障先要调用点，别盲测**——这条上一场写过，本场又验证一次。用户贴出真实发布目录后，一步就确诊（服务端 5.5.6.27 vs 本机 5.5.8）。
2. **「取不到版本」有四种完全不同的成因**，别一上来怀疑库：①取不到（网络/404）②取到了但解析失败 ③取到了但版本不大于本机 ④宿主 `OnUpdateException` 注释掉导致全静默。本场是 ③ + ④。
3. **编译产物 ≠ 运行产物**。宿主工程钉 NuGet 3.5.1，运行目录里却是手工拷的 4.0.0.0。不比对 md5 就会得出错误结论（`md5sum` 三个 dll 一次看清）。
4. **`InvokeRequired` 不是万能守卫**：句柄未创建时它返回 false。跨线程归位要么保证句柄在 UI 线程建好，要么用 UI 调度器。
