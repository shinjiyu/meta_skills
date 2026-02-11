# 元能力库（Meta Capabilities）

> AI Agent 自我构建与自我进化的基础设施

---

## 设计理念

普通的 Rules/Skills 告诉 Agent **如何做业务**，而元能力库告诉 Agent **如何构建自己**。

这是一个自举系统：

```
业务层    ← Rules/Skills 指导 Agent 完成具体工作
             ↑ 由元技能生成
元技能层  ← 5 个核心技能：创建 Rule、创建 Skill、创建 Subagent、迁移、配置
             ↑ 由交叉进化持续改进
元框架层  ← 交叉归纳-进化：Agent 之间互相分析、互相改进
```

## 组成部分

### 1. 元技能（Meta Skills）

5 个核心技能，覆盖 Cursor AI Agent 基础设施的创建和管理：

| 技能 | 路径 | 用途 |
|------|------|------|
| **create-rule** | `skills/create-rule/` | 创建 Cursor Rule（.cursor/rules/*.md） |
| **create-skill** | `skills/create-skill/` | 创建 Cursor Skill（.cursor/skills/*/SKILL.md） |
| **create-subagent** | `skills/create-subagent/` | 创建和配置 Subagent |
| **migrate-to-skills** | `skills/migrate-to-skills/` | 将 Rules 迁移为 Skills（提升复用性） |
| **update-cursor-settings** | `skills/update-cursor-settings/` | 修改 Cursor/VSCode 编辑器设置 |

这 5 个技能是"造工具的工具"——Agent 通过它们为自己或其他项目创建 Rules、Skills、Subagents。

### 2. 交叉归纳-进化框架（Cross-Evolution）

通过 **两类 Agent 交叉分析** 实现持续自我改进，规避哥德尔式自指困境：

| 组件 | 路径 | 用途 |
|------|------|------|
| 框架说明 | `docs/cross-evolution.md` | 完整的架构与执行协议 |
| 归纳 Agent 定义 | `agents/log-analyzer.md` | 归纳 Subagent 身份与职责 |
| 进化 Agent 定义 | `agents/skill-miner.md` | 进化 Subagent 身份与职责 |
| 归纳 Agent 增强 | `rules/log-analyzer-enhanced.md` | 归纳能力的行为指引 |
| 进化 Agent 增强 | `rules/skill-miner-enhanced.md` | 进化能力的行为指引 |
| 日志分析模板 | `skills/log-analysis/SKILL.md` | 归纳输出标准化 |
| Skill 挖掘规范 | `skills/skill-mining/SKILL.md` | 进化输出标准化 |
| 进化历史追踪 | `skills/evolution-history/SKILL.md` | 双模式（项目本地 / git 共享）、循环检测、收敛指标 |

详见 [Cross-Evolution 完整文档](cross-evolution.md)

## 两者的关系

```
交叉进化发现问题
  → "Agent 需要更好的调试 Rule"
  → 调用 create-rule 技能生成 Rule
  → Rule 在业务中生效
  → 下一轮交叉进化评估效果
  → 循环
```

| 步骤 | 使用组件 | 产出 |
|------|----------|------|
| 发现问题 | cross-evolution（归纳） | 缺陷报告 |
| 提出方案 | cross-evolution（进化） | Skill/Rule 提案 |
| 生成文件 | create-rule / create-skill | .md 文件 |
| 验证效果 | 下一轮 cross-evolution | 改进度评估 |

## 使用方法

### 引入元技能到项目

```bash
cp -r common-prompt/skills/create-rule your-project/.cursor/skills/
cp -r common-prompt/skills/create-skill your-project/.cursor/skills/
cp -r common-prompt/skills/create-subagent your-project/.cursor/skills/
```

### 引入交叉进化到项目

```bash
cp common-prompt/agents/* your-project/.cursor/agents/
cp common-prompt/rules/log-analyzer-enhanced.md your-project/.cursor/rules/
cp common-prompt/rules/skill-miner-enhanced.md your-project/.cursor/rules/
cp -r common-prompt/skills/log-analysis your-project/.cursor/skills/
cp -r common-prompt/skills/skill-mining your-project/.cursor/skills/
cp -r common-prompt/skills/evolution-history your-project/.cursor/skills/
```

### 全部引入

推荐使用 `manifest.json` 驱动的自动安装，或参考 [INSTALL.md](../INSTALL.md)。

## 演进路线

- [x] 5 个核心元技能
- [x] 交叉归纳-进化框架
- [x] 进化历史追踪：双模式（项目本地 / git 共享）、热冷分层、循环检测
- [ ] 自动化触发：达到日志阈值自动启动交叉进化
- [ ] 跨项目学习：从多个项目的 agent-transcripts 中提炼通用模式
