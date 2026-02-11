# 交叉归纳-进化框架（Cross-Evolution Framework）

> 让 AI Agent 通过交叉分析实现自我认知与持续进化，避免自指悖论和局部循环

---

## 核心思想

传统的 Agent 自我改进面临两个根本问题：

1. **自指悖论**：一个系统无法完整地分析和改进自身（哥德尔不完备）
2. **局部循环**：没有时间维度的记忆，系统会在同一组问题上反复发现、反复修复

本框架通过 **交叉分析** 解决自指问题，通过 **进化历史追踪** 解决循环问题：

- **归纳 Agent**（log-analyzer）：分析日志，识别错误模式和行为缺陷
- **进化 Agent**（skill-miner）：从日志中提炼可复用模式，生成 Skill/Rule
- **进化历史**（evolution-history）：两种模式——项目进化用本地文件，自身进化用独立 git 仓库跨项目共享

关键设计：**归纳不分析自己，进化不改进自己，历史独立存储且不可篡改。**

### 两种进化场景

| 场景 | 目的 | 历史存储 | 是否共享 |
|------|------|----------|----------|
| **项目进化** | 改进目标项目的 Rule/Skill | 项目本地 `evolution-history/` | 否 |
| **自身进化** | 改进 Agent 基础设施本身 | 独立 git 仓库（Evolution Store） | 是 |

## 架构

```
                    ┌──────────────────────────────────┐
                    │        进化历史 (Append-only)      │
                    │  manifest ← pattern-registry      │
                    │          ← round records           │
                    └────┬──────────────┬───────────────┘
                  读取历史│              │读取历史
                         │              │
          ┌──────────────▼──┐     ┌─────▼──────────────┐
          │   归纳 Agent      │     │   进化 Agent        │
          │  (log-analyzer)   │     │  (skill-miner)      │
          └──────┬────────────┘     └──────┬─────────────┘
                 │                         │
    ┌────────────┼──────────┐   ┌──────────┼──────────┐
    │            │          │   │          │          │
┌───▼───┐  ┌────▼────┐     │   │  ┌───▼───┐  ┌────▼────┐
│ 归纳1  │  │  归纳2   │     │   │  │ 进化1  │  │  进化2   │
│分析进化│  │分析归纳  │     │   │  │改进归纳│  │改进进化  │
└───┬───┘  └────┬────┘     │   │  └───┬───┘  └────┬────┘
    │   Round 1 │          │   │Round 2│           │
    ▼           ▼          │   │      ▼            ▼
  缺陷报告    缺陷报告 ────┼───┘   落地文件      落地文件
    │                      │                        │
    └──────────────────────┼────────────────────────┘
                           │
                    ┌──────▼──────────────────────────┐
                    │      写入本轮 Round Record        │
                    │      更新 Pattern Registry        │
                    │      更新 Manifest 收敛趋势       │
                    └──────────────────────────────────┘
```

**数据流**：历史读取（轮前）→ 交叉分析 → 落地文件 → 历史写入（轮后）

## 两轮执行协议

### Round 1：交叉归纳（发现问题）

| 实例 | 类型 | 分析对象 | 输出 |
|---|---|---|---|
| 归纳1 | log-analyzer | 进化 Agent 的行为模式 | 进化 Agent 的缺陷报告 |
| 归纳2 | log-analyzer | 归纳 Agent 的行为模式 | 归纳 Agent 的缺陷报告 |

两个实例**并行执行**，互不依赖。

### Round 2：交叉进化（实施改进）

| 实例 | 类型 | 改进对象 | 输入 | 输出 |
|---|---|---|---|---|
| 进化1 | skill-miner | 归纳 Agent | 归纳2 的缺陷报告 | 归纳 Agent 的增强 Rule/Skill |
| 进化2 | skill-miner | 进化 Agent | 归纳1 的缺陷报告 | 进化 Agent 的增强 Rule/Skill |

两个实例**并行执行**，各自基于 Round 1 对应的报告。

## 使用方法

### 前置条件

1. 项目中存在 `agent-transcripts/` 目录，包含 Agent 执行日志（`.txt` 文件）
2. 项目已部署 `log-analyzer` 和 `skill-miner` 两种 Subagent 定义（见下方执行步骤）
3. 已创建 Evolution Store 仓库并配置 `.cursor/evolution-store.json`（可选，首次运行时自动初始化）

### 执行步骤

```
1. 将 agents/、rules/ 和 skills/ 下的文件复制到项目对应目录：
   cp agents/*  your-project/.cursor/agents/
   cp rules/*   your-project/.cursor/rules/
   cp -r skills/* your-project/.cursor/skills/
2. 在 Cursor 中对 Agent 说：
   "启动两个归纳实例和两个进化实例，对 subagent 自身进行交叉分析"
3. Agent 将按照以下顺序自动执行：
   a. 读取进化历史（manifest + pattern-registry），执行循环检测
   b. Round 1：交叉归纳（归纳1 分析进化，归纳2 分析归纳）
   c. Round 2：交叉进化（进化1 改进归纳，进化2 改进进化）
   d. 写入本轮 Round Record，更新 Pattern Registry 和 Manifest
```

### 分析维度

归纳实例应从以下维度分析目标 Agent：

| 维度 | 关注点 |
|------|--------|
| 认知能力 | 模式识别准确性、因果推理、抽象层次 |
| 输出质量 | 结构清晰度、信息密度、证据引用、一致性 |
| 行为模式 | 工作流效率、瓶颈、偏好 |
| 元认知 | 自我局限认知、置信度、分析偏差 |
| 协作 | 与另一类 Agent 的接口、信息传递损失 |

### 进化产物

进化实例应输出：

| 产物 | 说明 |
|------|------|
| 增强 Rule | 目标 Agent 的行为增强指引 |
| 输出 Skill | 目标 Agent 的标准化输出模板 |
| 进化报告 | 改进点追溯、实施方式、能力边界 |

## 框架文件清单

| 组件 | 仓库路径 | 安装到项目 |
|------|----------|-----------|
| 归纳 Agent 定义 | `agents/log-analyzer.md` | `.cursor/agents/log-analyzer.md` |
| 进化 Agent 定义 | `agents/skill-miner.md` | `.cursor/agents/skill-miner.md` |
| 归纳 Agent 增强 | `rules/log-analyzer-enhanced.md` | `.cursor/rules/log-analyzer-enhanced.md` |
| 进化 Agent 增强 | `rules/skill-miner-enhanced.md` | `.cursor/rules/skill-miner-enhanced.md` |
| 日志分析模板 | `skills/log-analysis/SKILL.md` | `.cursor/skills/log-analysis/SKILL.md` |
| Skill 挖掘规范 | `skills/skill-mining/SKILL.md` | `.cursor/skills/skill-mining/SKILL.md` |
| 进化历史追踪 | `skills/evolution-history/SKILL.md` | `.cursor/skills/evolution-history/SKILL.md` |
| 跨项目共享协议 | `skills/evolution-history/sharing-protocol.md` | `.cursor/skills/evolution-history/sharing-protocol.md` |

> 仓库路径与项目 `.cursor/` 路径完全镜像，直接 cp 即可安装。

### 进化历史存储

根据场景使用不同的存储方式：

**项目进化** — 本地文件，位于项目根目录：
```
{project-root}/evolution-history/
├── manifest.md / pattern-registry.md     # 热区
├── rounds/                               # 近期 5 轮
└── archive/                              # 冷区
```

**自身进化** — 独立 git 仓库（Evolution Store），多项目/用户共享：
```
evolution-store.git
├── shared/universal-patterns.md          # 跨项目通用知识
└── projects/{project-id}/               # 各项目隔离区
    ├── manifest.md / pattern-registry.md
    ├── rounds/
    └── archive/
```

自身进化时，Agent 会通过 `.cursor/evolution-store.json` 连接 Store。**首次执行时主动向用户询问 git 地址，不预设默认值。** 详见 [evolution-history Skill](../skills/evolution-history/SKILL.md)。

## 设计原理

### 为什么需要交叉？

| 方式 | 问题 |
|------|------|
| 自我分析 | 哥德尔不完备：系统无法发现自身的盲点 |
| 单一外部分析 | 分析者的偏见无法被检测 |
| **交叉分析** | A 分析 B，B 分析 A → 双方盲点被对方覆盖 |

### 为什么每类 2 个实例？

- 归纳1 分析**进化** → 归纳不分析自己
- 归纳2 分析**归纳** → 由同类的「另一个实例」分析，而非自指
- 进化1 改进**归纳** → 基于归纳2 的发现，进化不改进自己
- 进化2 改进**进化** → 基于归纳1 的发现，交叉闭环

### 迭代收敛与循环检测

每执行一轮交叉分析-进化，Agent 的 Rule/Skill 会更新。进化历史系统跟踪收敛状态：

| 信号 | 含义 | 建议动作 |
|------|------|----------|
| 新发现数持续下降 | 系统在收敛 | 继续正常迭代 |
| 某模式出现 ≥3 次 | 修复不彻底或退化 | 升级为 P0，深入分析根因 |
| 连续 2 轮出现矛盾修改 | 振荡 | 冻结相关文件，人工介入 |
| 连续 3 轮无变化 | 已收敛或停滞 | 暂停进化，转为被动触发 |

建议在以下时机触发：

- 完成重大项目后
- 积累了 3+ 次 Agent 会话日志后
- 发现 Agent 反复犯同类错误时
- Manifest 显示距上轮已超过 2 周

详见 [evolution-history Skill](../skills/evolution-history/SKILL.md) 中的循环检测协议。
