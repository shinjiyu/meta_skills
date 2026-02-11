# AI Copilot 安装指南

> **本文件的读者是 AI Agent / Copilot，不是人类。**
> 当用户提供本仓库的 git 地址并要求你"安装"或"部署"其中的能力时，请按以下协议执行。

---

## 快速理解

本仓库是一个 AI Agent 能力库，包含 Rules（行为规则）、Skills（可复用技能）、Subagent 定义和一套交叉自进化框架。你的任务是将用户需要的部分部署到**当前工作项目**的 `.cursor/` 目录下。

## 第一步：获取仓库

将本仓库克隆到一个**临时目录**，不要污染用户的项目目录。

```
推荐位置：{用户临时目录}/common-prompt-install/
```

```bash
git clone <用户提供的 git 地址> <临时目录>
```

> 如果用户给的是 HTTPS 链接且需要认证，先询问用户是否有访问权限。

---

## 第二步：确认安装配置

### 安装配置选择

向用户确认要安装哪个配置。如果用户的意图已经明确（如"安装进化 agent"），直接匹配对应配置，无需再问。

| 配置名 | 用户可能的说法 | 包含内容 |
|--------|---------------|----------|
| `rules` | "安装规则" / "安装 rules" | 5 条通用行为规则 |
| `skills` | "安装业务技能" | 领域技能（如 Figma 实现） |
| `meta` | "安装元技能" / "安装自构建能力" | 5 个元技能（创建 Rule/Skill/Subagent 等） |
| `evolution` | "安装进化 agent" / "安装交叉进化" / "安装自进化框架" | 完整交叉进化框架（Subagents + Rules + Skills + 历史追踪） |
| `full` | "全部安装" / "安装所有能力" | 以上全部 |

### 意图不明确时

如果无法判断用户想要哪个配置，列出上表让用户选择。**不要擅自安装全部。**

---

## 第三步：执行部署

### 目标目录结构

确保当前项目存在以下目录，不存在则创建：

```
{项目根目录}/
└── .cursor/
    ├── agents/      ← Subagent 定义
    ├── rules/       ← 行为规则
    └── skills/      ← 技能
```

### 文件映射表

从克隆的临时目录复制文件到当前项目。**保持目录结构，按需复制。**

#### 配置：`rules`

| 源路径（仓库内） | 目标路径（项目内） |
|------------------|-------------------|
| `rules/scope-guard.md` | `.cursor/rules/scope-guard.md` |
| `rules/debug-protocol.md` | `.cursor/rules/debug-protocol.md` |
| `rules/dependency-integration.md` | `.cursor/rules/dependency-integration.md` |
| `rules/shell-verification.md` | `.cursor/rules/shell-verification.md` |
| `rules/multi-step-tasks.md` | `.cursor/rules/multi-step-tasks.md` |

#### 配置：`skills`

| 源路径 | 目标路径 |
|--------|---------|
| `skills/figma-implementation/SKILL.md` | `.cursor/skills/figma-implementation/SKILL.md` |

> 随着仓库更新，`skills/` 下可能新增更多技能，部署时应扫描 `skills/` 下所有 `*/SKILL.md` 一并复制。

#### 配置：`meta`

| 源路径 | 目标路径 |
|--------|---------|
| `meta/skills/create-rule/SKILL.md` | `.cursor/skills/create-rule/SKILL.md` |
| `meta/skills/create-skill/SKILL.md` | `.cursor/skills/create-skill/SKILL.md` |
| `meta/skills/create-skill/patterns-reference.md` | `.cursor/skills/create-skill/patterns-reference.md` |
| `meta/skills/create-subagent/SKILL.md` | `.cursor/skills/create-subagent/SKILL.md` |
| `meta/skills/migrate-to-skills/SKILL.md` | `.cursor/skills/migrate-to-skills/SKILL.md` |
| `meta/skills/update-cursor-settings/SKILL.md` | `.cursor/skills/update-cursor-settings/SKILL.md` |

#### 配置：`evolution`

**Subagent 定义：**

| 源路径 | 目标路径 |
|--------|---------|
| `meta/cross-evolution/agents/log-analyzer.md` | `.cursor/agents/log-analyzer.md` |
| `meta/cross-evolution/agents/skill-miner.md` | `.cursor/agents/skill-miner.md` |

**Rules：**

| 源路径 | 目标路径 |
|--------|---------|
| `meta/cross-evolution/rules/log-analyzer-enhanced.md` | `.cursor/rules/log-analyzer-enhanced.md` |
| `meta/cross-evolution/rules/skill-miner-enhanced.md` | `.cursor/rules/skill-miner-enhanced.md` |

**Skills（含子目录）：**

| 源路径 | 目标路径 |
|--------|---------|
| `meta/cross-evolution/skills/log-analysis/SKILL.md` | `.cursor/skills/log-analysis/SKILL.md` |
| `meta/cross-evolution/skills/skill-mining/SKILL.md` | `.cursor/skills/skill-mining/SKILL.md` |
| `meta/cross-evolution/skills/evolution-history/SKILL.md` | `.cursor/skills/evolution-history/SKILL.md` |
| `meta/cross-evolution/skills/evolution-history/sharing-protocol.md` | `.cursor/skills/evolution-history/sharing-protocol.md` |

**同时包含 `meta` 配置的全部文件**（进化框架依赖元技能来创建产物）。

#### 配置：`full`

上述所有配置的合集。

---

## 第四步：冲突处理

复制前检查目标路径是否已存在同名文件：

| 情况 | 处理方式 |
|------|----------|
| 目标文件不存在 | 直接复制 |
| 目标文件存在且内容相同 | 跳过，告知用户"已是最新" |
| 目标文件存在且内容不同 | **停下来问用户**：是覆盖、跳过、还是合并？ |

**绝不静默覆盖用户已修改的文件。**

---

## 第五步：验证与清理

### 验证清单

部署完成后，逐项检查：

- [ ] `.cursor/rules/` 下的 `.md` 文件都包含有效的 YAML frontmatter（`description`、`globs`、`alwaysApply`）
- [ ] `.cursor/skills/` 下的 `SKILL.md` 文件都包含有效的 YAML frontmatter（`name`、`description`）
- [ ] `.cursor/agents/` 下的 `.md` 文件都包含有效的 YAML frontmatter（`name`、`description`）
- [ ] 如果安装了 `evolution` 配置，确认 `log-analyzer` 和 `skill-miner` 的依赖组件（Rules + Skills）都已就位

### 清理

删除第一步创建的临时目录。

### 向用户报告

输出安装摘要：

```
已安装配置：{配置名}
部署文件数：{N} 个
  - Rules: {n} 个
  - Skills: {n} 个
  - Subagents: {n} 个
跳过（已存在）：{n} 个
目标项目：{项目路径}
```

如果安装了 `evolution` 配置，额外提示：

```
交叉进化框架已就绪。使用方法：
1. 积累 Agent 执行日志到 agent-transcripts/ 目录
2. 对我说："启动交叉进化，分析最近的 Agent 日志"
```

---

## 附录：升级协议

当用户要求"升级"或"更新"已安装的能力时：

1. 重新克隆仓库到临时目录
2. 对比已安装文件与新版本的差异
3. 列出有变更的文件，让用户确认
4. 按用户确认执行更新
5. 清理临时目录
