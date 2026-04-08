# Claude Code (恢复版) 本地安装与使用指南

## 🛠️ 一、 环境准备 (Prerequisites)

Claude Code 恢复版使用了较新的前端技术栈，在开始之前，请确保您的系统已安装以下环境：

1. **Node.js** (要求 `>= 24.0.0`)
   - 建议使用 `nvm` 或 `fnm` 来管理和升级 Node 版本。
   - 检查版本：`node -v`
2. **Bun** (要求 `>= 1.3.5`)
   - 项目使用 Bun 作为主要的包管理器和运行环境。
   - 安装命令（Mac/Linux）：`curl -fsSL https://bun.sh/install | bash`
   - 检查版本：`bun -v`
3. **Git**
   - 用于拉取 GitHub 上的源码。

---

## 📥 二、 获取源码与安装 (Installation)

**1. 克隆仓库**
打开您的终端（Terminal），将 GitHub 上的源码克隆到本地计算机：
```bash
# 将下方的 URL 替换为您在 GitHub 上找到的实际仓库链接
git clone https://github.com/用户名/仓库名.git
cd 仓库名
```

**2. 安装依赖**
进入项目根目录后，使用 Bun 安装所有必要的依赖包：
```bash
bun install
```

**3. 配置环境变量 (API Key)**
由于这是与 Claude API 交互的工具，您通常需要提供 Anthropic 的 API Key。您可以在终端中临时导出，或者在项目根目录创建一个 `.env` 文件：
```bash
export ANTHROPIC_API_KEY="your-api-key-here"
```

---

## 🚀 三、 启动与运行 (Running the CLI)

项目核心是一个基于 React 和 Ink 构建的终端用户界面 (TUI)。

**1. 启动本地开发模式**
在项目根目录下，运行以下命令启动 CLI：
```bash
bun run dev
# 或者
bun run start
```
启动后，您将看到一个交互式的终端界面，可以直接在其中输入内容与 Claude 进行对话。

**2. 查看帮助与版本信息**
如果您想了解所有支持的启动参数：
```bash
bun run dev --help
bun run version
```

---

## 💻 四、 核心功能与使用说明 (Usage)

在终端界面中，除了直接输入自然语言与 AI 交流，您还可以使用内置的**斜杠命令 (Slash Commands)** 来触发特定的工作流：

* **`/advisor`**：向 AI 寻求代码架构或实现的建议。
* **`/commit`**：自动分析 Git 暂存区的变更并生成 Commit Message。
* **`/review`**：对当前代码或 Diff 进行代码审查。
* **`/init`**：初始化项目或配置文件。
* **`/clear`**：清空当前的对话上下文。

**高级运行模式：**
如果您有特殊的集成需求，可以通过 CLI 参数启动不同的模式：
* **远程控制模式** (用于 IDE 集成等)：`bun run dev remote-control`
* **后台守护进程模式**：`bun run dev daemon`
* **纯净模式** (不启动多余的背景任务)：`bun run dev --bare`

---

## ⚠️ 五、 注意事项与常见问题

1. **Source Map 降级影响**：由于项目是通过 Source Map 还原的，部分高级功能（如原生模块调用、Chrome MCP 或 Computer Use 能力）使用了 `shims/` 目录下的降级实现。如果遇到这部分功能报错，属于正常现象。
2. **依赖报错**：如果 `bun install` 过程中出现构建错误，请重点检查您的 Node.js 版本是否严格达到了 `24.0.0` 及以上。
3. **退出程序**：在终端界面中，您可以随时按下 `Ctrl + C` 或输入 `/exit` 来安全退出程序。
