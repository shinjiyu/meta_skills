# AI Copilot 安装指南

> **本文件的读者是 AI Agent / Copilot，不是人类。**
> 当用户提供本仓库的 git 地址并要求你"安装"或"部署"其中的能力时，请按以下协议执行。

---

## 快速理解

本仓库是一个 AI Agent 能力库，结构直接镜像 `.cursor/` 目录：

```
common-prompt/
├── agents/      → .cursor/agents/
├── rules/       → .cursor/rules/
├── skills/      → .cursor/skills/
├── manifest.json  ← 配置分组定义
├── standards/     ← 参考文档（不安装）
└── docs/          ← 框架说明文档（不安装）
```

你的任务是将用户需要的部分部署到**当前工作项目**的 `.cursor/` 目录下。

## 第一步：获取仓库

将本仓库克隆到一个**临时目录**，不要污染用户的项目目录。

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
| `evolution` | "安装进化 agent" / "安装交叉进化" / "安装自进化框架" | 完整交叉进化框架（Subagents + Rules + Skills + 历史追踪）+ meta 依赖 |
| `full` | "全部安装" / "安装所有能力" | 以上全部 |

### 意图不明确时

如果无法判断用户想要哪个配置，列出上表让用户选择。**不要擅自安装全部。**

---

## 第三步：执行部署

### 核心原则：仓库结构直接镜像 `.cursor/`

本仓库的 `agents/`、`rules/`、`skills/` 目录与项目中的 `.cursor/agents/`、`.cursor/rules/`、`.cursor/skills/` **一一对应**。安装就是直接复制。

### 确定文件列表

读取 `manifest.json`，根据选定的配置获取文件列表。若配置有 `includes`，递归展开依赖。

### 目标目录结构

确保当前项目存在以下目录，不存在则创建：

```
{项目根目录}/
└── .cursor/
    ├── agents/      ← Subagent 定义
    ├── rules/       ← 行为规则
    └── skills/      ← 技能
```

### 复制文件

从克隆的临时目录直接复制到项目对应目录。**路径完全对称**：

```
仓库: agents/log-analyzer.md  → 项目: .cursor/agents/log-analyzer.md
仓库: rules/scope-guard.md    → 项目: .cursor/rules/scope-guard.md
仓库: skills/log-analysis/    → 项目: .cursor/skills/log-analysis/
```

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
  - Agents: {n} 个
  - Rules: {n} 个
  - Skills: {n} 个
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

## 附录：回推协议

当用户在项目中执行自身进化后，需要将改进回推到本仓库时：

### 回推步骤

1. 克隆本仓库到临时目录
2. **直接反向复制**（路径完全对称）：
   ```
   项目: .cursor/agents/*  → 仓库: agents/*
   项目: .cursor/rules/*   → 仓库: rules/*
   项目: .cursor/skills/*  → 仓库: skills/*
   ```
3. 只复制属于本仓库的文件（参考 `manifest.json` 中的文件列表），不要复制项目特有的 agent/rule/skill
4. 对比差异（`git diff`），确认仅包含进化改进
5. commit + push

### 注意

- **不要**回推项目特有的 agent（如 `creature-generator.md`），只回推 `manifest.json` 中列出的文件
- 回推前先 `git pull` 确保无冲突

---

## 附录：升级协议

当用户要求"升级"或"更新"已安装的能力时：

1. 重新克隆仓库到临时目录
2. 对比已安装文件与新版本的差异
3. 列出有变更的文件，让用户确认
4. 按用户确认执行更新
5. 清理临时目录
