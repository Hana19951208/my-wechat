# OpenCode 全局配置说明

> 本文档为 OpenCode AI Agent 工作提供核心指引。
> **语言要求**：所有回复、文档、代码注释必须使用 **简体中文**。
> **例外情况**：变量名、方法名、技术术语使用英文。

---

## 🎯 当前项目

**项目名称**：《把知识变成系统》公众号创作助手

**项目定位**：
- 用 OpenCode 建立公众号内容生产线
- 知识系统构建 + AI 编程实战
- 系统化的内容创作工作流

---

## 🔌 Skills 使用方法

### 1. Subagents 快捷调用（推荐）

已将常用 Skills 包装成 **Subagents**，使用 `@` 符号直接调用：

```bash
@tdd          # 测试驱动开发 (TDD Workflow)
@debugging    # 系统化调试 (Systematic Debugging)
@verify       # 完成前验证 (Verification)
@planning     # 编写实施计划 (Planning)
@java-expert  # Java 专家 (Java Expert)
```

### 2. 项目专用 Agent

**novelist（知识系统构建师）**：
- 位置：`.opencode/agent/novelist.md`
- 用途：公众号文章写作、系列文章规划
- 风格：工程师视角，实操导向，理性而温暖

**调用方式**：
```
请使用 @novelist 帮我写一篇关于【主题】的文章
```

### 3. Skills 工具调用

如果不确定使用哪个 Subagent，可以查找并加载特定 Skill：

```bash
# 列出所有可用技能
find_skills

# 加载特定技能
use_skill skill_name="antigravity-python-ai"
```

---

## 🛠️ 核心技能列表

### Superpowers 核心技能（自动加载）
这些技能定义了标准工作流，必须严格遵守：
- `using-superpowers` - 元技能，必读
- `test-driven-development` - TDD 工作流
- `systematic-debugging` - 系统化调试
- `brainstorming` - 头脑风暴
- `subagent-driven-development` - 子代理驱动开发
- `writing-plans` - 编写计划
- `verification-before-completion` - 完成前验证
- `writing-skills` - 创建/编辑 Skills

### Antigravity 专业技能
针对特定领域的专家级指导：
- `antigravity-code-reviewer` - 代码审查专家
- `antigravity-code-style` - 代码风格专家
- `antigravity-java-expert` - Java 专家
- `antigravity-frontend-mentor` - 前端导师
- `antigravity-prd-writer` - PRD 撰写专家
- `antigravity-python-ai` - Python AI 开发专家

---

## 🎨 本项目特色功能

### 1. 快捷命令

**写作文章**：
```bash
/公众号 【选题标题】
```

**生成选题**：
```bash
/生成选题
```

这些命令保存在 `.opencode/command/` 目录下。

### 2. Prompt 模板库

按功能组织在 `提示词库/` 目录：
- `选题规划/` - 30天选题日历等
- `文章写作/` - 实操教程、风格固化等
- `系列规划/` - 系列文章规划等
- `素材管理/` - 素材相关 Prompt
- `快捷命令/` - 自定义快捷命令

### 3. 项目专用 Agent

**novelist（知识系统构建师）**：
- 账号定位：AI编程 + 知识管理成长类
- 目标读者：20-35 岁技术从业者
- 文章类型：实操教程（60%）、方法论（30%）、成长思考（10%）
- 语气风格：理性而温暖，实操导向

详细配置见：`.opencode/agent/novelist.md`

---

## 📝 典型使用场景

### 场景 1：生成选题日历
```
/生成选题
```
或
```
使用 @提示词库/选题规划/30天选题日历.md，
生成2025年2月的选题日历
```

### 场景 2：写实操教程
```
/公众号 服务器开荒笔记：配置 Nginx 反向代理（二）
```

### 场景 3：规划系列文章
```
@planning 
帮我规划一个"AI工具使用"系列，共5篇文章
```

### 场景 4：头脑风暴选题
```
@brainstorming 
我想写一篇关于"技术人如何建立个人知识库"的文章，
帮我头脑风暴 3-5 个不同的切入角度
```

### 场景 5：产品化内容设计
```
使用 antigravity-prd-writer 技能，
帮我写一个"服务器开荒笔记系列"的 PRD
```

---

## 📚 项目目录结构

```
my-wechat/
├── AGENTS.md                      # 本文件
├── 风格指南.md                    # 详细风格说明
├── README.md                      # 项目根 README
│
├── .opencode/                     # OpenCode 配置
│   ├── agent/
│   │   └── novelist.md          # 写作 Agent（知识系统构建师）
│   ├── command/
│   │   ├── 公众号.md            # 快速生成文章命令
│   │   └── 生成选题.md          # 生成选题日历命令
│   └── README.md                # OpenCode 项目文档
│
├── 提示词库/                      # Prompt 模板库
│   ├── 选题规划/
│   │   └── 30天选题日历.md
│   ├── 文章写作/
│   │   ├── 风格固化.md
│   │   └── 实操教程.md
│   ├── 系列规划/
│   │   ├── 系列文章规划.md
│   │   └── 实操系列规划.md
│   ├── Skills使用指南.md
│   ├── 素材管理/
│   └── 快捷命令/
│
├── 选题库/                        # 存放选题规划
│   └── 2025年1月-知识管理主题.md
│
├── 素材库/                        # 存放可复用素材
│   ├── 公众号文章截图.png
│   ├── 金句库.md
│   ├── 案例库.md
│   └── 方法论库.md
│
└── 文章/                          # 按系列分子目录
    ├── 服务器开荒笔记系列/
    │   ├── 大纲.md
    │   ├── 01-从0到1搭建图床（一）.md
    │   └── ...
    └── JS-TS异步编程完全指南/
        ├── 大纲.md
        └── ...
```

---

## 🎯 公众号基本信息

**账号名称**：把知识变成系统

**账号定位**：AI编程与知识管理成长类

**核心理念**：工程师视角，记录技术、AI与持续成长的真实过程

**内容特色**：
- 实操导向：从0到1的步骤式教程
- 系列化：用"（一）（二）（三）"标注
- 踩坑记录：真实的坑和解决方案
- 图文结合：技术内容配代码/工具截图

**已发布系列**：
- 服务器开荒笔记（DNS、Cloudflare、Nginx、COS、图床）
- JS/TS异步编程完全指南
- 成长思考类文章

---

## 🔧 工具映射

Superpowers 技能中的工具映射到 OpenCode：

| Superpowers 工具 | OpenCode 等效工具 |
|------------------|-------------------|
| `TodoWrite` | `todowrite` |
| `Task` (子代理) | `@mention` 语法 |
| `Skill` | `use_skill` 工具 |
| `Read/Write/Edit/Bash` | OpenCode 原生工具 |

---

## 📚 相关文档

- **风格指南**：`风格指南.md` - 详细的写作风格说明
- **项目文档**：`.opencode/README.md` - OpenCode 项目说明
- **Skills 使用指南**：`提示词库/Skills使用指南.md`
- **公众号文章参考**：`素材库/公众号文章截图.png`

---

## 💡 快速开始

### 新会话快速上手

1. **了解项目**：阅读本文件和 `README.md`
2. **查看风格**：阅读 `风格指南.md`
3. **使用快捷命令**：
   - `/公众号 【选题】` - 快速写文章
   - `/生成选题` - 生成30天选题
4. **参考系列**：查看 `文章/` 下的系列大纲

### 常用操作示例

**写一篇文章**：
```
请使用 @novelist 帮我写一篇关于"技术人如何建立个人知识库"的文章
```

**生成选题日历**：
```
使用 @提示词库/选题规划/30天选题日历.md，
生成2025年2月的选题日历
```

**规划系列**：
```
@planning 
帮我规划一个"AI工具使用"系列，共5篇文章
```

---

**最后更新**：2025-01-21
