# Claw Code

<p align="center">
  <a href="https://github.com/ultraworkers/claw-code">ultraworkers/claw-code</a>
  ·
  <a href="./USAGE.md">使用指南</a>
  ·
  <a href="./rust/README.md">Rust 工作区</a>
  ·
  <a href="./PARITY.md">兼容性进度</a>
  ·
  <a href="./ROADMAP.md">路线图</a>
  ·
  <a href="https://discord.gg/5TUQKqFWd">UltraWorkers Discord</a>
</p>

<p align="center">
  <a href="https://star-history.com/#ultraworkers/claw-code&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ultraworkers/claw-code&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ultraworkers/claw-code&type=Date" />
      <img alt="ultraworkers/claw-code 的 Star 历史" src="https://api.star-history.com/svg?repos=ultraworkers/claw-code&type=Date" width="600" />
    </picture>
  </a>
</p>

<p align="center">
  <img src="assets/claw-hero.jpeg" alt="Claw Code" width="300" />
</p>

Claw Code 是 `claw` CLI 智能体运行框架的公开 Rust 实现。规范实现位于 [`rust/`](./rust)，当前仓库的事实来源是 **ultraworkers/claw-code**。

> [!IMPORTANT]
> 构建、认证、CLI、会话和兼容性测试流程请先阅读 [`USAGE.md`](./USAGE.md)。构建完成后建议先运行 `claw doctor` 做健康检查；crate 级别细节见 [`rust/README.md`](./rust/README.md)；当前 Rust 移植进度见 [`PARITY.md`](./PARITY.md)；容器优先的工作流见 [`docs/container.md`](./docs/container.md)。

## 当前仓库结构

- **`rust/`** - 规范 Rust 工作区和 `claw` CLI 二进制程序
- **`USAGE.md`** - 面向任务的使用指南，覆盖当前产品能力
- **`PARITY.md`** - Rust 移植兼容性状态和迁移说明
- **`ROADMAP.md`** - 当前路线图和清理待办
- **`PHILOSOPHY.md`** - 项目意图和系统设计背景
- **`src/` + `tests/`** - 配套 Python/参考工作区和审计辅助工具；不是主要运行入口

## 快速开始

> [!NOTE]
> [!WARNING]
> **`cargo install claw-code` 安装的是错误内容。** crates.io 上的 `claw-code` crate 是已弃用的占位包，只会安装 `claw-code-deprecated.exe`，而不是 `claw`。运行它只会输出 `"claw-code has been renamed to agent-code"`。**不要使用 `cargo install claw-code`。** 请从源码构建本仓库，或者安装上游二进制：
>
> ```bash
> cargo install agent-code   # 上游二进制；安装的是 'agent.exe' (Windows) / 'agent' (Unix)，不是 'agent-code'
> ```
>
> 本仓库 (`ultraworkers/claw-code`) **只能从源码构建**，请按下面的步骤操作。

```bash
# 1. 克隆并构建
git clone https://github.com/ultraworkers/claw-code
cd claw-code/rust
cargo build --workspace

# 2. 设置 API key（Anthropic API key，不是 Claude 订阅账号）
export ANTHROPIC_API_KEY="sk-ant-..."

# 3. 确认环境已正确连通
./target/debug/claw doctor

# 4. 运行一个提示词
./target/debug/claw prompt "say hello"
```

> [!NOTE]
> **Windows (PowerShell)：** 二进制文件是 `claw.exe`，不是 `claw`。请使用 `.\target\debug\claw.exe`，或者运行 `cargo run -- prompt "say hello"` 来避免手动查找路径。

### Windows 设置

**PowerShell 是受支持的 Windows 使用方式。** 你也可以选择自己熟悉的 shell。Windows 上常见的首次使用问题如下：

1. **先安装 Rust**：访问 <https://rustup.rs/> 下载并运行安装器。安装完成后关闭并重新打开终端。
2. **确认 Rust 已加入 PATH：**

   ```powershell
   cargo --version
   ```

   如果失败，请重新打开终端，或者按 Rust 安装器输出的说明设置 PATH，然后重试。

3. **克隆并构建**，PowerShell、Git Bash 或 WSL 都可以：

   ```powershell
   git clone https://github.com/ultraworkers/claw-code
   cd claw-code/rust
   cargo build --workspace
   ```

4. **运行**，PowerShell 下注意 `.exe` 和反斜杠：

   ```powershell
   $env:ANTHROPIC_API_KEY = "sk-ant-..."
   .\target\debug\claw.exe prompt "say hello"
   ```

**Git Bash / WSL** 是可选方案，不是必需项。如果你更喜欢 bash 风格路径，例如 `/c/Users/you/...` 而不是 `C:\Users\you\...`，Git Bash 通常可用。Git Bash 中出现 `MINGW64` 提示符是正常现象，不代表安装损坏。

> [!NOTE]
> **认证方式：** claw 需要使用 **API key**，例如 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 等；不支持通过 Claude 订阅账号登录。

运行工作区测试：

```bash
cd rust
cargo test --workspace
```

## 文档导航

- [`USAGE.md`](./USAGE.md) - 快速命令、认证、会话、配置和兼容性测试框架
- [`rust/README.md`](./rust/README.md) - crate 说明、CLI 能力、功能开关和工作区布局
- [`PARITY.md`](./PARITY.md) - Rust 移植的兼容性状态
- [`rust/MOCK_PARITY_HARNESS.md`](./rust/MOCK_PARITY_HARNESS.md) - 确定性 mock 服务测试框架说明
- [`ROADMAP.md`](./ROADMAP.md) - 当前路线图和待清理工作
- [`PHILOSOPHY.md`](./PHILOSOPHY.md) - 项目存在的原因以及运作方式

## 生态

Claw Code 与更广泛的 UltraWorkers 工具链一起开放开发：

- [clawhip](https://github.com/Yeachan-Heo/clawhip)
- [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)
- [oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)
- [UltraWorkers Discord](https://discord.gg/5TUQKqFWd)

## 所有权 / 关联声明

- 本仓库不声明拥有原始 Claude Code 源材料。
- 本仓库与 Anthropic 没有关联，也不由 Anthropic 背书或维护。
