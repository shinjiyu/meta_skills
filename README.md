# Common Prompt

> AI Agent 通用提示词、规则、技能与元能力的共享仓库

---

## 目录结构

```
common-prompt/
├── README.md                              # 本文件
├── INSTALL.md                             # AI Copilot 安装指南（给 AI 读的部署协议）
├── manifest.json                          # 配置分组定义（安装/回推的文件列表）
│
├── agents/                                # Subagent 定义 → .cursor/agents/
│   ├── log-analyzer.md                    # 归纳 Agent（交叉进化）
│   └── skill-miner.md                     # 进化 Agent（交叉进化）
│
├── rules/                                 # Cursor Rules → .cursor/rules/
│   ├── scope-guard.md                     # 范围守卫：基础工程优先、迭代上限
│   ├── debug-protocol.md                  # 调试协议：结构化调试、回退机制
│   ├── dependency-integration.md          # 依赖集成：ESM/CJS 验证、side-effect 库
│   ├── shell-verification.md              # Shell 验证：命令执行后结果验证
│   ├── multi-step-tasks.md                # 多步骤任务：完成性保障
│   ├── log-analyzer-enhanced.md           # 归纳 Agent 增强指引
│   └── skill-miner-enhanced.md            # 进化 Agent 增强指引
│
├── skills/                                # Cursor Skills → .cursor/skills/
│   ├── figma-implementation/SKILL.md      # Figma 设计实现工作流
│   ├── create-rule/SKILL.md               # 元技能：创建 Cursor Rule
│   ├── create-skill/                      # 元技能：创建 Cursor Skill
│   │   ├── SKILL.md
│   │   └── patterns-reference.md          # 设计模式与反模式参考
│   ├── create-subagent/SKILL.md           # 元技能：创建/配置 Subagent
│   ├── migrate-to-skills/SKILL.md         # 元技能：Rule → Skill 迁移
│   ├── update-cursor-settings/SKILL.md    # 元技能：编辑器设置管理
│   ├── log-analysis/SKILL.md              # 日志分析报告模板（交叉进化）
│   ├── skill-mining/SKILL.md              # Skill 挖掘输出规范（交叉进化）
│   └── evolution-history/                 # 进化历史追踪（交叉进化）
│       ├── SKILL.md                       # 进化历史追踪协议
│       └── sharing-protocol.md            # 跨项目共享协议
│
├── standards/                             # 文档与编码规范（参考文档，不安装）
│   ├── vibe-coding-doc-standard.md        # Vibe Coding 文档规范（AI 友好）
│   ├── code-block-doc-standard.md         # 代码块级文档规范
│   └── doc-generation-template.md         # 通用文档生成提示词模板
│
└── docs/                                  # 框架说明文档（参考文档，不安装）
    ├── meta-capabilities.md               # 元能力库架构说明
    └── cross-evolution.md                 # 交叉归纳-进化框架完整文档
```

### 设计原则

**仓库结构 = `.cursor/` 镜像。** `agents/`、`rules/`、`skills/` 三个目录与项目中的 `.cursor/agents/`、`.cursor/rules/`、`.cursor/skills/` **一一对应**。安装就是直接复制，回推也是直接反向复制。

不安装的文件（`standards/`、`docs/`）单独放在顶层，不会污染 `.cursor/` 结构。

---

## 内容分类

### Rules（规则）

Cursor IDE 中 Agent 的行为规则，通过 `.cursor/rules/` 生效。适用于任何项目。

| 规则 | 用途 | alwaysApply |
|------|------|-------------|
| scope-guard | 防止 Agent 过度工程化，限定调试迭代次数 | true |
| debug-protocol | 结构化调试流程，3 次失败强制回退 | true |
| dependency-integration | 引入新依赖前验证兼容性 | false |
| shell-verification | Shell 命令执行后验证结果 | true |
| multi-step-tasks | 多步骤任务的完成性保障 | true |

### Skills（技能）

分为两类：

| 类别 | 示例 | 用途 |
|------|------|------|
| **领域技能** | figma-implementation | 特定业务领域的工作流 |
| **元技能** | create-rule、create-skill、create-subagent、migrate-to-skills、update-cursor-settings | 创建和管理 AI 基础设施 |

### Agents（Subagent）

| Agent | 用途 |
|-------|------|
| log-analyzer | 归纳 Agent：分析 Agent 执行日志，识别缺陷与改进机会 |
| skill-miner | 进化 Agent：从分析报告中提炼模式，生成 Rule/Skill/Subagent |

两者配合实现**交叉归纳-进化框架**。详见 [docs/cross-evolution.md](docs/cross-evolution.md)

### Standards（规范）

参考文档，不安装到项目。面向人类开发者和 AI 共同使用的编写标准。

---

## 安装配置

| 配置名 | 内容 | 文件数 |
|--------|------|--------|
| `rules` | 5 条通用行为规则 | 5 |
| `skills` | 领域技能 | 1 |
| `meta` | 5 个元技能 | 6 |
| `evolution` | 交叉进化框架 + meta 依赖 | 14 |
| `full` | 以上全部 | 20 |

完整文件列表和依赖关系见 [manifest.json](manifest.json)。

---

## 使用方法

### 让 AI 自动安装（推荐）

在任意项目中对 AI Copilot 说：

> 从 `<本仓库 git 地址>` 安装进化 agent

AI 会自动拉取本仓库、读取 [INSTALL.md](INSTALL.md) 中的部署协议，将所需文件部署到当前项目的 `.cursor/` 目录下。

### 手动安装

因为仓库结构直接镜像 `.cursor/`，手动安装非常简单：

```bash
# 安装所有规则
cp common-prompt/rules/*.md your-project/.cursor/rules/

# 安装交叉进化框架
cp common-prompt/agents/*.md your-project/.cursor/agents/
cp common-prompt/rules/log-analyzer-enhanced.md your-project/.cursor/rules/
cp common-prompt/rules/skill-miner-enhanced.md your-project/.cursor/rules/
cp -r common-prompt/skills/log-analysis your-project/.cursor/skills/
cp -r common-prompt/skills/skill-mining your-project/.cursor/skills/
cp -r common-prompt/skills/evolution-history your-project/.cursor/skills/

# 安装元技能
cp -r common-prompt/skills/create-rule your-project/.cursor/skills/
cp -r common-prompt/skills/create-skill your-project/.cursor/skills/
cp -r common-prompt/skills/create-subagent your-project/.cursor/skills/
cp -r common-prompt/skills/migrate-to-skills your-project/.cursor/skills/
cp -r common-prompt/skills/update-cursor-settings your-project/.cursor/skills/
```

### 回推进化结果

项目中执行交叉进化后，直接反向复制即可回推到仓库（只回推 `manifest.json` 中列出的文件）：

```bash
# 仅回推进化框架的改进
cp your-project/.cursor/agents/log-analyzer.md common-prompt/agents/
cp your-project/.cursor/agents/skill-miner.md common-prompt/agents/
cp your-project/.cursor/rules/log-analyzer-enhanced.md common-prompt/rules/
cp your-project/.cursor/rules/skill-miner-enhanced.md common-prompt/rules/
cp your-project/.cursor/skills/log-analysis/SKILL.md common-prompt/skills/log-analysis/
cp your-project/.cursor/skills/skill-mining/SKILL.md common-prompt/skills/skill-mining/
cp your-project/.cursor/skills/evolution-history/SKILL.md common-prompt/skills/evolution-history/
```

---

## 贡献

新增内容请遵循以下分类原则：

| 类型 | 放置位置 | 说明 |
|------|----------|------|
| Agent 行为规则 | `rules/*.md` | 通用、与业务无关 |
| Subagent 定义 | `agents/*.md` | Subagent 身份与职责 |
| 领域技能 | `skills/<name>/SKILL.md` | 特定业务的工作流 |
| 元技能 | `skills/<name>/SKILL.md` | 创建 Rule/Skill/Subagent 等 |
| 文档/编写标准 | `standards/*.md` | 面向人类和 AI 的规范 |
| 框架说明文档 | `docs/*.md` | 架构文档，不安装到项目 |

**核心原则：** `agents/`、`rules/`、`skills/` 是安装到项目的内容，结构必须与 `.cursor/` 保持镜像。`standards/` 和 `docs/` 是参考文档，不参与安装。
