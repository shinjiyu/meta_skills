# Common Prompt

> AI Agent 通用提示词、规则、技能和工作框架的共享仓库

---

## 目录结构

```
common-prompt/
├── README.md                              # 本文件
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
├── skills/                                # Cursor Skills（通用技能）
│   └── figma-implementation/
│       └── SKILL.md                       # Figma 设计实现工作流
│
└── frameworks/                            # 元工作框架
    └── cross-evolution/                   # 交叉归纳-进化框架
        ├── README.md                      # 框架说明与使用指南
        ├── rules/
        │   ├── log-analyzer-enhanced.md   # 归纳 Agent 增强指引
        │   └── skill-miner-enhanced.md    # 进化 Agent 增强指引
        └── skills/
            ├── log-analysis/
            │   └── SKILL.md               # 日志分析报告模板
            └── skill-mining/
                └── SKILL.md               # Skill 挖掘输出规范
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

### Skills（技能）

Cursor IDE 中 Agent 的可复用技能，通过 `.cursor/skills/` 生效。

### Frameworks（框架）

高阶的 Agent 工作方法论。目前包含：

- **Cross-Evolution（交叉归纳-进化）**：通过两类 Agent 交叉分析实现持续自我改进，避免自指悖论。详见 [框架文档](frameworks/cross-evolution/README.md)

## 使用方法

### 在项目中使用 Rules

```bash
# 复制需要的规则到项目
cp common-prompt/rules/scope-guard.md your-project/.cursor/rules/
cp common-prompt/rules/debug-protocol.md your-project/.cursor/rules/
```

### 在项目中使用 Skills

```bash
# 复制需要的技能到项目
cp -r common-prompt/skills/figma-implementation your-project/.cursor/skills/
```

### 使用交叉归纳-进化框架

```bash
# 复制框架的全部文件
cp -r common-prompt/frameworks/cross-evolution/rules/* your-project/.cursor/rules/
cp -r common-prompt/frameworks/cross-evolution/skills/* your-project/.cursor/skills/
```

详见 [Cross-Evolution README](frameworks/cross-evolution/README.md)

## 贡献

新增内容请遵循以下分类原则：

| 类型 | 放置位置 | 说明 |
|------|----------|------|
| 文档/代码编写标准 | `standards/` | 面向人类和 AI 的规范 |
| Agent 行为规则 | `rules/` | 通用、与业务无关 |
| Agent 可复用技能 | `skills/<name>/SKILL.md` | 特定领域的工作流 |
| 元方法论/框架 | `frameworks/<name>/` | 高阶工作方法 |
