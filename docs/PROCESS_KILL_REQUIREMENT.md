# 进程收集与关闭功能需求文档

> 日期: 2026-06-24 | 版本: v2 (升级器自主收集) | 作者: LAW

---

## 1. 背景

### 1.1 现状

当前 AttnSoft.AutoUpdate 在启动升级器（Upgrade.exe）之前：

- **主程序侧**（`StartUpgradMiddleware.ExeUpdateAsync`）：仅传递当前进程 PID（`--mainPid`）给升级器，然后 `Environment.Exit(0)` 退出
- **升级器侧**（`UpgradApp.StartInstall`）：对 `--mainPid` 执行 `WaitForExit(5000)` 等待主进程退出，不主动 Kill 任何进程

**问题**：如果主程序是多进程架构（如 WPF/WinForms 主进程 + 子进程、Electron 主进程 + 渲染进程等），只有主进程 PID 被传递并等待，其他关联进程不会被关闭，导致文件被占用、升级失败。

### 1.2 参考实现

FSLib.App.SimpleUpdater 实现了进程收集与关闭机制：主程序收集 PID，传给升级器，由升级器关闭。

### 1.3 现有保护机制

`UpgradMiddleware`（第 46 行）在提取 Upgrade.exe 之前已有 `KillProcess("Upgrade")` 逻辑，按进程名杀掉残留的 Upgrade 进程。但该逻辑存在时机问题：

- 它在**提取文件之后、启动之前**执行，如果残留进程正在占用 Upgrade.exe 文件，`File.Delete(filename)` 仍需重试等待
- 按进程名 `"Upgrade"` 匹配，不够精确（可能误杀同名但非本项目的进程）

因此需要在 `StartUpgradMiddleware` 启动 Upgrade.exe **之前**也做一次确认检查。

### 1.4 设计决策

**不照搬 SimpleUpdater 的"主程序收集 → 升级器关闭"模式，改为升级器自主收集、自主关闭。**

理由：
1. **代码更少**：不需要主程序侧的收集逻辑，也不需要命令行传递 PID 列表
2. **时机更好**：升级器在执行安装的那一刻才扫描，主程序已退出，进程列表是最新状态

**但主程序在启动升级器之前，需要确保升级器没有已在运行**（防止上次升级失败残留的 Upgrade.exe 与新启动的 Upgrade.exe 冲突）。

---

## 2. 需求目标

升级器（Upgrade.exe）在执行差分安装前，自动扫描应用目录（`AppPath`）下所有正在运行的进程，逐一结束。

---

## 3. 功能设计

### 3.0 主程序侧：确保升级器未运行

在 `StartUpgradMiddleware.ExeUpdateAsync` 中，`Process.Start(Upgrade.exe)` 之前，确认应用目录下没有已运行的 Upgrade 进程。

**已有基础**：`UpgradMiddleware`（管道中前一个中间件）已有杀残留进程逻辑。但存在两个场景需要 `StartUpgradMiddleware` 再做一次：

1. 用户通过 `OnBeforeInstall` 回调直接调用 `ExeUpdateAsync`，跳过了 `UpgradMiddleware`
2. 双保险：`UpgradMiddleware` Kill 之后到 `StartUpgradMiddleware` 启动之间，理论上不应有进程出现，但作为防御性编程可以保留

**改进**：不单纯按进程名匹配，而是验证进程的主模块路径是否在**当前应用目录下**。这样既兼容 Linux（无 `.exe` 扩展名），又防止误杀。

```csharp
// StartUpgradMiddleware.ExeUpdateAsync 中，Process.Start() 之前

// 确保应用目录下没有已运行的升级器进程
KillProcessesInAppDir(context.AppPath, context.UpgradName);
```

实现方式：遍历进程，匹配进程名（不含扩展名）为 `"Upgrade"`，且 `MainModule.FileName` 以 `AppPath` 开头。

```csharp
/// <summary>
/// 杀掉应用目录下指定名称的残留进程
/// </summary>
/// <param name="appPath">应用目录</param>
/// <param name="processName">进程名（不含扩展名）</param>
private static void KillProcessInAppDir(string appPath, string processName)
{
    var name = Path.GetFileNameWithoutExtension(processName);
    foreach (var p in Process.GetProcesses())
    {
        try
        {
            if (p.ProcessName != name)
                continue;

            var mainModule = p.MainModule?.FileName;
            if (mainModule != null
                && mainModule.StartsWith(appPath, StringComparison.OrdinalIgnoreCase))
            {
                if (!p.HasExited)
                {
                    p.Kill();
                    p.WaitForExit(5000);
                    Console.WriteLine($"[StartUpgrad] Killed stale process: {name} (pid={p.Id})");
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[StartUpgrad] Failed to kill process {name} (pid={p.Id}): {ex.Message}");
        }
    }
}
```

**关键点**：同时检查 `ProcessName` 和 `MainModule.FileName` 所在目录，双重确认，防止误杀其他目录下的同名进程。

### 3.1 升级器侧：扫描并关闭应用目录进程

在 `UpgradApp.StartInstall()` 中，执行 `DifferentialCore.Dirty()` 之前，新增进程扫描与关闭步骤。

#### 3.1.1 扫描规则

遍历系统所有进程，找出**主模块文件路径以 `AppPath` 开头**的进程：

```csharp
/// <summary>
/// 扫描并关闭应用目录下的所有进程（排除自身）
/// </summary>
private static void KillProcessesInAppDir(string appPath)
{
    var selfPid = Process.GetCurrentProcess().Id;
    foreach (var p in Process.GetProcesses())
    {
        // 跳过自身
        if (p.Id == selfPid)
            continue;

        try
        {
            var mainModule = p.MainModule?.FileName;
            if (mainModule != null
                && mainModule.StartsWith(appPath, StringComparison.OrdinalIgnoreCase))
            {
                if (!p.HasExited)
                {
                    Console.WriteLine($"Killing process PID={p.Id} ({p.ProcessName})");
                    p.Kill();
                    p.WaitForExit(5000);
                }
            }
        }
        catch (Exception ex)
        {
            // 访问进程信息可能因权限被拒绝，或进程已退出
            Console.WriteLine($"Process check skipped: {ex.Message}");
        }
    }
}
```

#### 3.1.2 UpgradApp 变更

**现有**（`UpgradApp.cs:13-26`）：
```csharp
public async Task StartInstall()
{
    if (Context.MainPid.HasValue)
    {
        try
        {
            var mainProcess = Process.GetProcessById(Context.MainPid.Value);
            mainProcess.WaitForExit(5000);
        }
        catch (ArgumentException)
        {
            // 主进程已经退出，无需等待
        }
    }
    // ... 差分安装
}
```

**变更后**：
```csharp
public async Task StartInstall()
{
    // 扫描并关闭应用目录下的所有进程
    KillProcessesInAppDir(Context.AppPath);

    // ... 原有的差分安装逻辑
    await DifferentialCore.Instance?.Dirty(sourcePath, targetPath, backupDirectory);
    // ...
}
```

---

## 4. 执行时序

```
主程序 (Process A)                          升级器 (Process B: Upgrade.exe)
─────────────────                           ───────────────────────────────
StartUpgradMiddleware.InvokeAsync()
  │
  ├─ OnBeforeInstall 回调
  │
  ├─ KillProcessInAppDir()              ← 确保 AppPath 下无残留 Upgrade
  │   └─ 匹配 ProcessName + MainModule.FileName 在 AppPath 下
  │
  ├─ Process.Start(Upgrade.exe)
  │     --appPath --backupPath --patchPath --mainPid
  │
  └─ Environment.Exit(0)
                                          ↑
                                          │  Upgrade.exe 启动
                                          │
  ────────────────────────────────────────┘
  主程序已退出，此时扫描进程列表是最新状态

                                          ├─ KillProcessesInAppDir(AppPath)
                                          │   ├─ 遍历 Process.GetProcesses()
                                          │   ├─ 匹配 MainModule.FileName 以 AppPath 开头
                                          │   └─ Process.Kill() + WaitForExit(5000)
                                          │
                                          ├─ DifferentialCore.Dirty()
                                          │
                                          ├─ StartApp()
                                          │
                                          └─ 自杀
```

---

## 5. 影响范围

### 5.1 需新增的文件

| 文件 | 项目 | 说明 |
|------|------|------|
| `AttnSoft.AutoUpdate/Common/ProcessHelper.cs` | 核心库 | 新增进程工具类，封装进程扫描和 Kill 逻辑 |

### 5.1.1 ProcessHelper 设计

```csharp
public static class ProcessHelper
{
    /// <summary>
    /// 杀掉应用目录下指定名称的进程
    /// </summary>
    /// <param name="appPath">应用目录</param>
    /// <param name="processName">进程名（不含扩展名，如 "Upgrade"）</param>
    public static void KillByNameInDir(string appPath, string processName)

    /// <summary>
    /// 杀掉应用目录下的所有进程
    /// </summary>
    /// <param name="appPath">应用目录</param>
    public static void KillAllInDir(string appPath)
}
```

两个方法的共同逻辑：遍历 `Process.GetProcesses()`，匹配 `ProcessName` + `MainModule.FileName` 在 `AppPath` 下 → `Kill()` + `WaitForExit(5000)`。

**跨平台注意**：`Process.MainModule.FileName` 在 Linux 下的路径分隔符为 `/`，`AppPath` 也是 `/` 分隔，`StartsWith` 匹配不受影响。但 Linux 下进程名不含扩展名，所以 `KillByNameInDir` 必须用 `Path.GetFileNameWithoutExtension` 剥离扩展名后再比较。

### 5.1.2 需修改的文件

| 文件 | 项目 | 变更 |
|------|------|------|
| `AttnSoft.AutoUpdate/Middlewares/StartUpgradMiddleware.cs` | 核心库 | `Process.Start()` 之前调用 `ProcessHelper.KillByNameInDir` |
| `AttnSoft.AutoUpdate/Middlewares/UpgradMiddleware.cs` | 核心库 | 移除 `KillProcess` 私有方法，改用 `ProcessHelper.KillByNameInDir`；移除临时文件写入，恢复直接写入 |
| `AttnSoft.Upgrade/UpgradApp.cs` | 升级器 | 替换 `MainPid` 等待逻辑，调用 `ProcessHelper.KillAllInDir` |

### 5.2 待修复：UpgradMiddleware 临时文件写入逻辑

`UpgradMiddleware.cs` 当前使用临时文件写入（`Upgrade_{Guid}.tmp{exeExtension}`）再 `File.Move` 原子替换。但在此之前已经执行了 `KillProcess("Upgrade")` 杀掉残留进程，文件不会被占用，临时文件写入没有实际意义。

**原始版本**（提交 2c7e7a7）是直接 `File.Delete` + `File.Move`，没有临时文件。

**待恢复**：移除临时文件写入逻辑，恢复直接写入目标文件。同时注意：

- 写入前已 `KillProcess`，文件不会被占用
- 如确实存在竞争条件（Kill 后、写入前又被其他代码启动），可保留重试删除机制，但临时文件可以移除

---

## 6. 边界情况

| 场景 | 处理方式 |
|------|----------|
| 主程序已退出 | 扫描时已不在列表中，不影响 |
| 无权限访问进程信息 | `Process.MainModule` 可能抛异常，`try-catch` 忽略 |
| `Process.Kill()` 失败 | 捕获异常，记录日志，不阻断升级流程 |
| Kill 进程超时 | `WaitForExit(5000)` 超时后继续，不阻塞 |
| 应用目录下无其他进程 | 扫描结果为空，直接继续安装 |
| 同名进程在其他目录 | 通过 MainModule.FileName 目录校验，不误杀 |
| 升级器自身匹配到 KillAllInDir | 排除自身 PID（`Process.GetCurrentProcess().Id`） |

---

## 7. 测试要点

1. **单进程场景**：主程序无子进程，验证升级正常完成
2. **多进程场景**：主程序启动子进程，验证扫描到子进程并正确关闭
3. **主程序已退出**：扫描时主程序已不在，验证不报错
4. **权限不足**：部分进程无权限 Kill，验证不阻断升级
5. **升级器残留**：上次升级失败残留 Upgrade.exe，验证主程序启动前能正确杀掉
