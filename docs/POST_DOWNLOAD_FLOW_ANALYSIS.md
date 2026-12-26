# 文件下载后处理流程异常分析

> 版本: 3.3.5 | 分析日期: 2026-05-30 | 作者: LAW

---

## 1. 流程概览

文件下载完成后，后续中间件依次执行：

```
DownloadMiddleware → HashCheckMiddleware → DecompressMiddleware → UpgradMiddleware → StartUpgradMiddleware
       ↓                    ↓                      ↓                      ↓                      ↓
   下载ZIP包           SHA256校验            解压到临时目录        提取Upgrade.exe       启动升级器并自杀
```

---

## 2. HashCheckMiddleware — SHA256 校验

**文件:** `Middlewares/HashCheckMiddleware.cs`

**功能:** 对下载的升级包进行 SHA256 哈希校验。

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| 低 | 17 | `context.UpdateVersion` 可能为 null，直接访问 `.Hash` 会抛 `NullReferenceException` |
| 低 | 20 | `context.ZipFileName` 可能为 null，无前置校验 |
| 中 | 33 | `HashAlgorithmService.ComputeHash()` 文件被占用或路径不存在时，异常直接向上抛出，无 try/catch 包装，缺少有意义的错误信息 |
| 中 | 24-26 | Hash 校验失败时仅通过 `OnUpdateException` 委托回调传递，未向上抛出异常，管道层无法感知失败 |

---

## 3. DecompressMiddleware — 解压

**文件:** `Middlewares/CompressMiddleware.cs`
**相关文件:** `Common/Compress/ZipCompressionStrategy.cs`

**功能:** 将下载的压缩包解压到临时目录。

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| 中 | `CompressMiddleware.cs:20` | `GetTempDirectory()` 按日期生成目录名，**同一天内多次更新复用同一目录，旧内容不清理**，可能导致新旧补丁文件混合 |
| 中 | `CompressMiddleware.cs:26` | 解压失败时（ZIP 损坏、磁盘满），**已创建的 patchPath 临时目录不会清理**，残留部分解压文件 |
| 中 | `ZipCompressionStrategy.cs:157` | FileStream 以 `FileAccess.ReadWrite` 打开 ZIP 文件，但仅用于读取。权限过宽，杀毒软件扫描时可能因文件锁冲突导致打开失败，应改为 `FileAccess.Read` |
| 低 | `CompressMiddleware.cs:23` | 错误日志使用 `Console.WriteLine`，非控制台宿主下输出不可见，无法用于故障排查 |
| 低 | `ZipCompressionStrategy.cs:201-204` | 解压前检查 `File.Exists` 并删除同名文件，若目标文件正被其他进程使用，`File.Delete` 抛 `IOException` 但无明确错误提示 |

---

## 4. UpgradMiddleware — 提取 Upgrade.exe

**文件:** `Middlewares/UpgradMiddleware.cs`

**功能:** 从嵌入资源中提取 Upgrade.exe 到程序目录，或从解压目录复制 Upgrade 相关文件。

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| **高** | 28-36 | **FileStream 资源泄漏** — `fsSave`/`fsOpen` 使用 `Close()` 而非 `using` 语句包裹。若 `fsSave.Write` 抛出异常（磁盘满、权限不足），两个流都不会被关闭，文件句柄泄漏 |
| **高** | 28 | `new FileStream(filename, FileMode.Create)` 使用默认 `FileShare.Read`。若 Upgrade.exe 正被运行（升级器未退出），会因文件被占用抛出 `IOException`，整个升级流程失败且无回滚 |
| 中 | 30-33 | 使用 1KB 缓冲区循环复制嵌入资源。对于 AOT 编译的 Upgrade.exe（可能几十 MB），1024 字节/次的循环极其低效，应使用 `Stream.CopyTo()` |
| 中 | 51-59 | `File.Exists()` 检查和 `File.Delete()` 之间存在 **TOCTOU 竞态条件**，另一进程可能在检查和删除之间修改或删除该文件 |
| 低 | 41-47 | `upgradeFiles` 数组硬编码了文件名模式（`.exe`, `.dll`, `.config` 等），若 Upgrade 发布模式变更需同步修改此列表 |
| 低 | 56-57 | `File.SetAttributes` 后紧跟 `File.Delete`，若 Delete 因权限不足失败，会留下未删除的旧文件 |

---

## 5. StartUpgradMiddleware — 启动升级器

**文件:** `Middlewares/StartUpgradMiddleware.cs`

**功能:** 将新版本信息写入 `newVersionInfo.json`，启动 Upgrade.exe，然后终止当前进程。

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| **高** | 80 | **`Process.GetCurrentProcess().Kill()` 后进程终止，第 82-84 行的临时目录清理代码永远不会执行** — `Kill()` 导致进程立即终止，后续代码无法运行，临时目录永久残留 |
| **高** | 79-80 | **未验证 `Process.Start` 是否成功就直接自杀** — 若 Upgrade.exe 启动失败（文件损坏、权限不足），`Process.Start` 仍返回 Process 对象，主进程随即自杀，应用不可恢复 |
| **高** | 32-36, 57 | `newVersionInfo.json` 使用**相对路径**（`ProcessInfoFileName` 常量），`File.Exists`/`File.Delete`/`File.WriteAllText` 均基于当前工作目录而非 `context.AppPath`。若当前工作目录与 AppPath 不同（.NET Core 应用常见），文件会写错位置，Upgrade.exe 无法读取版本信息 |
| 中 | 71 | `UseShellExecute = true` 意味着 `Process.Start` 是异步启动，无法等待或检查进程是否成功启动。启动后立即 Kill 自身，若 Upgrade.exe 启动延迟或失败，应用处于不可恢复状态 |
| 中 | 56 | `context.UpdateVersion` 为 null 时，访问 `.StartAppCmd` 会触发 `NullReferenceException` |
| 中 | 70 | `appPath` 由 `Path.Combine(context.AppPath, context.UpgradName)` 构建，若 `UpgradName` 被污染存在路径注入风险（当前为硬编码，风险较低） |

---

## 6. UpgradApp — 升级执行器

**文件:** `AttnSoft.Upgrade/UpgradApp.cs`

**功能:** 被 Upgrade.exe 调用，执行文件替换、启动新应用。

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| **高** | 76-79 | `finally` 块无差别执行 `Process.GetCurrentProcess().Kill()`。**即使 `StartApp` 失败（异常被 catch 捕获），升级器仍自杀** — 新应用未启动，升级器已退出，应用完全不可用 |
| **高** | 74 | `Clear(Context.BackupPath)` 在 `Process.Start` **之后**执行。若新应用启动成功但随后崩溃，备份目录已被清理，**回滚机会丢失**。应在确认新应用稳定运行后再清理备份 |
| 中 | 41 | `File.Delete(localfilename)` 删除 `Version.json` 前未检查 `File.Exists`，文件不存在时抛 `IOException` |
| 中 | 42 | `File.Move(newfilename, localfilename)` 若 `newfilename` 不存在（前一步写入失败），抛 `FileNotFoundException`。异常传播到 `Program.Main` 的 catch 块，显示错误后 `Console.ReadKey()`，无窗口时用户看不到错误 |

---

## 7. StorageManager — 文件操作层

**文件:** `Common/FileBasic/StorageManager.cs`

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| 中 | 68-82 | `DeleteDirectory` 递归删除目录。若目录中有文件被占用，`File.Delete` 抛 `IOException` 导致方法失败。**已删除的文件不会恢复**，目录处于部分删除的不一致状态 |
| 中 | 84-114 | `GetAllFiles` 的 catch 块静默返回空列表。若某子目录因权限不足无法访问，返回值是空的，**调用方无法区分"目录为空"和"遍历失败"** |
| 低 | 56-66 | `GetTempDirectory` 同一天内返回相同路径，`Directory.Exists` 为 true 时不创建新目录，**也不会清理旧内容** |

---

## 8. BlackListManager — 黑名单管理

**文件:** `Common/FileBasic/BlackListManager.cs`

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| 低 | 16-20 | `_blackFileFormats`/`_blackFiles`/`_skipDirectorys` 为 static 字段，`AddBlackFileFormat`/`AddBlackFile`/`AddSkipDirectory` 方法**无锁修改**。多线程同时调用 `List<T>.Add` 可能引发 `InvalidOperationException` |
| 低 | 126 | `IsSkipDirectory` 使用 `directory.Contains(notBackup)` 做子串匹配。若目录名为 `my-app-backup`，会被 `app-` 误匹配。应使用 `StartsWith` 或精确匹配 |

---

## 9. LocalVerManager — 本地版本管理

**文件:** `Common/LocalVerManager.cs`

### 异常点

| 严重程度 | 行号 | 问题描述 |
|----------|------|----------|
| 低 | 46 | `SaveVersionInfo` 直接 `File.WriteAllText` 无异常处理。磁盘只读、权限不足时异常向上抛出，无重试机制 |
| 低 | 20-36 | `GetVersionInfo` 将结果缓存在 `versionInfo` 字段。若外部修改了 `Version.json`（如另一升级进程），缓存不会刷新 |

---

## 10. 跨中间件系统性问题

| 严重程度 | 问题描述 |
|----------|----------|
| **高** | **管道无全局异常处理** — `ApplicationBuilder.Build()` 构建的管道链中无 try/catch。任何中间件抛出未处理异常导致管道中断，已创建的临时资源（解压目录、提取的 Upgrade.exe）不会被清理 |
| **高** | **无事务/原子性保证** — Hash → 解压 → 复制 Upgrade.exe → 启动升级器，四步中任一步失败系统状态不一致。例如：解压成功但复制 Upgrade.exe 失败，临时目录存在但 Upgrade.exe 缺失 |
| **高** | **临时资源清理链脆弱** — 当前进程 Kill 后依赖 Upgrade.exe 清理 patch 目录和备份目录。若 Upgrade.exe 启动失败或被用户强制终止，临时文件和备份文件永远不会被清理 |
| **中** | **路径过长 (MAX_PATH)** — Windows 默认路径限制 260 字符。`GetTempDirectory()` 返回 `Path.GetTempPath() + generalupdate_{date}_patchs`，若应用目录很深，嵌套路径可能超限。未检测 `PathTooLongException` |
| **中** | **条件编译差异风险** — .NET Framework 使用 Framework 版本 Upgrade.exe，.NET Core+ 使用 AOT 版本。若构建时忘记将 AOT 版本添加为嵌入资源，`GetManifestResourceStream` 返回 null 走降级分支，但解压目录可能无 Upgrade 文件，导致 `Process.Start` 失败 |

---

## 11. 问题优先级总结

按严重程度排序，需优先处理的问题：

| 优先级 | 位置 | 问题 |
|--------|------|------|
| **P0** | `StartUpgradMiddleware.cs:79-80` | 未验证 Upgrade.exe 启动成功就自杀，应用可能不可恢复 |
| **P0** | `StartUpgradMiddleware.cs:80` | Kill 后的清理代码永不执行，临时目录永久残留 |
| **P0** | `StartUpgradMiddleware.cs:32-36,57` | newVersionInfo.json 使用相对路径，可能写错位置 |
| **P0** | `UpgradApp.cs:76-79` | finally 无差别自杀，StartApp 失败也自杀 |
| **P1** | `UpgradMiddleware.cs:28-36` | FileStream 资源泄漏，异常时句柄不释放 |
| **P1** | `UpgradMiddleware.cs:28` | Upgrade.exe 被占用时写入失败无回滚 |
| **P1** | `UpgradApp.cs:74` | 备份在新应用启动后就清理，回滚机会丢失 |
| **P1** | 全局 | 管道无全局异常处理，无原子性保证 |
| **P2** | `CompressMiddleware.cs:20` | 同一天临时目录复用，旧内容不清理 |
| **P2** | `CompressMiddleware.cs:26` | 解压失败时已创建的临时目录不清理 |
| **P2** | `ZipCompressionStrategy.cs:157` | FileStream FileAccess.ReadWrite 权限过宽 |
| **P2** | `StorageManager.cs:68-82` | DeleteDirectory 部分删除后不一致 |
| **P3** | `HashCheckMiddleware.cs:17` | UpdateVersion 可能为 null |
| **P3** | `BlackListManager.cs:126` | Contains 子串匹配过于宽松 |
| **P3** | `LocalVerManager.cs:20-36` | 缓存不刷新 |

---

*文档生成日期: 2026-05-30*
*项目版本: 3.3.5*
