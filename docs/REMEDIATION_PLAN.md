# AttnSoft.AutoUpdate 修复解决方案

> **依据**：[`.full-review/05-final-report.md`](../.full-review/05-final-report.md)（2026-10-17 全量审查，88 条发现 / 70 个独立问题 / 7 个 Critical 根因）
> **对象版本**：v3.5.1（`main` @ `cbf2904`）
> **文档日期**：2026-10-26
> **性质**：解决方案与实施计划。**本文不含任何已应用的代码改动**，所有代码片段均为待实施方案。

---

## 0. 开始之前：必须先修的「流程缺陷」

上一轮审查（2026-05-29，[`REVIEW_FIX_LIST.md`](REVIEW_FIX_LIST.md)）中标记 **✅ 已修复** 的条目，本轮核实有 **2 项实际未修复**：

| 旧编号 | 声称状态 | 本轮核实结果 |
|--------|---------|-------------|
| P0-3 Zip Slip | ✅ 已修复 | **未修复**。`ZipCompressionStrategy.Decompress`（`:133-187`）仍只有 `^<sep>*` 剥离前导分隔符的正则，完全不处理 `..`；全仓 `GetFullPath` 出现 **0 次**；`git log` 搜不到任何相关修复提交 |
| P1-5 Zip Bomb 防护 | ✅ 已修复 | **未修复**。`Decompress` 无条目数上限、无解压后总字节上限、无压缩比上限 |
| P0-8 `SkipDirectorys` 可被外部篡改 | ✅ 已修复 | **确实已修复**（`BlackListManager.cs:48` 已改 `IReadOnlyList<string>` + `AsReadOnly()`） |
| P1-1 消除 `VersionInfo` 重复定义 | ✅ 已修复 | **修复方式引入了新缺陷**：用「丢弃构造参数 `name` 的空壳 `JsonPropertyNameAttribute`」消除重复，而 net461 侧走 Newtonsoft 根本不认这个属性 → 本轮 1A-M7（属性名契约只在 .NET Core 生效） |

**结论**：问题不在漏修，而在**修复没有验收手段**。一个没有测试的 Zip Slip 修复，与没有修复无法区分——这正是「无 CI、无测试」的直接代价，也是本轮 7 个 Critical 根因能全部存活至今的统一原因。

### 因此本方案有两条硬规则

> **规则 1：没有配套测试的修复不算完成。** 每个阶段的退出条件都是「对应测试从红转绿」，不是「代码已改」。
> **规则 2：先建门禁，再做大改。** 阶段三（回归门禁）必须在阶段四（可靠性重构）**之前**完成，否则重构本身会引入新的静默回归。

---

## 1. 修复总览与排期

| 阶段 | 内容 | 覆盖根因 | 工作量 | 退出条件 |
|------|------|---------|--------|---------|
| **一** | P0 安全三件套 + 删死分支 | P0-1、P0-2、P0-3、P0-7 | 1 天 | T-01、T-02、T-03 转绿 |
| **二** | P0 正确性（数据结构替换） | P0-4、P0-5、P0-6 | 3–5 天 | T-04～T-07 转绿 |
| **三** | 回归门禁（测试项目 + CI） | 流程缺陷 | 1–2 天 | CI 全绿，10 个测试入库 |
| **四** | 可靠性闭环（journal + 提交点 + 回滚） | 组 R（9 条断面） | 2–3 周 | T-08、T-09 转绿 + 崩溃注入测试通过 |
| **五** | 供应链与信任根 | S-13、签名 | 1–2 周 | 两个二进制可重建 + 签名校验生效 |
| **六** | 示例与契约文档 | S-04、S-14 | 3–5 天 | 示例默认安全 + 契约文档独立成篇 |
| **七** | API 演进（走 4.0 大版本） | P2 全部 | 1 个月+ | — |

**关键依赖**：阶段一、二可并行；阶段三必须在阶段四之前；阶段五依赖阶段三的 CI。

---

## 2. 阶段一：P0 安全（1 天）

### 2.1 删除 TLS 证书校验旁路（P0-1 / S-01，CVSS 9.8）

**位置**：`UpdateContextExtensions.cs:26-29`、`:73-76`；`Examples/WinAppClient/Shared/Service/VersionService.cs:97-102`

**动作**：删除三处 `ServerCertificateCustomValidationCallback = (a, b, c, d) => true`，让 `HttpClientHandler` 使用系统默认校验。

若确有「自签内网更新服务器」需求，用**证书固定**替代关闭校验，而不是留一个恒真回调：

```csharp
// Common/UpdateHttpClient.cs（新增）
internal static class UpdateHttpClient
{
    /// <summary>叶子证书指纹允许清单（构建期写入，随源码评审）。为空表示只走系统校验。</summary>
    private static readonly string[] PinnedLeafCertSha1 = { /* "ABCD...EF" */ };

    public static HttpMessageHandler CreateHandler()
    {
        var handler = new HttpClientHandler();
        if (PinnedLeafCertSha1.Length > 0)
        {
            handler.ServerCertificateCustomValidationCallback = (msg, cert, chain, errors) =>
                errors == System.Net.Security.SslPolicyErrors.None
                || (cert is not null && PinnedLeafCertSha1.Contains(cert.GetCertHashString()));
        }
        return handler;
    }
}
```

**同时**加 https 强制（S-01 的 AC 从 H 降到 L 正是因为 README 与示例全用 `http://`）：

```csharp
internal static Uri EnsureHttps(string url, bool allowInsecure)
{
    if (!Uri.TryCreate(url, UriKind.Absolute, out var uri))
        throw new UpgradeFailedException($"UpdateUrl 非法：{url}");
    var ok = string.Equals(uri.Scheme, Uri.UriSchemeHttps, StringComparison.OrdinalIgnoreCase)
             || (allowInsecure && string.Equals(uri.Scheme, Uri.UriSchemeHttp, StringComparison.OrdinalIgnoreCase));
    if (!ok)
        throw new UpgradeFailedException($"UpdateUrl 必须使用 https（当前 scheme：{uri.Scheme}）。"
                                       + "如确需内网 http，请显式设置 UpdateContext.AllowInsecureUpdateUrl = true。");
    return uri;
}
```

`AllowInsecureUpdateUrl` 默认 `false`，并在 README 用同等篇幅写清风险。

> **注意**：`net461` 分支走 `WebClient`（`UpdateContextExtensions.cs:88-101`），它默认**会**校验证书，但同样不强制 https。`EnsureHttps` 必须放在两个分支之前统一调用，不要只补 `#if !NETFRAMEWORK` 那一侧。

**验证**：T-03（源码守卫，禁止出现 `ServerCertificateCustomValidationCallback` + `true` 组合）。

---

### 2.2 完整性校验改为不可关闭（P0-2 / S-03）

**位置**：`Middlewares/HashCheckMiddleware.cs:15-29`

**问题本质**：`Hash` 字段与升级包来自同一份远端响应——**由被认证方提供哈希，在密码学上不构成认证**。当前 `if (!string.IsNullOrEmpty(hash))` 让远端决定要不要校验，而失败模式是**静默不校验**而非报错。

**动作**：空 `Hash` 即拒绝，格式非法即拒绝。

```csharp
public async Task InvokeAsync(ApplicationDelegate<UpdateContext> next, UpdateContext context)
{
    var expected = context.UpdateVersion.Hash;

    if (string.IsNullOrWhiteSpace(expected))
        throw new UpgradeFailedException(
            "VersionInfo.Hash 为空，已拒绝安装未校验的升级包。服务端必须为每个发布包填写 SHA-256 十六进制小写。");

    // 跨 TFM 兼容：不用 Uri.IsHexDigit(char)（net461 无此重载）、不用 Convert.FromHexString（.NET 5+）
    if (!Regex.IsMatch(expected, "^[0-9a-fA-F]{64}$"))
        throw new UpgradeFailedException($"Hash 格式非法，需 64 位十六进制 SHA-256：'{expected}'");

    var actual = HashAlgorithmService.ComputeHash(context.ZipFileName!);

    if (!string.Equals(expected, actual, StringComparison.OrdinalIgnoreCase))
        throw new UpgradeFailedException(
            $"哈希校验失败，升级包可能已损坏或被篡改。期望={expected} 实际={actual}");

    Console.WriteLine("[HashCheck] 校验通过");
    await next(context);
}
```

> 说明：这里用字符串比较而非 `CryptographicOperations.FixedTimeEquals`，一是跨 TFM 简单，二是包哈希不存在可被利用的计时侧信道（攻击者无法对同一包反复试探前缀）。若后续引入清单签名（阶段五），签名比对**必须**用 `FixedTimeEquals`。

**同步修**：`Examples/Server/Program.cs:31` 的 `Hash = ""` 与 `README.md:79` 的 `"hash": "SHA256"`（把算法名当哈希值写进契约文档）——见阶段六。

**验证**：T-02。

---

### 2.3 解压路径校验（P0-3 / S-02，CVSS 9.8）

**位置**：`Common/Compress/ZipCompressionStrategy.cs:133-187`

**问题本质**：`Regex.Replace(entries.FullName, "^<sep>*", "")` 只防绝对路径前缀，**完全不处理 `..`**；随后 `directoryInfo + entryFilePath` 字符串拼接直接 `ExtractToFile`。`Directory.GetParent`（`:167`）会规范化 `..` 并在目标目录**之外**真的建目录，`:173` 先删目标既有文件（独立的任意文件删除原语），`:179` 写入。

**动作**：重写 `Decompress` 的条目处理，三重校验 + 资源上限（顺带解决旧清单 P1-5 与 S-20）。

```csharp
public void Decompress(string zipFilePath, string unZipDir)
{
    // 1) 目标目录规范化并补分隔符，作为唯一允许写入的前缀
    var sep = Path.DirectorySeparatorChar.ToString();
    var destRoot = Path.GetFullPath(unZipDir.EndsWith(sep) ? unZipDir : unZipDir + sep);
    Directory.CreateDirectory(destRoot);

    var fileInfo = new FileInfo(zipFilePath);
    if (!fileInfo.Exists) return;

    // 2) 资源上限（zip bomb 防护）
    const long   MaxTotalUncompressed = 4L * 1024 * 1024 * 1024;
    const int    MaxEntries           = 200_000;
    const double MaxRatio             = 200.0;

    var cmp =
#if NETFRAMEWORK
        StringComparison.OrdinalIgnoreCase;
#else
        OperatingSystem.IsWindows() ? StringComparison.OrdinalIgnoreCase : StringComparison.Ordinal;
#endif

    long totalWritten = 0;

    using var zipToOpen = new FileStream(zipFilePath, FileMode.Open, FileAccess.Read, FileShare.Read);
    using var archive = new ZipArchive(zipToOpen, ZipArchiveMode.Read, false, DefaultEncoding);

    if (archive.Entries.Count > MaxEntries)
        throw new InvalidDataException($"zip 条目数超限：{archive.Entries.Count} > {MaxEntries}");

    foreach (var entry in archive.Entries)
    {
        if (entry.FullName.EndsWith('/') || entry.FullName.EndsWith('\\')) continue;

        // 3) 三重路径校验
        var normalized = entry.FullName.Replace('\\', '/');
        if (Path.IsPathRooted(normalized) || normalized.Contains(':'))
            throw new InvalidDataException($"非法 zip 条目（绝对路径或含驱动器）：{entry.FullName}");
        foreach (var seg in normalized.Split('/'))
            if (seg == "..")
                throw new InvalidDataException($"zip 条目含路径穿越：{entry.FullName}");

        var target = Path.GetFullPath(Path.Combine(destRoot, normalized));
        if (!target.StartsWith(destRoot, cmp))
            throw new InvalidDataException($"zip 条目逃逸目标目录：{entry.FullName} → {target}");

        // 4) 拒绝 reparse point（符号链接攻击拦截点）
        var parent = Path.GetDirectoryName(target)!;
        Directory.CreateDirectory(parent);
        if (new DirectoryInfo(parent).Attributes.HasFlag(FileAttributes.ReparsePoint))
            throw new InvalidDataException($"zip 条目父目录是 reparse point，拒绝写入：{parent}");

        // 5) 压缩比与总量配额
        if (entry.Length > 0)
        {
            var ratio = (double)entry.Length / Math.Max(1, entry.CompressedLength);
            if (ratio > MaxRatio)
                throw new InvalidDataException($"疑似 zip bomb，压缩比 {ratio:F1} 超限：{entry.FullName}");
        }
        if (totalWritten + entry.Length > MaxTotalUncompressed)
            throw new InvalidDataException($"解压后总大小超出上限 {MaxTotalUncompressed}：{entry.FullName}");

        if (File.Exists(target)) File.SetAttributes(target, FileAttributes.Normal);

        using var src = entry.Open();
        using var dst = new FileStream(target, FileMode.Create, FileAccess.Write);
        var buffer = new byte[81920];
        int n;
        while ((n = src.Read(buffer, 0, buffer.Length)) > 0)
        {
            dst.Write(buffer, 0, n);
            totalWritten += n;
            if (totalWritten > MaxTotalUncompressed)          // entry.Length 可被伪造，必须边写边算
                throw new InvalidDataException($"解压后总大小超出上限（{entry.FullName} 谎报大小）。");
        }
    }
}
```

> 顺带修 2B-L-2：`FileAccess.ReadWrite` 改为 `FileAccess.Read`（只读 zip 不该以可写方式打开）。

**验证**：T-01。

---

### 2.4 删除 `runas` 提权死分支（P0-7 / S-10、1A-H1）

**位置**：`Middlewares/StartUpgradMiddleware.cs:83-89`

**当前状态**：`#if WINDOWS` 在 `net461;net6.0;net8.0;net10.0` 四个 TFM 下**均不成立**（无一带 `-windows` 后缀，`TargetPlatformIdentifier` 全为空），提交 `80ccaf4` 声称加入的 UAC 提权在发布出去的 NuGet 包里根本不存在。

**动作**：**删除该分支**，不要「修好它」。理由：它的语义是把「以管理员身份覆盖 `AppPath` 全部文件 + 杀掉 `AppPath` 下所有进程 + 以管理员身份启动 `StartAppCmd`」这条**完全由远端 JSON 驱动**的流程交给提权进程执行。在阶段五的签名信任根建立之前激活它，等于给本地攻击者开提权门（`AppPath` 若对标准用户可写 → 预置 `newVersionInfo.json` 或依赖 DLL → 提权到管理员）。

若确实需要提权能力，正确形态是：

```csharp
// 提权必须由 UI 层显式置位，不接受任何远端字段
if (needsElevation && OperatingSystem.IsWindows())
{
    if (!context.ElevationApprovedByUser)
        throw new UpgradeFailedException("本次升级需要管理员权限，请由用户确认后重试。");
    psi.UseShellExecute = true;
    psi.Verb = "runas";
    psi.WindowStyle = ProcessWindowStyle.Normal;   // 绝不隐藏
}
```

更好的长期方案是独立的 Windows 服务 / `UpdateAgent`，只暴露「按已验证签名安装某包」一个受控接口。

**顺带修**（同一文件）：`:74-79` 未设 `WorkingDirectory` → 显式设 `WorkingDirectory = context.AppPath`，切断 CWD 搜索路径（S-21）。

---

## 3. 阶段二：P0 正确性（3–5 天）

### 3.1 用字典取代 `FileTree` BST（P0-4 / 1A-C1 + 2B-C-1 + 2B-C-2）

**这是本轮最重要的单项修复**，一次解决 3 个 Critical 断面。

**问题本质（两层，都要修）**：

1. **比较按「树中位置」而非路径**：`FileTree.Compare` 是 `Compare(node.Left, node0.Left)` / `Compare(node.Right, node0.Right)` 的两树锁步遍历，`FileNode.Equals` 只比 `Hash`+`Name`、**不看 `RelativePath`**。受控实验实测：

   | 操作 | 期望差异 | 实测差异 |
   |------|---------|---------|
   | 两目录完全相同 | 0 | **1** |
   | 改 5 个文件 | 5 | **6** |
   | 中间插入 1 个文件 | 6 | **1506** |
   | 删除 1 个文件 | 1 | **1004`（其中 999 个内容逐字节相同） |
   | 2000 vs 2200（仅新增 200） | 200 | **2200** |

   → **差分功能在文件数稍多时实际不工作**，补丁静默膨胀到近全量。

2. **顺序键插入 BST 必然退化为右链**：`Id` 来自 `Interlocked.Increment` 的枚举序号，递归深度 = 文件数。实测崩溃阈值 **9000 < N ≤ 10000**（默认 1 MB 栈），栈顶 `FileNode.Equals ← FileTree.Compare` 重复 9637 帧。`StackOverflowException` 不可捕获 → 应用直接死亡且因无回滚而变砖。

**动作**：新增内部 `InstallPlanner`，以 `RelativePath` 为唯一身份；`FileTree`/`FileNode.Add/Search/DelNode/InfixOrder/LeftType/RightType` 全部废弃（已 grep 确认除自引用外无调用者）。

```csharp
// Common/FileBasic/InstallPlanner.cs（新增，internal）
internal static class InstallPlanner
{
    /// <summary>以规范化相对路径为身份做集合差分。无递归、无 Id、O(N)。</summary>
    public static InstallPlan Diff(string appDir, string patchDir, BlacklistOptions blacklist)
    {
        var app   = ReadIndex(appDir,   appDir,   blacklist);
        var patch = ReadIndex(patchDir, patchDir, blacklist);

        var plan = new InstallPlan();
        foreach (var (rel, p) in patch)
        {
            if (!app.TryGetValue(rel, out var a)) { plan.Added.Add(p); continue; }
            if (!string.Equals(a.Hash, p.Hash, StringComparison.OrdinalIgnoreCase))
                plan.Modified.Add((a, p));
        }
        // 注意：app 中独有的是「保留」而非「删除」——删除只由 generalupdate_delete_files.json 显式声明
        return plan;
    }

    private static Dictionary<string, FileNode> ReadIndex(string root, string dir, BlacklistOptions bl)
    {
        var dic = new Dictionary<string, FileNode>(StringComparer.OrdinalIgnoreCase);
        foreach (var file in Directory.EnumerateFiles(dir, "*", SearchOption.AllDirectories))
        {
            var rel = Normalize(root, file);
            if (bl.IsBlacklisted(file)) continue;
            dic[rel] = new FileNode {
                RelativePath = rel,
                Name         = Path.GetFileName(file),
                FullName     = file,
                Hash         = HashAlgorithmService.ComputeHash(file),
            };
        }
        return dic;
    }

    /// <summary>相对路径是唯一稳定身份；顺带堵住越出根目录。</summary>
    internal static string Normalize(string root, string full)
    {
        var rel = Path.GetRelativePath(root, full).Replace('\\', '/');
        if (rel.StartsWith("../", StringComparison.Ordinal) || Path.IsPathRooted(rel))
            throw new InvalidOperationException($"路径越出根目录 {root}：{full}");
        return rel;
    }
}
```

> `Path.GetRelativePath` 是 .NET Standard 2.1 / .NET Core 2.1+，**net461 不可用**。核心库侧需 `#if NETFRAMEWORK` 走手写实现，或把 `InstallPlanner` 只放在 `AttnSoft.Upgrade`（实测 `StorageManager.Compare`/`ReadFileNode`/`GetAllFiles` 的调用者**全部在 Upgrade 侧**，见 1B-A13）——**推荐后者**，改动面最小。

**同步修 `Dirty` 的补丁匹配**（`DifferentialCore.cs:98-99`，1B-A8）：当前用不含目录的裸文件名匹配，`x86\Newtonsoft.Json.dll` 与 `x64\Newtonsoft.Json.dll` 会互相吃错补丁。改为按 `rel + ".patch"` 精确匹配；`DirtyUnknow` 的 `current.FullName.Replace(patchPath2, "")` 全部换成 `Path.GetRelativePath`。

**验证**：T-04、T-05。

---

### 3.2 目录跳过改按段全等匹配（P0-5 / 2B-C-3）

**位置**：`BlackListManager.cs:124-127`、`StorageManager.cs:97`、`:156`

**问题本质**：默认 `_skipDirectorys = ["app-", "fail"]`，而匹配是**完整路径子串包含**。实测 `C:\Program Files\myapp-client\bin`、`C:\webapp-core\lib`、`C:\slackapp-x\resources` 全部返回 `True` → **装在名字含 `app-` 的目录下的应用，升级静默什么都不做**，无任何提示。

同一份配置在三处语义还各不相同（1B-A13）：`StorageManager.cs:97` 用 `dic.FullName.Contains`（全路径）、`:156` 用 `Path.GetFileName(dirPath).Contains`（目录名）、`GetAllfiles`（小写 f，`:116-134`）则**完全忽略** `skipDirectorys`。

**动作**：统一为「按目录名分段全等」，并消除三处分歧。

```csharp
/// <summary>按目录名（非整条路径）分段全等匹配。Windows 大小写不敏感。</summary>
public bool IsSkipDirectory(string directory)
{
    var name = Path.GetFileName(Path.TrimEndingDirectorySeparator(directory));
    if (name.Length == 0) return false;
    return _skipDirectorys.Any(s => string.Equals(name, s, StringComparison.OrdinalIgnoreCase));
}
```

> `Path.TrimEndingDirectorySeparator` 是 .NET Core 2.1+，net461 需手写 `TrimEnd(Path.DirectorySeparatorChar)`。

**同时**：默认关键词 `"app-"`/`"fail"` 本身设计不当（前缀语义应显式表达）。建议改为精确目录名 + 显式前缀语法：

```csharp
private static readonly string[] DefaultSkipDirectories = { "app-backup", "fail" };
// 若确需前缀匹配，用显式通配："app-*" → 调用方 StartsWith
```

并把备份目录**移出安装目录**（`BackupMiddleware.cs:18-19` 当前是 `AppPath/app-{ClientVersion}`，与被备份目录同源、靠字符串前缀排除避免递归）：

```csharp
Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
             "AttnSoft.AutoUpdate", ProductName, ClientVersion.ToString())
```

**验证**：T-06。

---

### 3.3 `HandleDeleteList` 哈希提到循环外（P0-6 / 2B-C-4）

**位置**：`AttnSoft.Upgrade/Differential/DifferentialCore.cs:141`

**问题本质**：哈希计算写在内层 lambda 里，导致**每个本地文件被重算 K 次全文件 SHA256**（K = 删除清单大小）。实测 30 000 文件 / K=50 → **读盘 39.06 GB、183.30 秒**，占该场景总耗时 **85%**。

```csharp
// 现状：ComputeHash 在内层，每个 old 算 K 次
var tempDeleteFiles = oldFiles.Where(old =>
    deleteFiles.Any(del => del.Hash.SequenceEqual(HashAlgorithmService.ComputeHash(old.FullName)))).ToList();
```

**动作**：删除清单哈希先入 `HashSet`，本地文件哈希只算一次。顺带修 S-07 残留的 `NullReferenceException`（`del.Hash` 为 null 时）。

```csharp
var wanted = new HashSet<string>(
    deleteFiles.Where(d => !string.IsNullOrEmpty(d.Hash)).Select(d => d.Hash!),
    StringComparer.OrdinalIgnoreCase);

var toDelete = new List<FileInfo>();
foreach (var file in oldFiles)
{
    if (!File.Exists(file.FullName)) continue;
    string hash;
    try { hash = HashAlgorithmService.ComputeHash(file.FullName); }
    catch (Exception ex) { Console.WriteLine($"[DeleteList] 跳过 {file.FullName}: {ex.Message}"); continue; }
    if (wanted.Contains(hash)) toDelete.Add(file);
}
```

**并且必须加删除前置校验**（S-05 攻击面 3：攻击者可在包里放一份「该应用出厂文件的 SHA-256 列表」，让客户端永久删掉出厂文件且无法补回）：

```csharp
// 没备份就不许删；备份内容对不上也不许删
var backupCandidate = Path.Combine(backupDirectory, rel);
if (!File.Exists(backupCandidate)) { Console.WriteLine($"[DeleteList] 无备份，拒绝删除 {rel}"); continue; }
if (!string.Equals(HashAlgorithmService.ComputeHash(backupCandidate), del.Hash, StringComparison.OrdinalIgnoreCase))
    { Console.WriteLine($"[DeleteList] 备份哈希不符，拒绝删除 {rel}"); continue; }
```

**验证**：T-07 的前置条件；性能上该阶段耗时应从 183 秒降到约 4 秒（30000 文件只算一趟哈希）。

---

## 4. 阶段三：回归门禁（1–2 天，必须在阶段四之前）

### 4.1 测试项目

新建 `AttnSoft.AutoUpdate.Tests`（`net10.0`，xUnit），加入 `.sln`。**同时把 `WinFormUpdate` 加回 `.sln`**（1B-A17：它是唯一演示 net461 路径的示例，不在 sln 里等于没有示例，会静默腐烂）。

10 个最小回归测试（T-01～T-10）见最终报告「最小回归测试集」一节，其中 **T-01～T-08 当前全部应为红色**——它们就是 8 个静默缺陷的可执行证明，也是各阶段的验收标准。

### 4.2 CI

`.github/workflows/` 当前是**空目录**。最小基线：

```yaml
name: ci
on: [push, pull_request]
jobs:
  build-test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '10.0.x' }
      - run: dotnet restore
      - run: dotnet build -c Release          # 覆盖全部 4 个 TFM
      - run: dotnet test  -c Release
      # 编码守卫：1A-L1 发现 3 个示例源文件是 GBK，非中文环境 clone 后中文全变乱码
      - name: UTF-8 encoding check
        shell: pwsh
        run: |
          $bad = Get-ChildItem -Recurse -Include *.cs |
                 Where-Object { $_.FullName -notmatch '\\(bin|obj)\\' } |
                 Where-Object { $s=$null; -not [System.Text.UTF8Encoding]::new($false,$true)
                                 .TryGetString([IO.File]::ReadAllBytes($_.FullName), [ref]$s) }
          if ($bad) { $bad | % { "非 UTF-8: $_" }; exit 1 }
```

**注意**：旧清单 P1-10 指出 `.gitignore:197` 含 `/.github` 会阻止 CI 配置提交——**先确认这条是否还在**，否则 CI 文件提交不上去。

### 4.3 可空告警门禁

`Directory.Build.props`（全仓当前不存在）：

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>CS8600;CS8602;CS8603;CS8604;CS8618;CS8625</WarningsAsErrors>
  <EnableNETAnalyzers>true</EnableNETAnalyzers>
  <AnalysisLevel>latest</AnalysisLevel>
</PropertyGroup>
```

存量 112 条（net8.0 单 TFM 实测）用 `<NoWarn>` 逐文件豁免并留 TODO，**新增代码不得再退化**。优先修其中指向真实崩溃路径的：`VersionInfo.cs:18`（`Url` 由远端反序列化，缺失即 null → `Path.GetFileName` 抛异常）、`UpdateContext.cs:79/105/153`（`MainModule`/`GetEntryAssembly()` 可为 null）。

---

## 5. 阶段四：可靠性闭环（2–3 周）

**这是本项目投入最大、收益也最大的一项**——它决定这个组件能否对外承诺可靠性。9 条 Critical 断面必须一起修，单独修任何一条都无效（`Rollback` 之所以设计不出来，是因为没有 journal 就不知道该回滚哪些文件）。

### 5.1 设计：安装事务日志

```csharp
// Contract/InstallJournal.cs
public sealed class InstallJournal
{
    public int ProtocolVersion { get; set; }
    public Guid TransactionId { get; set; }
    public string TargetVersion { get; set; } = "";
    public string AppPath { get; set; } = "";
    public string BackupPath { get; set; } = "";
    public DateTime StartedAt { get; set; }
    public JournalState State { get; set; }              // Planned|Applying|Applied|Committed|RolledBack
    public List<JournalEntry> Entries { get; set; } = new();
}

public sealed class JournalEntry
{
    public string RelativePath { get; set; } = "";       // 关键：以相对路径为身份，不用序号（与 3.1 对齐）
    public string? OldHash { get; set; }
    public string? NewHash { get; set; }
    public string? StagingFile { get; set; }             // 已写好的同目录临时文件
    public string? BackupFile { get; set; }              // {name}.bak-{txid}
    public EntryState State { get; set; }                // Pending|Staged|Swapped|Done
}
```

### 5.2 三条硬规则

**规则 A：改名代替删除。** `BinaryHandler.cs:375-377` 当前是 `File.SetAttributes` → `File.Delete(_oldfilePath)` → `File.Move(_newfilePath, _oldfilePath)`，中间被强杀则**原文件消失、合并结果以 `{GetRandomFileName()}_{name}` 躺在应用目录且永不回收**（下次匹配要求补丁名是 `孤儿名.patch`，永远不存在）。改为：

```
原文件 --Move--> {name}.bak-{txid}
临时文件 --Move--> 原位置
校验通过 --Delete--> .bak
```
任一点崩溃都能靠 journal 里的 `StagingFile`/`BackupFile` 复原。`UpgradApp.cs:45-46` 的 `File.Delete(Version.json)` → `File.Move` 同构处理。

**规则 B：提交点后移，成功判据改为「新版本活着」。** 当前 `UpgradApp.cs:67-82` 只要 `Process.Start` 不抛异常就判定成功，紧接着 `Clear(BackupPath)` 删备份、`Kill()` 自己。最坏路径：新版因缺 DLL 启动即崩 → 备份已毁 → **应用变砖**。改为启动后观察窗口：

```csharp
var p = Process.Start(new ProcessStartInfo { FileName = main, UseShellExecute = true,
                                             WorkingDirectory = Context.AppPath,
                                             Arguments = UpgradeContract.SuccessArg })!;
var exited = await Task.WhenAny(p.WaitForExitAsync(), Task.Delay(TimeSpan.FromSeconds(30)));
if (exited == p && p.ExitCode != 0)          // 30 秒内非零退出 = 新版本不可用
{
    await RollbackAsync();                     // 用 journal + 备份还原
    StartMainWithRollbackFlag();
    return;
}
await Journal.CommitAsync();
await DeleteDirectoryAsync(Context.BackupPath);   // 只有这里才允许删备份
Process.GetCurrentProcess().Kill();
```

**规则 C：`CheckCompletionMiddleware` 改为恢复检查器。** 它当前只读命令行参数（`CheckCompletionMiddleware.cs:22-31`），而参数只在成功路径出现 → **设计上不可能识别「上次升级中断」**。改为第一件事查 journal：

```csharp
var j = await InstallJournal.TryLoadAsync(context.AppPath);
if (j is { State: JournalState.Applying or JournalState.Applied })
{
    context.OnUpdateException?.Invoke(new UpgradeInterruptedException(j));
    if (!await UpgradeRescue.RestartOrRollbackAsync(context, j)) return;   // 恢复失败就别再检查更新
}
else if (InstallJournal.IsPostSuccessLaunch(context) && VerifyVersion(j, context))
{
    context.OnUpdateCompleted?.Invoke(context);      // 校验过版本再报成功
}
await next(context);
```

### 5.3 备份必须产出清单并真正被消费

`StorageManager.Backup` 当前是无条件全量拷贝、不产出清单，而 `Restore`（`:176`）**全仓零调用者**。改为带索引快照，并把 `Restore` 接进 5.2 规则 C 的恢复分支：

```csharp
public static BackupManifest Backup(string sourcePath, string backupPath, BlacklistOptions bl)
{
    var m = new BackupManifest { BackupPath = backupPath, CreatedAt = DateTime.UtcNow };
    CopyDirectory(sourcePath, backupPath, bl,
        onFile: (rel, src) => m.Files.Add(new BackupFile {
            RelativePath = rel, Hash = HashAlgorithmService.ComputeHash(src),
            Length = new FileInfo(src).Length }));
    m.Save(Path.Combine(backupPath, "backup-manifest.json"));
    return m;
}
```

回滚只读清单、以相对路径为身份；`Rollback` 的空 `catch`（`DifferentialCore.cs:224-226`）必须删除——**回滚失败是本组件最必须上报的事件**：

```csharp
catch (Exception ex) { failures.Add($"{src} -> {dst}: {ex.Message}"); }
...
if (failures.Count > 0)
    throw new AggregateException("升级失败且回滚未完全成功，应用可能已损坏：", failures);
```

### 5.4 顺带修（同属组 R，改动小）

- **1A-H4**：两个下载器 `catch` 后只发事件不 rethrow（`HttpClientDownloader.cs:63-66`、`WebClientDownloader.cs:50-53`），管线无条件继续，最终报出误导性的「未找到升级包文件」。改为让异常自然抛出，`OnDownloadException` 降级为「附加通知」而非唯一错误通道。
- **1A-H3**：6 处 `throw new Exception($"...", ex.InnerException)` 把原始异常类型和堆栈全丢了（三层嵌套后荡然无存）。统一改为 `throw new UpgradeFailedException(msg, ex)`。
- **1A-H9**：`LocalVerManager.GetVersionInfo` 无 try/catch + `File.WriteAllText` 非原子写 → 损坏的 `Version.json` 永久阻断更新且无法自愈。加 try/catch + 隔离损坏文件 + `File.Move` 原子写。
- **1A-H7 / S-06**：`ProcessHelper` 前缀匹配加分隔符边界（**无需攻击者**的 PoC：装在 `C:\Program Files\Foo` 会硬杀 `C:\Program Files\FooBar` 全部进程）；`Process` 加 `using`；先 `CloseMainWindow()` 优雅退出再 `Kill(entireProcessTree: true)`。

---

## 6. 阶段五：供应链与信任根（1–2 周）

### 6.1 让两个二进制可重建

`AttnSoft.Upgrade.csproj:5` 的 `<TargetFrameworks>net461;</TargetFrameworks>` 已被注释掉，而 `Upgrade/Framework/Upgrade.exe`（68 KB，随包发给**全部 net461 用户**）作为 `EmbeddedResource` 提交。后果：**该二进制无法从当前源码重建，源码审计对它无效**，本仓库对 `DifferentialCore`/`BinaryHandler` 的任何修复都到不了 net461 用户。

**二选一，不能维持现状**：
- 恢复 `<TargetFrameworks>net461;net10.0</TargetFrameworks>`，加 `publish` 目标把两份产物分别拷到 `Upgrade/Framework/` 与 `Upgrade/AOT/`，纳入 CI；
- 或明确放弃 net461，从包中移除该资源，并在 `UpgradMiddleware.cs:22-24` 对 net461 抛 `PlatformNotSupportedException`。

### 6.2 运行时自校验（把信任根放进代码，而不是指望分发通道）

**关键判据**：`Upgrade.exe` 来自 NuGet 嵌入资源、**不在 zip 内，因此完全不在 `Hash` 覆盖范围**——它是整条链上唯一「直接执行、零校验」的二进制。

```csharp
// UpgradMiddleware：写盘前校验嵌入资源哈希（哈希常量随源码评审，攻击者换 exe 就必须同步改源码）
static readonly Dictionary<string, string> KnownUpgradeSha256 = new()
{
    ["AttnSoft.AutoUpdate.Upgrade.AOT.Upgrade.exe"]       = "…",
    ["AttnSoft.AutoUpdate.Upgrade.Framework.Upgrade.exe"] = "…",
};
```

### 6.3 清单与包数字签名（唯一真正的信任根）

`Hash` 只防损坏，不防攻击者。必须引入独立于分发通道的信任根：

```csharp
public sealed class ManifestEnvelope
{
    public VersionInfoList Versions { get; set; } = new();
    public string Signature { get; set; } = "";    // Ed25519 over canonical JSON of Versions
}
static readonly byte[] TrustedPublicKey = Convert.FromBase64String("…");   // 随 NuGet 发布，私钥离线

if (!Ed25519.Verify(TrustedPublicKey, CanonicalJson(env.Versions), Convert.FromBase64String(env.Signature)))
    throw new UpgradeFailedException("版本清单签名校验失败。");
```

Windows 侧可另加 `WinVerifyTrust` 校验包内 PE 的 Authenticode 链到发布者证书。签名比对**必须**用 `CryptographicOperations.FixedTimeEquals`。

### 6.4 CI 发布链

Azure Trusted Signing 签 `Upgrade.exe` 与 `.nupkg`；`<SignAssembly>True</SignAssembly>`（当前 `False`）、`<Deterministic>true</Deterministic>`、`<ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>`；发布后 `sha256sum` 公告提交；`PackageLicenseUrl`（已废弃）改 `PackageLicenseExpression`。

---

## 7. 阶段六：示例与契约文档（3–5 天）

**原则：把示例当作公共 API 审查。** 示例是用户直接抄的模板，里面的不安全默认值会被成千上万次复制进真实应用。本轮 4 条 High 出在示例里（S-04、S-14、1A-M10、2B-H-6）。

| 位置 | 现状 | 改为 |
|------|------|------|
| `Examples/Server/Program.cs:31` | `Hash = ""` | 现场计算真实 SHA-256 并填入 |
| `Examples/Server/Program.cs:33` | `Url = "http://localhost:5000/..."` | `$"{request.Scheme}://{request.Host}/..."` 跟随请求协议 |
| `launchSettings.json:6` | 无 https profile | `https://localhost:5001;http://localhost:5000` + `UseHttpsRedirection()` |
| `Examples/WinAppClient/FmUpdate.cs:134-137` | `IsForcibly` 替用户点按钮 | 删除自动触发；`IsForcibly` 只影响 UI（禁用「跳过」按钮），**不得**代替用户续延 |
| `ConsoleUpdate/myUpdateApp.cs:29-33` | 发现即 `await next`，零确认 | `Console.ReadKey()` 或显式 `--yes` 才续延 |
| `myUpdateApp.cs:7` | `public static UpdateContext UpContext` | 改局部实例（2B-H-6：点两次 = 两条管道并发跑同一份状态） |
| `myUpdateApp.cs:29` / `Form1.cs:14` | `=` 与 `+=` 混用，订阅被静默覆盖 | 统一 `+=` 并在 `StartUpdate` 开头先解绑 |
| `README.md:18/26/37` | 三处 `http://` | 全部 `https://` |
| `README.md:79` | `"hash": "SHA256"`（算法名当哈希值） | 真实 64 位十六进制 + 注释「必填，留空等于关闭校验」 |
| `README.md:73-91` | camelCase 字段名 | **PascalCase**，与 `VersionInfo.cs` 的 `[JsonPropertyName]` 一致 |
| `README.md:116-122` | 声称支持 .NET Core 2.0、3.1 | 与 csproj 同步：`net461;net6.0;net8.0;net10.0` |

**契约文档单独成篇** `docs/SERVER_CONTRACT.md`：完整 JSON Schema + 大小写规则 + 必填性 + 版本格式约束（`major.minor[.build[.revision]]`，不接受 `v` 前缀与预发布标签，见 A-14）+ 一个可 `dotnet run` 的参考服务端。README 只链接不复述。

> **契约文档属安全文档**，不是普通文档：README 的字段大小写错误会直接导致完整性校验被静默关闭（camelCase 在 net8+ 读成 null → `Hash == null` → 跳过校验）。

**顺带**：`DefaultJsonConvert.Options` 设 `PropertyNameCaseInsensitive = true`，一行修掉 README 与实现的偏差，并对齐 net461 的 Newtonsoft 行为。

---

## 8. 阶段七：API 演进（4.0 大版本）

不在本轮安全范围内，但需要在 breaking change 窗口一并处理：

- **A-4 管道可配置**：8 个中间件当前在 `CreateBuilder` 硬编码、`Use<T>()` 急切解析，消费者只能追加不能替换/删除/前置 → 换下载器、禁备份、加审批都只能 fork 源码。改为 `UseDefaults()` 可跳过 + `InsertBefore<TAnchor,TNew>()` 锚点插入 + 延迟到 `Build()` 解析。
- **A-5 收窄 `OnFindNewVersion`**：不把 `ApplicationDelegate<UpdateContext>` 交给宿主，改为返回 `UpdateDecision { Proceed, Decline, SkipVersion }`，UI 侧用 `TaskCompletionSource` 把按钮变成 awaitable → 异常路径自动闭合（当前官方示例的 fire-and-forget 让库的顶层异常收口**在推荐用法下失效**）。
- **A-6 拆分 `UpdateContext`**：`UpdateOptions` / `UpdateCallbacks`（7 个 public 字段 → `event`）/ `IVersionStore` / `UpdateSession`（路径 setter 降 `internal`）。当前消费者在 `OnBeforeInstall` 里改 `PatchPath` 就能让 Upgrade.exe 覆盖任意目录。
- **A-9/A-10 契约与状态分离**：`ServerVersionDto` → `VersionInfo` → `UpgradePayload`（含 `ProtocolVersion`）三个 DTO；`Version.json` 拆成「已安装事实」与「本地偏好 + 事务」两个文件（当前一个文件三种角色，每次升级被服务端记录覆盖 → 用户「跳过此版本」选择失效）。
- **A-1 契约单一来源**：4 个魔法字符串 + 3 个开关集中到 `UpgradeContract`，加 `ProtocolVersion` 握手（`VersionInfo` 加字段当前是**静默不兼容操作**）。
- **1A-M7 跨 TFM JSON 契约**：删掉丢弃参数的空壳 `JsonPropertyNameAttribute`，net461 侧改用 Newtonsoft `[JsonProperty]` 或自定义 `ContractResolver`，并加 T-09 断言两侧序列化属性名集合完全相同。
- **1A-M5/A-17 命名收敛**：`GeneralUpdate` 品牌已进入公共 API 与**已发布的补丁包文件名**（`generalupdate_delete_files.json`）——后者是格式契约，改名即断，需双读兼容。`Upgrad` → `Upgrade`、`GetAllfiles` → 改名（与 `GetAllFiles` 只差一个字母且行为不同）、删除 `Strategys/` 死抽象、清理约 30 个 `<Compile Remove>` 死文件（其中 `Common/JsonContext/` 与 `JsonContent/` 目录名近似，`<Compile Remove>` 掩盖了真实类型冲突）。

---

## 9. 消费者临时缓解（在 P0 发布之前）

若现在必须使用本包，唯一有效的**外部**缓解：

```csharp
// 1) 自己实现版本获取：带正确证书校验的 HttpClient + 自己校验的签名清单
context.OnGetUpdateVersionInfo = async ctx =>
{
    using var http = new HttpClient();                       // 不设回调 = 系统默认校验
    var resp = await http.GetAsync(ctx.UpdateUrl, HttpCompletionOption.ResponseHeadersRead);
    resp.EnsureSuccessStatusCode();                          // 校验 https 链
    var env = JsonSerializer.Deserialize<ManifestEnvelope>(await resp.Content.ReadAsStringAsync());
    if (!MyEd25519.Verify(TrustedKey, Canonical(env.Versions), env.Signature))
        throw new InvalidOperationException("清单签名无效");
    return env.Versions;
};

// 2) 由用户确认后再续延，绝不自动安装
context.OnFindNewVersion = async (next, ctx) =>
{
    if (MessageBox.Show($"即将安装 V{ctx.UpdateVersion.Version}，将关闭本目录运行中的程序并重启。",
                        "确认升级", MessageBoxButtons.YesNo, MessageBoxIcon.Warning)
        != DialogResult.Yes) return;
    await next(ctx);                                          // 必须 await，不要 fire-and-forget
};
```

这能同时关掉 S-01、S-03、S-04 三个入口。

**但 P0-3（Zip Slip）在库内，消费者无法从外部缓解，只能 fork 源码。** 这是本包作为公开分发 NuGet 组件的硬约束——也是阶段一必须在 1 天内完成的理由。

---

## 10. 验收标准

| # | 验收项 | 判定方式 | 阶段 |
|---|--------|---------|------|
| 1 | 源码中不存在 `ServerCertificateCustomValidationCallback` + `true` 组合 | T-03 自动守卫 | 一 |
| 2 | 空/非法 `Hash` 拒绝安装 | T-02 | 一 |
| 3 | 含 `..` 的 zip 条目被拒绝，且逃逸文件未产生 | T-01 | 一 |
| 4 | 中间插入 1 个文件 → 差异集恰好为 1 | T-04 | 二 |
| 5 | 12 000 文件目录比较不崩溃 | T-05 | 二 |
| 6 | `C:\Program Files\myapp-client\bin` 不被跳过 | T-06 | 二 |
| 7 | 补丁失败后原文件内容还原 | T-07 | 四 |
| 8 | 存在从「安装失败」到 `Restore` 的调用路径 | T-08 / 集成测试 | 四 |
| 9 | net461 与 net8 序列化 `VersionInfo` 属性名集合相同 | T-09 | 七 |
| 10 | 非法 `RequiredMinVersion` 不抛 `FormatException` | T-10 | 六 |
| 11 | CI 在 PR 上跑全 4 个 TFM 构建 + 测试 + 编码检查 | CI 全绿 | 三 |
| 12 | 两个 `Upgrade.exe` 均可由 CI 从源码重建 | 构建产物哈希可复现 | 五 |
| 13 | 清单签名校验生效（篡改清单即拒绝） | 新增测试 | 五 |
| 14 | 崩溃注入：在 `DirtyPatch`/`DirtyUnknow`/`Version.json` 提升三处强杀后，下次启动能自动恢复 | 新增集成测试 | 四 |

**验收原则重申**：代码已改 ≠ 已修复。上一轮 2 项标「✅ 已修复」而实际未修复的条目（P0-3 Zip Slip、P1-5 Zip Bomb）就是没有测试绑定导致的。

---

## 11. 需人工确认（影响方案取舍）

| # | 待确认事项 | 影响的方案 |
|---|-----------|-----------|
| 1 | `Upgrade/Framework/Upgrade.exe` 的实际来源与构建方式（仓库内无构建脚本，csproj 的 `net461` 目标已注释） | 6.1 选「恢复可重建」还是「放弃 net461」 |
| 2 | `http://update.attnsoft.com/demo/v*/version.json` 的真实字段大小写 | 若真是 camelCase，net8/net10 用户访问官方 demo 服务端会全部字段读成 null → 阶段六优先级需提到阶段一 |
| 3 | `Version.json` 是否被现有消费者当作应用自身的版本文件使用（本组件会整体覆盖它） | 5.3 / A-10 拆分方案是否为 breaking change |
| 4 | `Examples/Server` 与 `Test/Server` 哪个是当前推荐版本（两者已分叉，`Test/` 未纳入 git） | 阶段六改哪一份 |
| 5 | `Upgrade.exe` 是否存在可劫持的非 known-DLL 简单名加载点（需 `dumpbin /dependents`） | S-21 定级与 2.4 的 `WorkingDirectory` 是否足够 |
| 6 | net461 的 `WebClient` 是否真的接受 `file://` scheme | S-16 是否需要 scheme 白名单前置到阶段一 |
| 7 | Linux 下 `GetManifestResourceStream` 是否返回非 null | 若可达，升级包可直接提供 `Upgrade.exe` 且无来源校验 → 需提到阶段一 |
| 8 | `.gitignore` 是否仍含 `/.github`（旧清单 P1-10） | 4.2 的 CI 文件能否提交 |
