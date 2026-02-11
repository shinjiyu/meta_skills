# Common Prompt

> AI Agent 通用提示词、规则、技能与元能力的共享仓库

---

## 目录结构

```
common-prompt/
├── README.md                              # 本文件
├── INSTALL.md                             # AI Copilot 安装指南（给 AI 读的部署协议）
│
├── standards/                             # 文档与编码规范
│   ├── vibe-coding-doc-standard.md        # Vibe Coding 文档规范（AI 友好）
│   ├── code-block-doc-standard.md         # 代码块级文档规范
│   └── doc-generation-template.md         # 通用文档生成提示词模板
│
├── rules/                                 # Cursor Rules（通用行为规则）
│   ├── scope-guard.md                     # 范围守卫：基础工程优先、迭代上限
│   ├── debug-protocol.md                  # 调试协议：结构化调试、回退机制
│   ├── dependency-integration.md          # 依赖集成：ESM/CJS 验证、side-effect 库
│   ├── shell-verification.md              # Shell 验证：命令执行后结果验证
│   └── multi-step-tasks.md                # 多步骤任务：完成性保障
│
├── skills/                                # Cursor Skills（领域技能）
│   └── figma-implementation/
│       └── SKILL.md                       # Figma 设计实现工作流
│
└── meta/                                  # 元能力库（自我构建与自我进化）
    ├── README.md                          # 元能力库说明
    ├── skills/                            # 元技能（构建 AI 基础设施）
    │   ├── create-rule/SKILL.md           # 创建 Cursor Rule
    │   ├── create-skill/
    │   │   ├── SKILL.md                  # 创建 Cursor Skill
    │   │   └── patterns-reference.md     # 设计模式与反模式参考
    │   ├── create-subagent/SKILL.md       # 创建/配置 Subagent
    │   ├── migrate-to-skills/SKILL.md     # Rule → Skill 迁移
    │   └── update-cursor-settings/SKILL.md # 编辑器设置管理
    └── cross-evolution/                   # 交叉归纳-进化框架
        ├── README.md                      # 框架说明与使用指南
        ├── agents/
        │   ├── log-analyzer.md            # 归纳 Agent Subagent 定义
        │   └── skill-miner.md             # 进化 Agent Subagent 定义
        ├── rules/
        │   ├── log-analyzer-enhanced.md   # 归纳 Agent 增强指引
        │   └── skill-miner-enhanced.md    # 进化 Agent 增强指引
        └── skills/
            ├── log-analysis/
            │   └── SKILL.md               # 日志分析报告模板
            ├── skill-mining/
            │   └── SKILL.md               # Skill 挖掘输出规范
            └── evolution-history/
                ├── SKILL.md               # 进化历史追踪协议
                └── sharing-protocol.md    # 跨项目共享协议
```

## 内容分类

### Standards（规范）

项目文档和代码注释的编写标准，面向人类开发者和 AI 共同使用。

### Rules（规则）

Cursor IDE 中 Agent 的行为规则，通过 `.cursor/rules/` 生效。适用于任何项目。

| 规则 | 用途 | alwaysApply |
|------|------|-------------|
| scope-guard | 防止 Agent 过度工程化，限定调试迭代次数 | true |
| debug-protocol | 结构化调试流程，3 次失败强制回退 | true |
| dependency-integration | 引入新依赖前验证兼容性 | false |
| shell-verification | Shell 命令执行后验证结果 | true |
| multi-step-tasks | 多步骤任务的完成性保障 | true |

### Skills（领域技能）

Cursor IDE 中 Agent 的可复用技能，通过 `.cursor/skills/` 生效。面向具体业务领域。

### Meta（元能力库）

**Agent 自我构建与自我进化的基础设施。** 详见 [元能力库说明](meta/README.md)

分为两个层面：

| 层面 | 路径 | 说明 |
|------|------|------|
| **元技能** | `meta/skills/` | 5 个核心技能：创建 Rule、Skill、Subagent，迁移，配置 |
| **交叉进化** | `meta/cross-evolution/` | 归纳 + 进化 Agent 交叉分析 + 双模式历史追踪（项目本地 / git 共享） |

元技能是"造工具的工具"，交叉进化是"改进工具的框架"，Evolution Store 是"跨项目共享的进化记忆"。三者形成闭环：

```
git pull 历史 → 交叉进化发现缺陷 → 元技能生成 Rule/Skill → 业务验证 → git push 历史 → 下一轮/其他项目受益
```

## 使用方法

### 让 AI 自动安装（推荐）

在任意项目中对 AI Copilot 说：

> 从 `<本仓库 git 地址>` 安装进化 agent

AI 会自动拉取本仓库、读取 [INSTALL.md](INSTALL.md) 中的部署协议，将所需文件部署到当前项目的 `.cursor/` 目录下。支持 5 种安装配置：`rules`、`skills`、`meta`、`evolution`、`full`。

### 手动安装

以下是手动复制的方式，适用于不支持自动部署的场景。

### 在项目中使用 Rules

```bash
cp common-prompt/rules/scope-guard.md your-project/.cursor/rules/
cp common-prompt/rules/debug-protocol.md your-project/.cursor/rules/
```

### 在项目中使用领域 Skills

```bash
cp -r common-prompt/skills/figma-implementation your-project/.cursor/skills/
```

### 引入元技能

```bash
# 复制需要的元技能到项目
cp -r common-prompt/meta/skills/create-rule your-project/.cursor/skills/
cp -r common-prompt/meta/skills/create-skill your-project/.cursor/skills/
cp -r common-prompt/meta/skills/create-subagent your-project/.cursor/skills/
```

### 引入交叉进化框架

```bash
cp common-prompt/meta/cross-evolution/agents/* your-project/.cursor/agents/
cp common-prompt/meta/cross-evolution/rules/* your-project/.cursor/rules/
cp -r common-prompt/meta/cross-evolution/skills/* your-project/.cursor/skills/
```

详见 [Cross-Evolution README](meta/cross-evolution/README.md)

### 全量引入元能力

```bash
# 一次性复制所有元能力到项目
cp -r common-prompt/meta/skills/* your-project/.cursor/skills/
cp common-prompt/meta/cross-evolution/agents/* your-project/.cursor/agents/
cp common-prompt/meta/cross-evolution/rules/* your-project/.cursor/rules/
cp -r common-prompt/meta/cross-evolution/skills/* your-project/.cursor/skills/
```

## 贡献

新增内容请遵循以下分类原则：

| 类型 | 放置位置 | 说明 |
|------|----------|------|
| 文档/代码编写标准 | `standards/` | 面向人类和 AI 的规范 |
| Agent 行为规则 | `rules/` | 通用、与业务无关 |
| 领域可复用技能 | `skills/<name>/SKILL.md` | 特定业务领域的工作流 |
| 元技能（构建 AI 基础设施） | `meta/skills/<name>/SKILL.md` | 创建 Rule/Skill/Subagent 等 |
| 元框架（自我进化） | `meta/<framework>/` | 交叉分析、持续改进方法论 |
