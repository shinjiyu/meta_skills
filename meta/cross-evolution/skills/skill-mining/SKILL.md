---
name: skill-mining
description: Skill/Rule 生成的标准流程与质量规范。skill-miner 执行日志模式挖掘、创建 Skill/Rule 时使用。
---

# Skill 挖掘输出规范

定义从 Agent 执行日志中提炼 Skill/Rule 的标准流程、质量检查清单和协作工作流。

## When to Use

- skill-miner 执行日志模式挖掘任务
- 需要创建或更新 Skill、Rule、Subagent
- 输入包含 log-analyzer 分析报告
- 需要确保输出与现有配置一致、可追溯

---

## 标准流程

### Phase 1：收集与索引

1. 搜索 `**/agent-transcripts/*.txt`
2. 建立索引：会话主题、工具序列、涉及文件、领域关键词、最终结果
3. 若输入含 log-analyzer 报告，提取问题编号和建议清单

### Phase 2：模式识别与提案

1. 按 5 类模式识别：
   - 重复工作流
   - 领域知识
   - 专业角色
   - 错误预防
   - 工具编排
2. 生成结构化提案：类型、动机、来源日志、出现频率、实现方案、优先级
3. 引用 log-analyzer 问题编号（若适用）

### Phase 3：实施前检查

1. **一致性检查**：对照 `skill-miner-enhanced` 的检查清单
2. **已有规则检索**：搜索 `.cursor/rules/`、`.cursor/skills/` 是否已有相关规则
3. **提案与实施映射**：建立提案 ID → 最终文件的对应表

### Phase 4：实施与验证

1. 创建 Skill/Rule/Subagent，遵循 Cursor 格式规范
2. 添加置信度标注
3. 输出实施报告，含提案映射表

### Phase 5：交叉验证

1. 检查新文件与现有配置是否冲突
2. 验证 frontmatter 格式正确
3. 输出最终报告

---

## 质量检查清单

### 置信度

- [ ] Reference 中含 `基于 N 次会话提炼`
- [ ] 单日志来源时含 `待多项目验证`
- [ ] 含 `来源日志：<session-id>` 追溯

### 一致性

- [ ] 提案优先级与实施阶段一致，或已说明调整理由
- [ ] 与已有 Rule 无矛盾
- [ ] 与已有 Rule 无重复

### 可追溯性

- [ ] 提案清单含 log-analyzer 问题编号引用
- [ ] 实施报告含提案 ID → 最终文件映射表
- [ ] 合并/未实施决策有说明

### 抽象层次

- [ ] 领域特定 vs 通用边界已明确
- [ ] 领域知识 → Skill，通用流程 → Rule

---

## 与归纳 Agent 协作工作流

```
log-analyzer 输出                     skill-miner 输入/输出
─────────────────────────────────────────────────────────────
P1–P3 严重问题     ──→  提炼为 Skill Known Issues 或 Rule
W1–W5 警告         ──→  提炼为 Rule 行为准则或 Skill 注意事项
优化建议           ──→  评估是否补充到 Skill「可选优化」章节
建议修复           ──→  若对应可复用模式，标注「建议 skill-miner 提炼」

skill-miner 提案   ──→  引用「来源：log-analyzer [P1]」形成双向追溯
```

### 重叠模式处理

| 场景 | 处理方式 |
|------|----------|
| 双方均识别同一模式 | 由单一真相源主导，另一方引用 |
| 归纳发现 + 进化提炼 | 进化的 Skill/Rule 中引用归纳的问题编号 |
