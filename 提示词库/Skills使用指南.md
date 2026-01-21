# 🎯 推荐 Skills 使用指南

## 针对你的公众号创作场景，以下 Skills 最有价值

---

## 🌟 高度推荐（P0）

### 1. superpowers:brainstorming
**使用场景**：
- 开发新选题前，头脑风暴可能的方向
- 规划系列文章前，探索内容框架
- 遇到创作瓶颈时，寻找新思路

**典型用法**：
```
@brainstorming 
我想写一篇关于"技术人如何建立个人知识体系"的文章，
帮我头脑风暴3-5个不同的切入角度
```

---

### 2. superpowers:writing-plans
**使用场景**：
- 制定月度/季度内容规划
- 规划一个系列文章的完整结构
- 设计知识体系课程的框架

**典型用法**：
```
@planning 
帮我制定2025年Q1的内容规划，
主题围绕"AI辅助知识管理"，
每月3篇文章，要求有递进关系
```

---

### 3. antigravity-prd-writer
**使用场景**：
- 规划系列文章时，像写产品需求一样设计内容
- 定义每篇文章的目标、读者、核心价值
- 设计知识体系的"产品形态"

**典型用法**：
```
使用 antigravity-prd-writer 技能，
帮我写一个"知识体系构建系列"的PRD
```

---

## 💡 建议使用（P1）

### 4. antigravity-python-ai
**使用场景**：
- 写"AI 辅助学习"相关文章时，获取实践案例
- 探索 AI 工具在知识管理中的应用
- 技术文章涉及代码示例时

**典型用法**：
```
使用 antigravity-python-ai 技能，
帮我找几个用 Python 实现 AI 知识管理的案例
```

---

### 5. superpowers:writing-skills
**使用场景**：
- 想要创建自己的自定义 Skill（如"知识体系构建师"）
- 优化现有的 Agent 配置
- 将常用的 Prompt 固化为可复用的 Skill

**典型用法**：
```
@writing-skills 
我想创建一个"选题优化"的 Skill，
帮我检查这个 Prompt 的结构和逻辑
```

---

### 6. superpowers:subagent-driven-development
**使用场景**：
- 需要多个 AI 并行工作（如同时写大纲、查资料、找案例）
- 复杂内容创作任务分解
- 需要持续跟踪的多步骤任务

**典型用法**：
```
@subagent-driven-development 
帮我完成以下任务：
- 探索：找3个知识管理的成功案例
- 写作：写一篇文章大纲
- 审核：检查大纲是否符合风格要求
```

---

## 📚 参考使用（P2）

### 7. antigravity-code-style
**使用场景**：
- 文章涉及代码示例时，统一代码风格
- 写技术教程时，确保代码规范
- 分享编程最佳实践时

---

### 8. superpowers:verification-before-completion
**使用场景**：
- 文章发布前，检查是否满足所有要求
- 验证文章是否遵循了账号风格
- 确保没有使用禁用词

---

## 🎓 学习建议

### 初学者（1-2周）
重点掌握：
1. `brainstorming` - 用于选题头脑风暴
2. `writing-plans` - 用于规划系列文章

### 进阶（1个月）
补充掌握：
3. `prd-writer` - 像设计产品一样设计内容
4. `writing-skills` - 开始创建自己的 Skill

### 熟练后（3个月+）
深度使用：
5. `subagent-driven-development` - 用子代理提升效率
6. 组合使用多个 Skill

---

## 🔧 自定义 Skill 想法

基于你的场景，可以考虑创建以下自定义 Skills：

### 1. `article-topic-generator`
**用途**：快速生成符合账号定位的选题

**触发时机**：
- 需要批量生成选题时
- 想要特定主题的选题时

**核心逻辑**：
- 读取账号定位（novelist.md）
- 生成符合风格和主题的选题
- 自动保存到 选题库/

---

### 2. `article-style-polisher`
**用途**：润色文章，确保符合账号风格

**触发时机**：
- 初稿完成后
- 需要统一风格时

**核心逻辑**：
- 检查是否使用禁用词
- 调整语气为"理性而温暖"
- 优化文章结构

---

### 3. `knowledge-mapper`
**用途**：构建知识体系图谱

**触发时机**：
- 规划知识体系系列文章时
- 需要展示知识之间的连接时

**核心逻辑**：
- 提取核心概念
- 建立概念之间的关系
- 生成可视化的知识图谱

---

### 4. `weekly-reflection-generator`
**用途**：自动生成"每周一思"部分

**触发时机**：
- 写作文章结尾时
- 需要金句式收尾时

**核心逻辑**：
- 提取文章核心观点
- 生成有启发性的金句
- 引发读者思考

---

## 💻 快速参考

| Skill | 快捷调用 | 使用频率 | 难度 |
|-------|---------|---------|------|
| brainstorming | @brainstorming | 高 | 低 |
| writing-plans | @planning | 中 | 中 |
| prd-writer | (需显式调用) | 中 | 中 |
| python-ai | (需显式调用) | 低 | 高 |
| writing-skills | @writing-skills | 中 | 中 |
| subagent-driven-development | (需显式调用) | 低 | 高 |

---

## 🚀 下一步行动

1. **本周**：尝试使用 `brainstorming` 和 `planning`
2. **下周**：学习使用 `prd-writer` 规划一个系列
3. **两周后**：尝试创建第一个自定义 Skill
4. **一个月后**：熟练组合使用多个 Skills
