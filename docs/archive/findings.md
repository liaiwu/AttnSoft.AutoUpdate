# 发现记录：4.0.0 日志重构

## 需求与约束
- 用户要求：Release 也要有日志；组件不得侵略宿主进程；逐个问题先给方案、同意后再改代码
- `AttnSoft.Upgrade`（Upgrade.exe）必须**零 NuGet 依赖**，靠 `<Compile Include>` Link 核心库源文件
- 核心库把两份 Upgrade.exe 作为 `EmbeddedResource` 嵌入，按 `#if NETFRAMEWORK` 选用
- 本机 NuGet 包路径 `D:\Program Files\.nuget\packages\`；AOT 需 self-contained

## 研究发现（都已实测，非推断）

### MEL 类型体系
- `Microsoft.Extensions.Logging.Abstractions` **不在** `Microsoft.NETCore.App` 共享框架内
  （只随 `Microsoft.AspNetCore.App` 附带）。零包引用的 net10.0 项目 `using Microsoft.Extensions.Logging`
  直接 CS0234。
- .NET 10 的 `ILogger` 只有三个成员，且**不继承** `ISupportExternalScope`：
  `Log<TState>(LogLevel, EventId, TState, Exception?, Func<TState,Exception?,string>)`、
  `IsEnabled(LogLevel)`、`IDisposable? BeginScope<TState>(TState) where TState : notnull`
- `LogLevel` 数值：Trace=0 … Critical=5、None=6
- MEL.Abstractions 8.0.0 的 .NET Framework 依赖组是 **4.6.2**，net461 上会吃 3 条
  "doesn't support net461 and has not been tested with it" 警告，并拖进 System.Memory/Buffers

### 包依赖传递（从 pack 出的 nupkg 里读到的）
| 目标框架 | 声明的依赖 | 消费者用 `LogLevel`/`ILogger` |
|---|---|---|
| net10.0 / net8.0 | MEL.Abstractions 10.0.0 | 自动获得，无需自己引 |
| net6.0 | MEL.Abstractions 8.0.0 | 同上 |
| .NETFramework4.6.1 | 只有 Newtonsoft.Json | 用组件 dll 内置的 shim |

### 为什么不能用 `#if NETFRAMEWORK` 替代 `HAS_MEL`
实测把 `MelShim.cs` 改成 `#if NETFRAMEWORK || NET10_0` 后，核心库 net10.0 报：
```
error CS0266: 无法将类型 "ILogger [MEL 10.0.0 的 dll]" 隐式转换为 "ILogger [MelShim.cs]"
```
外加满屏 CS0436（编译器优先用源码定义）。根因：**TFM 常量只能区分框架，区分不了项目**——
核心库 net10.0 有真 MEL，Upgrade.exe 的 net10.0 没有，两者共享同一个 `NET10_0`。

### 嵌入 exe 已陈旧（发布阻断）→ 已解决
`Upgrade/AOT/Upgrade.exe` 与 `Upgrade/Framework/Upgrade.exe` 都是 **7 月 29 日** 的产物
（最后一次改动是 commit `8a50424 更新Upgrade.exe`），不含本轮任何修复。旧 AOT 版在 Release 下
零日志，正是本次重构要解决的问题本身。

**2026-10-17 已重新生成并覆盖两份**：AOT 2665984→3108864、Framework 68608→71168 字节，
覆盖后核心库重编 223 警告 0 错误，两份新 exe 的日志行为均实测通过。

### net461 升级器缺 Newtonsoft（既有 bug）
`UpgradContext.cs:63` 在 `#if NETFRAMEWORK` 下走 `DefaultJsonConvert` → Newtonsoft，而
`UpgradMiddleware` 释放嵌入资源时只写 `Upgrade.exe` 一个文件（fallback 分支的文件列表也没有它）。
实测单独运行 net461 版 exe 会抛 `TypeInitializationException` → `FileNotFoundException:
Newtonsoft.Json, Version=13.0.0.0`。旧 exe 同样如此，只是过去 Release 无日志所以无人察觉。

## 变更影响
| 影响范围 | 原行为 | 新行为 | 风险 |
|----------|--------|--------|------|
| `UpdateLog.Sink` 类型 | `IUpdateLogger`（自定义） | `Microsoft.Extensions.Logging.ILogger` | net461 消费者若自引 MEL 包 → CS0433 撞名（用户已知并接受） |
| 日志级别类型 | `UpdateLogLevel` | `LogLevel`（含 `None`） | 4.0.0 未发布，零迁移成本 |
| 默认 sink 初始化 | 静态字段初始化器 | 惰性 `??=` | 自带 Sink 者不再被改 `Trace.AutoFlush` |
| `UseMicrosoftLogging` | 包装成 `MelUpdateLogger` | 直接 `Sink = factory.CreateLogger(category)` | `Category` 须在调用前设置 |
| Upgrade.exe 日志文件 | `upgrade_{yyyyMMdd}.log` | 单个 `upgrade.log` 追加 | 不轮转（用户接受） |
| 日志初始化失败 | 抛出并跳过 `StartInstall()` | 回退 TEMP 并记录原因，安装继续 | Release 回归已消除 |
| `AttnSoft.Upgrade` 目标框架 | 仅 net10.0 | net461;net10.0，`PublishAot` 条件化 | net461 版需安装目录已有 Newtonsoft.Json.dll |

## 技术决策
| 决策 | 理由 |
|------|------|
| shim 只含 `LogLevel`/`EventId`/`ILogger` 三个类型 | `ILogger` 不继承 scope 那一套，其余类型一概不实现 |
| shim 按 .NET 10 签名（含 `where TState : notnull`） | 与真 MEL 逐字一致，消费者实现类才能跨框架复用 |
| `HAS_MEL` 由核心库在非 net461 目标定义 | Upgrade.exe 不定义 → 自动用 shim，零依赖得以保留 |
| 文档放 `docs/LOGGING.md`，README 只留入口 | 项目已有 `docs/` 规范，`CLAUDE.md` 已加索引行 |

## 待决问题

### 已消解（2026-10-17）
- ~~是否用 Release 产物覆盖 `Upgrade/Framework/Upgrade.exe`~~ → 用户确认覆盖，已执行
- ~~AOT publish 需用户在 VS 开发者命令提示符执行~~ → **原判定是误判**。`vswhere.exe` 装在
  `C:\Program Files (x86)\Microsoft Visual Studio\Installer\`，只是不在 PATH；同行
  `export PATH` 后普通 Git Bash 里 publish 直接成功。已写入全局 CLAUDE.md

### 仍待处理
- **git commit**：全部改动（含两份二进制 exe）仍在工作区，零提交
- **提交范围**：未追踪项混着两类——`Test/`（Semi.Avalonia / Server / WinAppClient，真实示例项目）
  与 `.full-review/`（review 报告产物，含 `state.json`），后者现有 `.gitignore` 未覆盖，
  提交前要决定是入库还是忽略
- **归档**：任务已 done，`docs/active/` 三件套尚未移到 `docs/archive/`

## 2026-10-18 审计：目录跳过口径

临时探针（`ProjectReference` 核心库，跑完已删）实测三条路径的真实计数，磁盘各 3 个文件：

| 场景 | `Compare`/`ReadFileNode` | `GetAllFiles` | `Backup`/`CopyDirectory` |
|------|--------------------------|---------------|--------------------------|
| A 安装路径含 `app-`（`…\build\app-test\MyApp`） | 1 | 1 | **3** |
| B `upgrade_logs` 在第二层（`data\upgrade_logs\`） | 2 | **3** | 2 |
| C `upgrade_logs` 在第一层（对照） | 2 | 2 | 2 ✅ |

六个消费点的口径：`BlackListManager.cs:127` 与 `StorageManager.cs:252` 按**完整路径**子串、逐层；
`StorageManager.cs:111`（`GetAllFiles`）按完整路径子串但**仅第一层**（私有递归 `GetAllfiles:130`
不接收 `skipDirectorys`）；`StorageManager.cs:170`（`Backup`）按**叶子目录名**子串、逐层；
`StorageManager.cs:200`（`Restore`）无过滤且**全仓无调用方**。

**两条裁定（均「不改」）**：完整路径匹配 —— 「`_skipDirectorys` 规则高于安装路径」；
仅第一层 —— 设计原意。故 A、B 两行的分叉都是预期行为。`CopyDirectory:170` 的叶子名口径
用户未表态，实测无危害（多备份，不损坏数据；`app-{ver}` 靠叶子名仍命中）。

**推翻了自己的一个错判**：原以为 `DifferentialCore.cs:182` 把扩展名当路径传给 `IsBlacklisted`
是 bug（以为 `Path.GetExtension(".patch")` 返回空串）。实测 .NET 返回 `".patch"`，
`IsBlacklisted(".patch") = True`，行为正确。教训：`Path.GetExtension` 对「整串就是扩展名」的
返回值与直觉相反，必须实测。

## 2026-10-18 研究：删除清单机制（`generalupdate_delete_files.json`）

**产生**：`DifferentialCore.Clean(旧版, 新版, patchPath)` → `StorageManager.Except(旧, 新)`
按 `RelativePath` 取「旧版有、新版无」→ 非空则写 JSON（`DifferentialCore.cs:68-74`）。
**`Clean` 全仓无调用方，示例与 README 零提及** —— 是留给打包侧自调的 public API。
没有开关：`HandleDeleteList:128-130` 只看 patch 目录里有没有这个文件名，有就删。

**执行**（`DifferentialCore.cs:141`）：`oldFiles.Where(old => deleteFiles.Any(del =>
del.Hash.SequenceEqual(ComputeHash(old.FullName))))` → `SetAttributes(Normal)` + `File.Delete`。
**只认 Hash，不认路径**：JSON 里的 `RelativePath`/`Name`/`FullName`/`Path`/`Id` 匹配时一个都不读
（`FullName`/`Path` 是打包机绝对路径，`FileNode` 无 `[JsonIgnore]`，原样进包）。

四条实际约束：
1. 内容寻址不看位置 —— 客户端任意位置哈希命中即删；本地改过的文件哈希不同，永远删不掉。
2. **哈希大小写敏感，与全仓其他地方不一致** —— `SequenceEqual` 是 Ordinal 逐字符，
   `ComputeHash` 用 `"x2"` 恒小写；而 `HashCheckMiddleware:34` 与 `FileNode.Equals` 都用
   `OrdinalIgnoreCase`。手写/第三方清单用大写十六进制 → **静默删不掉任何东西，无日志**。
3. `.json/.zip/.rar/.tar/.patch/.pdb` 进不了清单 —— `Except`→`ReadFileNode:235` 先过 `IsBlacklisted`。
4. 删除发生在打补丁**之前**（`:94` 删、`:95` 重扫），失败时 `Rollback` 只还原 `installfiles`
   （打过补丁的文件），**被删的文件不在回滚范围内**；备份目录 `app-{旧版本}` 仍在
   （`UpgradApp.cs:81` 只在成功启动后才清），数据不丢但不自动还原。

## 2026-10-18 深度分析：`Dirty` 同名错配 —— 补丁打到错误文件上（损坏级，待大修）

> 结论先行：这是本轮审计里唯一会**静默产出损坏二进制**的问题，且所有兜底（异常检测、回滚、备份）
> 在这一路径上全部失效。用户裁定「在适当时候进行大修」，不在当前 P0 逐条处理范围内。

### 1. 机制：配对判定只看文件名

`DifferentialCore.Dirty(appPath, patchPath, backupDirectory)` 的核心循环 `:96-106`：

```csharp
foreach (FileInfo oldFile in oldFiles2)          // 客户端现存文件，GetAllFiles 拍平的全树列表
{
    var findFile = patchFiles.FirstOrDefault(f =>
        Path.GetFileNameWithoutExtension(f.Name).Replace(PATCH_FORMAT, "").Equals(oldFile.Name));

    if (findFile != null && string.Equals(Path.GetExtension(findFile.FullName), PATCH_FORMAT))
    {
        await DirtyPatch(oldFile.FullName, findFile.FullName);
        installfiles.Add(findFile.FullName);
    }
}
```

`patchFiles` = `GetAllFiles(patchPath, skipDirectory)`，是**整棵补丁目录树拍平**的结果。
判定式 `Path.GetFileNameWithoutExtension(f.Name).Replace(".patch","").Equals(oldFile.Name)`
**只含文件名，不含任何目录信息**。`string.Equals(string)` 是 Ordinal 大小写敏感。

### 2. 补丁包本来是镜像目录结构的（生成侧证明）

`Clean` 用 `GetTempDirectory:120` 决定补丁落点：

```csharp
var tempPath = file.FullName.Replace(targetPath, "")          // \x86\a.dll
    .Replace(Path.GetFileName(file.FullName), "")             // \x86
    .Trim(Path.DirectorySeparatorChar);                       // x86
var tempDir = string.IsNullOrEmpty(tempPath) ? patchPath : Path.Combine(patchPath, tempPath);
```

所以应用有 `x86\a.dll`、`x64\a.dll`，补丁包就是 `patchPath\x86\a.dll.patch`、
`patchPath\x64\a.dll.patch`。**目录信息在生成时是完整的，消费时被丢弃。**

### 3. 错配推演（含枚举顺序）

`GetAllFiles` 先返回顶层文件，再按 `DirectoryInfo.GetDirectories()` 顺序（NTFS 上通常字母序）
逐个递归，且递归用的私有 `GetAllfiles:130` 不再排序。于是：

| 列表 | 顺序 |
|------|------|
| `patchFiles` | `…` → `x64\a.dll.patch` → `x86\a.dll.patch` → `…` |
| `oldFiles2` | `…` → `x64\a.dll` → `x86\a.dll` → `…` |

- `oldFile = x64\a.dll` → `FirstOrDefault` 命中 `x64\a.dll.patch` ✅
- `oldFile = x86\a.dll` → `FirstOrDefault` **从头重扫**，第一个名字匹配的仍是 `x64\a.dll.patch` ❌

结果：`DirtyPatch(<app>\x86\a.dll, <patch>\x64\a.dll.patch)` —— 把 x64 的增量应用到 x86 的基线上。
**第二个及之后所有同名文件全部错配。**

### 4. 为什么不会报错：BSDIFF40 没有基线校验

`BinaryHandler` 是 BSDIFF40 的忠实移植。补丁头 `:246-282` 只有 magic + `controlLength` +
`diffLength` + `newSize`，**不含基线文件的任何校验和或长度**。校验仅两处：
`signature != c_fileSignature` 与三个长度为负。控制三元组本来就是按正确的 new 文件生成的，
对 `newSize` 天然自洽，所以 `:320`、`:351` 的 sanity-check 一定通过。

更关键的是 `:335-342`：

```csharp
int availableInputBytes = Math.Min(actualBytesToCopy, (int)(input.Length - input.Position));
ReadExactly(input, oldData, 0, availableInputBytes);
for (int index = 0; index < availableInputBytes; index++) newData[index] += oldData[index];
output.Write(newData, 0, actualBytesToCopy);      // 注意：写的是 actualBytesToCopy
```

基线比补丁预期的短时，读多少算多少、**差额不报错**，仍按 `actualBytesToCopy` 整块写出。
（基线短到 `input.Length - input.Position` 为负时会在 `ReadExactly` 抛
`ArgumentOutOfRangeException`——所以「会抛」只是少数形态。）

x86 与 x64 的同一个库大小几乎相同 → 走的是「不抛异常、正常写完」这条路。

### 5. 后果链：覆盖 → 报告成功 → 删备份

`BinaryHandler.Dirty:375-377` 在写完后：

```csharp
File.SetAttributes(_oldfilePath, FileAttributes.Normal);
File.Delete(_oldfilePath);
File.Move(_newfilePath, _oldfilePath);
```

**原文件被删，垃圾产物顶上**：长度正确、内容错误、无异常、事后无任何校验。然后：

1. `Dirty` 不抛异常 → `DirtyUnknow` 照常执行；
2. `UpgradApp.StartInstall:40-47` → `Clear(patchPath)`、`newVersionInfo.json` 覆盖 `Version.json`；
3. `StartApp():68` 启动损坏的主程序；
4. `StartApp():81` `Clear(Context.BackupPath)` —— **备份目录被删**，手动恢复路径也没了。

最终用户看到「升级成功」，下次启动才崩，且无备份可回。

### 6. 独立缺陷：`Rollback` 整体失效（读代码得出，**未实测**）

与同名错配无关，但它是这条路径上唯一的兜底，所以一并记录。

`installfiles.Add(findFile.FullName)` 存的是**补丁文件路径**。`Rollback:213-221`：

```csharp
string targetFileName = file.Replace(patchPath, "").TrimStart(Path.DirectorySeparatorChar);
//   → "x64\a.dll.patch"     ← 没有剥掉 .patch 后缀
string targetPath  = Path.Combine(appPath, targetFileName);        // <app>\x64\a.dll.patch
string backupFile  = Path.Combine(backupDirectory, targetFileName);// <bak>\x64\a.dll.patch
File.Copy(backupFile, targetPath, overwrite: true);
```

备份目录由 `BackupMiddleware` 从 `appPath` 拷来，只含应用文件，**不可能有 `.patch`**。
`File.Copy` 抛 `FileNotFoundException`，被 `:224` 的空 `catch { }` 吞掉。
**推论：任何补丁失败场景下回滚都是空操作。** 需实测确认后再定修法。

另外 `DirtyPatch:159` 的临时产物 `{GetRandomFileName()}_{文件名}` 在失败时留在应用目录里，
`DirtyUnknow` 会把它当成「应用没有的新文件」拷进 `list`，无人清理。

### 7. 触发条件（三条同时成立）

1. 同一文件名出现在 ≥2 个子目录；
2. 两处**都**发生变化（都生成了 `.patch`）；
3. 枚举顺序让第二个文件先撞上别处的同名补丁。

第 1 条在 .NET 应用里很常见：`x86`/`x64`、`runtimes\win-x64`/`runtimes\linux-x64`、
`Plugins\a.dll` + `Lib\a.dll` —— 都是 NuGet 原生包的典型布局。

### 8. 修法方向

- `patchFiles` 按「相对 `patchPath` 的路径去掉 `.patch`」建 `Dictionary`，`oldFile` 按
  「相对 `appPath` 的路径」查。两侧布局本就镜像，键天然对齐，与 P0-4 里
  `StorageManager.Compare` 改用 `RelativePath` 是同一思路。
- `Clean:48` 的 `FirstOrDefault(i => i.Name.Equals(file.Name))` 顺带换成同一个键。
  那处 `:54` 有 `RelativePath` 全等兜底，最坏退化成整文件复制，**不损坏数据**，属对齐而非救火。
- `.Replace(PATCH_FORMAT, "")` 是「替换所有出现位置」，不是「去掉结尾」。
  应改成只剥结尾，否则 `x.patch.dll.patch` 会被削成 `x.dll`，跨名错配。

### 9. 大修应一并处理的关联项

| 项 | 位置 | 问题 |
|----|------|------|
| 基线校验缺失 | `BinaryHandler.Dirty` | BSDIFF40 无基线校验，应在应用补丁**前**比对 `oldFile` 的哈希（哈希可从 `Clean` 侧写入补丁头或清单） |
| 事后无校验 | `BinaryHandler.Dirty:375-377` | 覆盖原文件后不验证产物，建议产出后算哈希比对清单声明值再决定是否替换 |
| 备份过早删除 | `UpgradApp.cs:81` | 启动主程序后立即删备份；损坏产物也会走到这一步。至少应留到下次启动确认，或保留 N 份 |
| 回滚失效 | `DifferentialCore.cs:213` | 见第 6 节 |
| 被删文件不在回滚范围 | `:94` 与 `Rollback` | 删除发生在打补丁前，`installfiles` 不含被删文件 |
| 临时产物残留 | `DifferentialCore.cs:159` | 失败时 `{random}_a.dll` 留在应用目录并被 `DirtyUnknow` 收编 |

## 2026-10-18 实测：`HttpClient` 把超过 `Content-Length` 的响应体静默截断

临时探针（`TcpListener` 手工构造响应，`ProjectReference` 核心库，跑完已删）实测
`FileDownloader.DownloadFileAsync`（net10.0 的 `HttpClient` 路径）：

| 场景 | 声明 `Content-Length` | 实发 | 落盘 | 结果 |
|------|----------------------|------|------|------|
| 超出 + `Connection: close` | 10 | 300 | **10** | 未抛异常 |
| 超出 + keep-alive | 10 | 300 | **10** | 未抛异常 |
| 半包 | 1000 | 300 | −1（已清理） | `HttpIOException: The response ended prematurely, with at least 700 additional bytes expected.` |
| 对照 | 300 | 300 | 300 | 未抛异常 |

**实测事实：`HttpClient` 在已知 `Content-Length` 时把响应流截断到声明长度，多出的字节根本到不了
文件，且不抛异常。** `Connection: close` 与 keep-alive 表现一致。推论：

- 截断发生在 `HttpClient` 的帧解析层，在 `contentStream.ReadAsync` 返回 0 之前，
  应用侧看不到任何差异 —— 循环结束时 `totalBytesRead == totalBytes` 恒成立。
  所以「比较已下载字节与声明值」这类检测是死代码，**警告也永远不会触发**。
- 反方向（声明多、实发少）已由传输层 `HttpIOException` + D-1 的 rethrow + `TryDeletePartial`
  覆盖，实测确认。
- net461 的 `WebClient` 版未实测（同一套 `HttpWebRequest` 栈，行为应一致），仅确认其
  `catch` 已 rethrow 且带 `TryDeletePartial`。

### 结论：需求不成立，`HttpClient`/`WebClient` 都不动

用户一度决策「超过长度要能正常下载、不截断」，我为此评估过换传输层的三条出路
（外部 `curl.exe --ignore-content-length`、libcurl 绑定、自写 `TcpClient`+`SslStream` 读到 EOF）。
经用户追问「两种下载方式到底存在什么问题」后回头质疑需求本身，三条都不成立，**出路一并作废**：

1. **声明 10 实发 300 是服务端违反 HTTP。** `Content-Length` 按规范就是这一响应的字节数边界，
   .NET 以它为界是守规范，违约的是服务器。静态文件服务器（IIS / Kestrel / nginx / OSS 签名 URL）
   按实际文件大小算 `Content-Length`，不会报小。
2. **超出的字节按 HTTP 语义不属于这个资源** —— 它是下一个 pipelined 响应的开头，或是垃圾。
   所以「全部收下」与「保证更新文件的正确性」目标相反，是往包尾拼外来字节。
3. **即使真截断也拦得住。** zip 的中央目录（EOCD）在文件**末尾**，任何截断都破坏它，
   `ZipCompressionStrategy.cs:156` 的 `new ZipArchive(...)` 直接抛 `InvalidDataException`，
   `:191-195` 原样 rethrow → 升级失败。有 `Hash` 更早，在 `HashCheckMiddleware` 就拦下。
   **不会装坏包。**

### 撤回一句写过头的话

本节早先写过「服务端配错 `Content-Length` → 客户端拿到截断包 → 无异常无警告 → 静默产出截断包」。
前半句对（**下载这一步**确实静默），后半句错——整条管道不静默，`Decompress` 拦得住。
因此「这给 P0-2 增加了一条不依赖攻击者的现实理由」那个论据**不成立**，一并撤回。
P0-2 的取舍回到它原本的论证上。

### 教训

给方案前先问两句：**这个场景在真实部署里怎么发生**、**下游拦不拦得住**。
两个问题都答不上来就摆出「换传输层」的代价清单，等于把不成比例的事做成待办。
