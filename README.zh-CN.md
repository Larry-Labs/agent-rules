<p align="center">
  <img src="./docs/assets/agent-rules.svg" width="100%" alt="Agent Rules">
</p>

<p align="center">
  <strong>面向 AI 编程助手的精简工程工作模型。</strong><br>
  明确目标，限定权限，用证据验收结果。
</p>

<p align="center">
  <a href="./AGENTS.md"><img alt="AGENTS.md" src="https://img.shields.io/badge/指令文件-AGENTS.md-316fba?style=flat-square"></a>
  <a href="./LICENSE"><img alt="许可证: MIT" src="https://img.shields.io/badge/许可证-MIT-0f897b?style=flat-square"></a>
  <a href="./scripts/"><img alt="同步脚本" src="https://img.shields.io/badge/同步-Bash%20%2B%20PowerShell-0f897b?style=flat-square"></a>
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  简体中文 ·
  <a href="./AGENTS.md">查看规则</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#设计原则">设计原则</a>
</p>

# Agent Rules

<code>agent-rules</code> 是一套可跨工具复用的 AI 编程助手指令集。

它定义了工程师与 Agent 之间的工作契约：

- 哪些事情可以由 Agent 自主决定
- 哪些操作必须获得明确授权
- 需要多少证据才能声明任务完成
- 全局、项目和任务级指令如何分工

仓库包含一份规范文件 [<code>AGENTS.md</code>](./AGENTS.md)，以及用于同步到其他 Agent 环境的可选脚本。

## 设计原则

### 1. 先定义结果，再决定过程

先说明任务完成后应该达到什么结果，再补充相关背景、边界和验证方式。在风险可控且项目惯例明确的情况下，把常规实现选择交给 Agent 自主完成。

### 2. 权限必须明确

把仓库访问、生产环境访问和外部系统访问视为不同权限。破坏性操作、部署、外部写入和代码提交都需要授权。整个流程中都要保护机密信息。

发现密钥时，先提醒用户并进行安全检查，不默认中断开发任务。用户明确授权后，可以通过环境变量或批准的密钥存储继续进行本地开发。密钥不得输出、提交、写入源代码、放进截图或发送到外部服务。

### 3. 用证据判断完成

代码修改、编译通过、本地测试、部署完成、实机检查和用户验收是不同状态。最终报告只能声明现有证据能够证明的结果。

### 4. 指令需要分层

跨项目的行为规范放在全局文件。架构、工具链、命令和硬件约束放在项目文件。专业化、可重复的流程放在 Skill 或任务级指令中。

### 5. 自主性有边界

Agent 应该主动调查、根据项目惯例选择合理方案、处理一般障碍并继续已授权的工作。当下一步需要重大决策、额外权限或无法获得的证据时，应停止并说明原因。

## 指令架构

| 层级 | 作用 | 典型内容 |
| --- | --- | --- |
| 全局 | 跨项目通用的工程行为 | 授权、安全、证据、沟通 |
| 项目 | 当前仓库的专属知识 | 架构、命令、约定、部署 |
| 任务 | 当前要完成的目标 | 结果、背景、边界、验收标准 |
| Skill | 可重复使用的专业流程 | 代码审查、前端、文档、发布 |

这种分层可以控制全局上下文规模，避免把项目细节变成所有项目都必须遵守的规则。

## 执行模型

对于非简单任务，Agent 在修改前应明确四件事：

~~~text
Outcome       最终应该达到什么结果？
Context       哪些文件、系统和约束与任务相关？
Boundaries    哪些内容不能改，哪些操作需要授权？
Verification  用什么证据证明已经完成？
~~~

随后根据风险决定调查深度，实施最小的完整改动，运行最有价值的检查，并同时报告已验证结果和剩余缺口。

## 快速开始

全局安装前，请先阅读 [<code>AGENTS.md</code>](./AGENTS.md)。

### 在 macOS 或 Linux 上使用 Codex

~~~bash
git clone https://github.com/Larry-Labs/agent-rules.git
cd agent-rules
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
~~~

如果已经存在全局指令文件，请在覆盖提示中选择不覆盖，然后比较两个文件，再决定需要合并哪些内容：

~~~bash
diff -u ~/.codex/AGENTS.md AGENTS.md
~~~

修改全局指令后，请开启新的会话。

### 其他 Agent 环境

仓库提供可选的同步脚本，可以将同一份规范写入多个工具使用的全局指令文件。

写入前先预览目标：

~~~bash
bash scripts/sync.sh --dry-run       # macOS / Linux
.\scripts\sync.ps1 -DryRun           # Windows PowerShell
~~~

完整同步可能覆盖多个工具的现有指令。执行前请核对目标列表，并备份本地自定义内容。

## 可验证的交付

一个合格的完成报告，应让读者清楚看到证据和剩余不确定性：

| 阶段 | 示例 |
| --- | --- |
| 复现 | 设备唤醒后失败，因为音频输入流早于设备就绪信号重新打开。 |
| 修改 | 将音频流初始化移动到设备就绪信号之后。 |
| 已验证 | 回归测试和本地构建均已通过。 |
| 未验证 | 未向设备部署固件，因此实机录音仍未验证。 |

以上仅为示例。具体项目应自行定义测试方式和验收标准。

## 方法论与参考来源

本项目独立整理了以下公开方法论：

- **OpenAI**　关注 Codex 的结果导向工作方式、明确约束、验证依据和基于证据的完成判断。参考 [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) 和 [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)。
- **GitHub**　关注仓库级上下文、作用域明确的定制指令，以及将专业流程放入 Skill 或 Custom Agent。参考 [Customize Copilot for your project](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-copilot-overview) 和 [Comparing Copilot customizations](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/comparing-customizations)。
- **Google Cloud**　关注行动轨迹评估、权限控制、可观测性，以及生产 Agent 的分阶段发布。参考 [A developer's guide to production-ready AI agents](https://cloud.google.com/blog/products/ai-machine-learning/a-devs-guide-to-production-ready-ai-agents)。

本项目将这些理念结合起来，并根据跨工具使用场景做了独立取舍。以上公司只是公开实践的参考来源，<code>agent-rules</code> 与 OpenAI、GitHub、Google Cloud 均无隶属、赞助或官方背书关系。

## 参与贡献

建议提交修改时说明：

1. 一个具体的失败模式或重复出现的问题
2. 能解决问题的最小规则
3. 能验证修改效果的代表性任务

请保持指令集简洁，并同步维护英文和简体中文说明。

## 许可证

采用 [MIT 许可证](./LICENSE)。初始规则集基于 [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md) 改编。
