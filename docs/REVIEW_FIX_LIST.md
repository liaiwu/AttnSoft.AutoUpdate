# AttnSoft.AutoUpdate 代码审查问题清单

> **审查日期**: 2026-05-29
> **版本号**: 3.3.5
> **审查范围**: 整个代码库（核心库 + 升级执行器 + 示例项目）
> **问题总数**: 113 项（Critical 16, High 29, Medium 38, Low 28）

---

## P0 — Critical（必须立即修复）

### 安全类

| # | 问题 | 文件 | 行号 | CWE | CVSS | 状态 |
|---|------|------|------|-----|------|------|
| P0-1 | SSL 证书验证被无条件禁用 `=> true`，MITM 攻击可注入恶意更新包 | `UpdateContextExtensions.cs` | 27-28, 74-75 | CWE-295 | 9.8 | ☐ 待修复 |
| P0-2 | 无密码学签名验证，SHA-256 哈希由同一不可信服务器提供，可绕过 | 架构设计缺陷 | — | CWE-345 | 9.1 | ☐ 待修复 |
| P0-3 | Zip Slip 漏洞，解压含 `..` 路径的条目可写入任意目录 | `ZipCompressionStrategy.cs` | 163-179 | CWE-22 | 7.5 | ✅ 已修复 |
| P0-4 | 服务端控制的 StartAppCmd 直接用于 Process.Start()，可执行任意程序 | `UpgradApp.cs` / `WindowsStrategy.cs` | 55 / 100 | CWE-78 | 8.1 | ✅ 已修复 |
| P0-5 | AppSecretKey 通过字符串拼接传输，SSL 已禁用，明文暴露 | `UpdateContextExtensions.cs` | 85 | CWE-319 | 7.4 | ☐ 待修复 |
| P0-6 | 下载 URL 不强制 HTTPS | 全局 | — | CWE-319 | 6.5 | ☐ 待修复 |

### 代码质量类

| # | 问题 | 文件 | 行号 | 状态 |
|---|------|------|------|------|
| P0-7 | Rollback 空 catch 块，回滚失败静默吞没异常，可能导致应用损坏 | `DifferentialCore.cs` | 207-227 | ☐ 待修复 |
| P0-8 | BlackListManager.SkipDirectorys 可变性 Bug，public 字段可被外部篡改 | `BlackListManager.cs` | 49 | ✅ 已修复 |
| P0-9 | LocalVerManager.GetVersionInfo() 路径 Bug，从 CWD 而非 AppPath 读取 | `LocalVerManager.cs` | 28-30 | ✅ 已修复 |

### 性能类

| # | 问题 | 文件 | 行号 | 状态 |
|---|------|------|------|------|
| P0-10 | BinaryHandler 将整个文件读入内存，峰值 5x 文件大小（大文件可能 OOM） | `BinaryHandler.cs` | 43-44 | ⏸ 暂缓（仅 Clean 服务端方法存在，Dirty 客户端已流式处理） |
| P0-11 | BZip2InputStream 逐字节读取，3-5x 性能损耗 | `BZip2InputStream.cs` | 173-192 | ⏸ 暂缓（已知问题，考虑更换 SharpZipLib） |
| P0-12 | FileTree BST 在顺序 ID 下退化为链表，O(n²) | `FileTree.cs` | 31 | ☐ 待修复 |
| P0-13 | HashEquals 使用 SequenceEqual 逐字符比较字符串 | `HashAlgorithmService.cs` | 24 | ☐ 待修复 |

### 流程类

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P0-14 | 零 CI/CD 流水线 | 无自动化构建/测试/发布 | ☐ 待修复 |
| P0-15 | 无任何签名（强名称/Authenticode/NuGet） | 对于自更新库是严重信任缺失 | ☐ 待修复 |
| P0-16 | 零自动化测试 | 整个代码库无任何测试覆盖 | ☐ 待修复 |

---

## P1 — High（下次发布前修复）

### 代码重复

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P1-1 | VersionInfo 类通过 #if 完整重复定义（~130 行） | `VersionInfo.cs` | ✅ 已修复（通过伪 JsonPropertyNameAttribute 类消除重复） |
| P1-2 | FileDownloader 类在两文件中完全重复 | `HttpClientDownloader.cs` / `WebClientDownloader.cs` | ☐ 待修复 |
| P1-3 | DefaultJsonConvert 类通过 #if 完整重复（89 行） | `DefaultJsonConvert.cs` | ☐ 待修复 |

### 资源泄漏

| # | 问题 | 文件 | 行号 | 状态 |
|---|------|------|------|------|
| P1-4 | UpgradMiddleware 流未使用 using 语句，异常时资源泄漏 | `UpgradMiddleware.cs` | 23-37 | ☐ 待修复 |

### 安全

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P1-5 | 无 Zip Bomb 攻击防护 | `ZipCompressionStrategy.cs` | ✅ 已修复 |

### 架构

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P1-6 | Strategy 模式为死代码，LinuxStrategy 为空类 | `Strategys/` 文件夹被 `<Compile Remove>` | ☐ 待修复 |
| P1-7 | GeneralUpdate vs AttnSoft 命名空间混乱 | 两个命名空间并存 | ☐ 待修复 |

### 框架/最佳实践

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P1-8 | AOT 项目声明 net10.0 但 obj/ 含 net9.0 产物 | `AttnSoft.Upgrade.csproj` | ☐ 待修复 |
| P1-9 | PackageLicenseUrl 已弃用，应使用 PackageLicenseExpression | `AttnSoft.AutoUpdate.csproj` | ☐ 待修复 |
| P1-10 | .gitignore 包含 `/.github`，阻止 CI 配置文件提交 | `.gitignore:197` | ☐ 待修复 |
| P1-11 | 版本不一致 - 库声明 3.3.5 但示例引用 3.3.4 | `ConsoleUpdate.csproj` | ☐ 待修复 |

---

## P2 — Medium（下个迭代计划）

### 功能缺陷

| # | 问题 | 文件 | 行号 | 状态 |
|---|------|------|------|------|
| P2-1 | DecompressMiddleware 包含 Console.ReadKey() 会阻塞非控制台应用 | `CompressMiddleware.cs` | ✅ 已修复 |
| P2-2 | UpgradContext 命令行参数解析无边界检查，可能 IndexOutOfRange | `UpgradContext.cs` | 19-34 | ☐ 待修复 |
| P2-3 | StartUpgradMiddleware.Kill() 后清理代码永远不会执行 | `StartUpgradMiddleware.cs` | 67-72 | ☐ 待修复 |
| P2-4 | GetUpdateVersion 第 87 行提前返回 null 的逻辑 Bug | `UpdateApp.cs` | 87 | ✅ 已修复（非bug，return null 改为 break 提升可读性） |

### 性能

| # | 问题 | 文件 | 行号 | 状态 |
|---|------|------|------|------|
| P2-5 | 下载缓冲区仅 10KB | `HttpClientDownloader.cs` | 43 | ☐ 待修复 |
| P2-6 | UpgradMiddleware 使用 1KB 缓冲区 | `UpgradMiddleware.cs` | 30 | ☐ 待修复 |
| P2-7 | DifferentialCore 使用 Task.Run + 同步 I/O | `DifferentialCore.cs` | 167-206 | ☐ 待修复 |
| P2-8 | StorageManager.ReadFileNode 逐个文件计算 SHA256（无并行，无优化） | `StorageManager.cs` | 217-252 | ☐ 待修复 |
| P2-9 | ZipCompressionStrategy 解压时未并行处理 | `ZipCompressionStrategy.cs` | 153-180 | ☐ 待修复 |

### 架构

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P2-10 | Compile Include 链接而非项目引用 | 维护隐患 | ☐ 待修复 |
| P2-11 | CreateBuilder 硬编码管道顺序，不可插入自定义中间件 | 扩展性差 | ☐ 待修复 |
| P2-12 | UpdateContext 违反 SRP | 配置+状态+事件混合 | ☐ 待修复 |
| P2-13 | FileDownloader 不可注入 | 违反依赖倒置 | ☐ 待修复 |
| P2-14 | 文件 IPC 无原子性 | 可能丢失 newVersionInfo.json | ☐ 待修复 |
| P2-15 | 无 Upgrade.exe 错误回传机制 | 升级失败无法感知 | ☐ 待修复 |
| P2-16 | BlackListManager 可变静态单例 | 交叉污染风险 | ☐ 待修复 |
| P2-17 | FileNode BST+DTO 双重职责 | 设计不纯 | ☐ 待修复 |
| P2-18 | #if NETFRAMEWORK 在 7+ 文件中出现 | 维护负担 | ☐ 待修复 |

### 安全

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P2-19 | newVersionInfo.json 非原子写入，进程间竞争 | `StartUpgradMiddleware.cs` | ☐ 待修复 |
| P2-20 | Process.Kill() 非优雅关闭 | `StartUpgradMiddleware.cs:68` | ☐ 待修复 |
| P2-21 | StorageManager.GetAllFiles() 空 catch 返回空列表 | `StorageManager.cs` | ☐ 待修复 |

### 文档

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P2-22 | 安全文档完全缺失 | 有 SSL 绕过等严重问题但无文档 | ☐ 待修复 |
| P2-23 | README 框架支持声明不准确 | 实际跳过 net5.0 和 net7.0 | ✅ 已修复（2026-10-19，表已同步为 `net461;net6.0;net8.0;net10.0` 并补 NU1202 说明） |
| P2-24 | 无变更日志 (Changelog) | 版本历史仅存在于 git log | ☐ 待修复 |
| P2-25 | 公共 API 缺少 XML 文档 | 大量属性无文档 | ☐ 待修复 |
| P2-26 | 无故障排查指南 | 用户遇到升级失败时无指引 | ☐ 待修复 |
| P2-27 | 服务端配置文档不完整 | 未说明所有 VersionInfo 字段含义 | ☐ 待修复 |

### 框架

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P2-28 | Stream.ReadAsync/WriteAsync(byte[],int,int) 在 .NET 9+ 已过时 | 多处 | ☐ 已修复 |
| P2-29 | 依赖锁定在 9.0.0 但目标为 net10.0 | `AttnSoft.AutoUpdate.csproj` | ☐ 已修复 |
| P2-30 | nullable 不一致：Url/UpdateLogUrl 声明非空但默认为 null | `VersionInfo.cs` | ☐ 待修复 |
| P2-31 | 手动 JSON 字符串拼接而非使用 JsonSerializer | `UpdateContextExtensions.cs:85` | ☐ 待修复 |
| P2-32 | net6.0-windows 启用 WinForms 但 UI 文件被排除 | `AttnSoft.AutoUpdate.csproj` | ☐ 待修复 |

---

## P3 — Low（跟踪在待办列表）

### 代码质量

| # | 问题 | 位置 | 状态 |
|---|------|------|------|
| P3-1 | 死代码（注释掉的代码块散布多处） | ApplicationBuilder.cs, UpdateApp.cs 等 | ✅ 已修复 |
| P3-2 | Directorys 拼写错误（应为 Directories） | VersionInfo.cs, BlackListManager.cs, BackupMiddleware.cs | ☐ 待修复 |
| P3-3 | LinuxStrategy 空子类 | `LinuxStrategy.cs` | ☐ 待修复 |
| P3-4 | 缺少 ConfigureAwait(false) | 核心库中间件 | ✅ 已修复（2026-10-18，29 处 await 全加；另在 `StartUpdateAsync` 加 `Task.Run` 交棒线程池，net461 的 `WebClient` 投递一并解决） |
| P3-5 | CompressionService/HashAlgorithmService 使用静态策略（不可替换） | 两处 | ☐ 待修复 |
| P3-6 | ApplicationBuilder.Build() 每次重建管道 | `ApplicationBuilder.cs:70-78` | ☐ 待修复 |
| P3-7 | ConsoleLogger 实现了 ILogger 但从未被使用 | `LoggerFactory.cs` | ☐ 待修复 |
| P3-8 | ApplicationServiceCollection 继承 ServiceCollection 但无差异 | `ApplicationServiceCollection.cs` | ☐ 待修复 |

### 最佳实践

| # | 问题 | 文件 | 状态 |
|---|------|------|------|
| P3-9 | 未使用 Stream.CopyTo() | `UpgradMiddleware.cs` | ✅ 已修复 |
| P3-10 | Equals() 可使用模式匹配简化 | `FileNode.cs` | ☐ 待修复 |

### 安全

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P3-11 | 二进制差分补丁应用后未验证 | DifferentialCore.cs | ☐ 待修复 |
| P3-12 | 更新验证 API 无速率限制 | Examples/Server/Program.cs | ☐ 待修复 |

### 文档

| # | 问题 | 说明 | 状态 |
|---|------|------|------|
| P3-13 | 无迁移指南 | AOT 编译切换、JSON 库变更无迁移说明 | ☐ 待修复 |
| P3-14 | 内部文档优秀 | docs/PROJECT_ANALYSIS.md 质量很高 | ✓ 良好 |
| P3-15 | CLAUDE.md 有效 | 开发者引导文件质量良好 | ✓ 良好 |

---

## 推荐修复计划

### 第一阶段：紧急修复（1-2 天）

这些修复影响小、风险高，应优先处理：

1. **[P0-1] 修复 SSL 验证** — 默认启用证书验证，提供可选关闭开关
2. **[P0-7] 修复 Rollback 空 catch** — 至少记录日志并重新抛出异常
3. **[P0-3] 修复 Zip Slip** — 验证解压路径不在目标目录外
4. **[P0-9] 修复 LocalVerManager 路径 Bug** — 使用 fileFullName
5. **[P0-8] 修复 BlackListManager 可变性** — 改为属性而非字段

**预估工作量**: 1-2 天 | **影响**: 消除最严重的安全和功能风险

### 第二阶段：质量改进（1 周）

6. **[P1-1~3] 合并重复类** — VersionInfo、FileDownloader、DefaultJsonConvert 各合并为单文件
7. **[P1-4] 修复资源泄漏** — UpgradMiddleware 使用 using 语句
8. **[P0-4] 验证 StartAppCmd** — 限制为当前目录下的可执行文件
9. **[P1-5] 添加 Zip Bomb 防护** — 限制解压比
10. **[P1-6] 移除死代码** — Strategys 文件夹、注释掉的代码
11. **[P2-1] 移除 Console.ReadKey()** — 从 DecompressMiddleware
12. **[P0-13] 修复 HashEquals** — 使用 string.Equals 替代 SequenceEqual
13. **[P1-10] 修复 .gitignore** — 移除 `/.github`

**预估工作量**: 3-5 天 | **影响**: 消除 High 级别问题

### 第三阶段：性能优化（3-5 天）

14. **[P0-11] 优化 BZip2InputStream** — 缓冲读取替代逐字节
15. **[P0-12] 替换 FileTree BST** — 使用 Dictionary
16. **[P0-10] 添加 BinaryHandler 内存保护** — 大文件回退到全量复制
17. **[P2-5] 增大下载缓冲区** — 10KB → 64KB
18. **[P2-6] 使用 Stream.CopyTo()** — UpgradMiddleware
19. **[P2-7] 转换 DifferentialCore 为真异步**

**预估工作量**: 3-5 天 | **影响**: 显著改善更新性能

### 第四阶段：测试覆盖（1-2 周）

20. **[P0-16] 创建测试项目** — xUnit 测试项目
21. **编写回归测试** — LocalVerManager、GetUpdateVersion Bug
22. **安全测试** — Zip Slip、哈希验证
23. **集成测试** — 备份/恢复、完整更新流程

**预估工作量**: 1-2 周 | **影响**: 建立质量保障基础

### 第五阶段：架构改进（1 个月）

24. **[P0-2] 引入签名验证** — 支持代码签名验证更新包
25. **[P2-12] 拆分 UpdateContext** — UpdateOptions + UpdateContext
26. **[P2-13] 注入 FileDownloader** — IFileDownloader 接口
27. **[P1-7] 统一命名空间** — 废弃 GeneralUpdate 前缀
28. **[P2-17] 分离 FileNode** — 数据模型与 BST 操作分离

**预估工作量**: 2-4 周 | **影响**: 长期架构健康

### 第六阶段：CI/CD（1 周）

29. **[P0-14] 建立 GitHub Actions** — 构建、测试、发布
30. **[P0-15] 配置签名** — 强名称 + NuGet 包签名
31. **添加安全扫描** — CodeQL / Dependabot
32. **[P2-24] 创建 CHANGELOG.md**

**预估工作量**: 1 周 | **影响**: 自动化质量保障

---

## 攻击链分析

```
P0-1 (SSL 绕过)
    → 攻击者对版本检查请求执行 MITM
        → 攻击者返回伪造的 VersionInfo（恶意 URL + 哈希）
            → P0-2 (无签名验证) 使哈希校验通过
                → P0-6 (不强制 HTTPS) 允许 HTTP 下载
                    → P0-3 (Zip Slip) 允许写入补丁目录外的文件
                        → P0-4 (任意 StartAppCmd) 执行攻击者二进制文件
                            → 完全任意代码执行
```

此攻击链仅需处于客户端与更新服务器之间的网络位置（任何不可信网络均可实现），即可导致与目标应用相同权限的完全代码执行。

---

## 统计汇总

| 类别 | Critical | High | Medium | Low | 合计 |
|------|----------|------|--------|-----|------|
| 安全 | 6 | 2 | 5 | 2 | 15 |
| 代码质量 | 3 | 4 | 2 | 8 | 17 |
| 性能 | 4 | 2 | 5 | 0 | 11 |
| 架构 | 0 | 2 | 9 | 3 | 14 |
| 测试 | 1 | 0 | 0 | 0 | 1 |
| 文档 | 0 | 0 | 6 | 2 | 8 |
| 框架/最佳实践 | 0 | 4 | 4 | 3 | 11 |
| CI/CD | 2 | 2 | 2 | 0 | 6 |
| **合计** | **16** | **16** | **33** | **18** | **83** |

> 注：去重后唯一问题数为 83 项（原始 113 项中有跨类别重复统计）。
