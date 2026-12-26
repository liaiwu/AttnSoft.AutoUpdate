# AttnSoft.AutoUpdate

## 项目说明
轻量级、跨平台的应用程序自动升级组件，支持 .NET Framework 4.6.1 ~ .NET 10.0。

## 重要文档
- **项目分析文档**: [docs/PROJECT_ANALYSIS.md](docs/PROJECT_ANALYSIS.md) — 包含完整的架构解析、中间件管道、类行号标注、差分算法细节。**开发前必读**。
- **日志文档**: [docs/LOGGING.md](docs/LOGGING.md) — 六种日志拦截方式、`UpdateLog` 三个 sink 的行为差异、`Upgrade.exe` 的落盘与回退。改 `Log/` 下文件或 `Upgrade/Program.cs` 前先看。

## 核心架构
- 中间件管道模式（仿 ASP.NET Core），8 个中间件依次执行：CheckCompletion → CheckUpdate → Backup → Download → HashCheck → Decompress → Upgrad → StartUpgrad
- 条件编译 `#if NETFRAMEWORK` / `#if !NETFRAMEWORK` 统一代码库
- Upgrade.exe 使用 .NET 10 AOT 编译，作为 EmbeddedResource 嵌入核心库

## 项目结构
| 目录 | 说明 |
|------|------|
| `AttnSoft.AutoUpdate/` | 核心库 (NuGet 包) |
| `AttnSoft.Upgrade/` | 升级执行器 (AOT 编译) |
| `WinFormUpdate/` | WinForms 示例 (.NET Framework 4.6.1) |
| `ConsoleUpdate/` | 控制台示例 (.NET 10.0) |
| `Examples/` | 完整示例（客户端 + ASP.NET Core 服务端） |

## 编码约定
- 中文注释
- 命名空间: `AttnSoft.AutoUpdate.*`（核心库）, `GeneralUpdate.*`（共享代码）
