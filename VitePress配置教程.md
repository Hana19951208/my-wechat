# VitePress 配置完全教程 - 从零开始实现三栏布局

> 本教程专为前端新手设计，从零开始详细讲解 VitePress 的配置过程。
> 目标：在 `my-wechat` 项目中实现类似 learn-opencode 的专业文档站点。

---

## 📚 目录

1. [什么是 VitePress？](#什么是-vitepress)
2. [为什么选择 VitePress？](#为什么选择-vitepress)
3. [核心概念解析](#核心概念解析)
4. [安装和初始化](#安装和初始化)
5. [基础配置详解](#基础配置详解)
6. [实现三栏布局](#实现三栏布局)
7. [添加图片放大功能](#添加图片放大功能)
8. [创建第一篇文章](#创建第一篇文章)
9. [本地预览和部署](#本地预览和部署)
10. [进阶定制](#进阶定制)

---

## 什么是 VitePress？

### 简单理解

**VitePress** = Vue 3 + Vite 的组合，用来把 Markdown 文档变成漂亮的网站。

**类比**：
- Markdown = 你的原始笔记（文本格式）
- VitePress = 翻译器，把笔记变成网页
- 输出 = 可以在浏览器访问的网站

### 工作原理图示

```
┌─────────────┐      ┌──────────────┐      ┌──────────────┐
│  你的内容    │  →   │  VitePress   │  →   │  网站文件    │
│             │      │  (转换引擎)    │      │  (HTML/CSS/JS) │
│  .md 文件   │      │              │      │              │
│             │      │              │      │              │
└─────────────┘      └──────────────┘      └──────────────┘
     ↑                    ↑                      ↓
   你写                自动处理              浏览器打开
```

### 核心特点

| 特点 | 说明 | 对你的意义 |
|------|------|----------|
| 基于 Vue 3 | 使用流行的前端框架 | 学习成本低，生态好 |
| 基于 Vite | 极快的构建速度 | 修改后立即看到效果 |
| 支持 Markdown | 用你熟悉的格式写文档 | 不需要学习新语法 |
| 默认主题好看 | 开箱即用 | 不需要设计技能 |
| 高度可定制 | 可以修改任何部分 | 按需深度定制 |

---

## 为什么选择 VitePress？

### 对比其他方案

| 方案 | 难度 | 定制性 | 性能 | 推荐度 |
|------|------|--------|--------|
| 原生 HTML/CSS | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| Hugo | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Docusaurus | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| VitePress | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐⭐ |

### 适合你的原因

1. ✅ 你已经有 Markdown 文件（文章/ 目录）
2. ✅ 你不需要前端知识（配置简单）
3. ✅ 你想要三栏布局（默认支持）
4. ✅ 你想要图片放大（简单插件）
5. ✅ 你想要快速预览（热重载）

---

## 核心概念解析

在开始之前，理解这些概念很重要。

### 1. 配置文件

`.vitepress/config.ts` 或 `.vitepress/config.mts`

**作用**：
- 告诉 VitePress 网站叫什么名字
- 设置网站的主题、颜色、导航
- 配置侧边栏、页脚等

**类比**：
就像盖房子的"蓝图文件"，定义了房子的结构。

### 2. 公共目录

`docs/public/`

**作用**：
- 存放静态资源（图片、视频、PDF）
- 访问时不需要添加 public 前缀

**示例**：
```
docs/public/
  ├── images/
  │   └── my-photo.png
  └── logo.svg

访问地址：
  /images/my-photo.png  ✅ 正确
  /public/images/my-photo.png  ❌ 错误（不要加 public）
```

### 3. 主题

VitePress 自带一个默认主题，包含：
- 顶部导航栏
- 左侧侧边栏
- 内容区域
- 搜索框
- 深色/浅色模式切换

**你的任务**：
配置这个默认主题，让它符合你的需求（三栏布局、图片放大）。

### 4. 组件（Components）

**Vue 组件** = 可复用的 UI 元素

**例子**：
- 一个按钮组件
- 一个卡片组件
- 一个图片放大组件

**在 VitePress 中**：
- 可以在 Markdown 中直接使用 Vue 组件
- 这就是实现"图片放大"功能的方式

---

## 安装和初始化

### 第 1 步：准备环境

**检查 Node.js 版本**（终端执行）：

```bash
node --version
# 需要 v18 或更高版本
```

如果版本太低，从 https://nodejs.org 下载安装。

### 第 2 步：创建目录结构

```bash
# 在项目根目录创建 docs 目录
mkdir -p docs/public/images

# 创建配置目录
mkdir -p .vitepress
```

**当前目录结构**：

```
my-wechat/
├── docs/                   # 新建：文档根目录
│   ├── public/             # 新建：静态资源目录
│   │   └── images/       # 新建：存放图片
│   └── index.md          # 新建：首页
├── .vitepress/             # 新建：VitePress 配置目录
│   └── config.mts        # 新建：配置文件（稍后创建）
├── 文章/                  # 已有：你的文章
├── 提示词库/               # 已有
└── 其他文件...
```

### 第 3 步：安装 VitePress

```bash
# 在项目根目录执行
npm install -D vitepress@latest
```

**解释**：
- `npm install` = 安装包
- `-D` = 安装为开发依赖（开发时才需要）
- `vitepress@latest` = 安装最新版本的 VitePress

**看到什么**：
```
added 236 packages, and audited 237 packages in 12s
```
表示安装成功！

### 第 4 步：创建首页

```bash
cat > docs/index.md << 'EOF'
---
title: 把知识变成系统
description: 用 OpenCode 建立高效的内容生产线
---

# 欢迎来到《把知识变成系统》

这里是公众号创作助手的文档站点。

## 快速开始

- [安装指南](./install)
- [写作教程](./writing)
- [进阶技巧](./advanced)
EOF
```

**解释**：
- 第一部分 `---` 包裹的是"前置信息"
- 告诉 VitePress 这页的标题、描述
- 下面是 Markdown 正文内容

### 第 5 步：创建配置文件

```bash
cat > .vitepress/config.mts << 'EOF'
import { defineConfig } from 'vitepress'

export default defineConfig({
  title: '把知识变成系统',
  description: '用 OpenCode 建立高效的内容生产线',
  lang: 'zh-CN',
  
  // 站点配置
  base: '/',
  
  // 主题配置
  themeConfig: {
    logo: '/logo.png',  // 稍后添加 logo
    nav: [
      { text: '首页', link: '/' },
      { text: '文章', link: '/articles' },
      { text: '提示词库', link: '/prompts' },
    ],
    
    // 侧边栏（左边导航）
    sidebar: [
      {
        text: '开始使用',
        items: [
          { text: '快速开始', link: '/get-started' },
          { text: '安装指南', link: '/install' },
        ]
      }
    ],
  }
})
EOF
```

**逐行解释**：

```typescript
import { defineConfig } from 'vitepress'
// ↑ 从 VitePress 导入 defineConfig 函数

export default defineConfig({
  // ↑ 导出配置对象，这是配置的开始
  
  title: '把知识变成系统',
  // ↑ 网站标题，显示在浏览器标签页
  
  description: '用 OpenCode 建立高效的内容生产线',
  // ↑ 网站描述，用于 SEO（搜索引擎优化）
  
  lang: 'zh-CN',
  // ↑ 语言设置，影响一些功能（如搜索）
  
  themeConfig: {
    // ↑ 主题配置的开始
    
    logo: '/logo.png',
    // ↑ 网站左上角的 logo 文件路径
    //    注意：路径从 docs/public/ 开始
    
    nav: [
      // ↑ 顶部导航栏配置
      { text: '首页', link: '/' },
      // ↑ 添加一个导航项：文字"首页"，链接到根目录
      
      { text: '文章', link: '/articles' },
      // ↑ 另一个导航项
      
      { text: '提示词库', link: '/prompts' },
    ],
    // ↑ 导航栏配置结束
    
    sidebar: [
      // ↑ 左侧边栏配置（这是三栏布局的"左栏"）
      
      {
        text: '开始使用',
        // ↑ 侧边栏分组标题
        
        items: [
          { text: '快速开始', link: '/get-started' },
          // ↑ 分组下的第一项
          
          { text: '安装指南', link: '/install' },
          // ↑ 分组下的第二项
        ]
      }
    ],
    // ↑ 侧边栏配置结束
  }
  // ↑ 主题配置结束
})
// ↑ 配置对象结束
```

### 第 6 步：更新 package.json

```bash
# 在 package.json 的 scripts 部分添加
# 或者直接执行：
npm pkg set scripts.dev="vitepress dev docs" \
            scripts.build="vitepress build docs" \
            scripts.preview="vitepress preview docs"
```

**解释**：
- `scripts.dev` = 开发模式（启动本地预览）
- `scripts.build` = 构建模式（生成网站文件）
- `scripts.preview` = 预览构建结果

---

## 基础配置详解

### 配置文件结构

```
.vitepress/config.mts
├── 基础配置（title, description, lang）
├── 主题配置（themeConfig）
│   ├── logo
│   ├── nav（顶部导航）
│   ├── sidebar（左侧边栏）
│   ├── footer（页脚）
│   └── 编辑链接
├── Markdown 配置
└── 构建配置
```

### 基础配置项

```typescript
{
  // 网站标题（必填）
  title: '你的网站名称',
  
  // 网站描述（SEO用）
  description: '网站的简短描述',
  
  // 语言设置（影响搜索、日期格式等）
  lang: 'zh-CN',  // zh-CN, en-US, ja-JP 等
  
  // 网站的基础路径
  // 如果你部署在子目录，如 https://example.com/docs/
  // 就设置为 '/docs/'
  base: '/',
  
  // 最后更新时间显示
  lastUpdated: true,
  
  // 假文档最后更新时间的格式
  lastUpdatedText: '最后更新',
  
  // 外部链接处理
  externalLinkIcon: true,  // 外部链接显示图标
}
```

### 主题配置详解

#### 1. 顶部导航（nav）

```typescript
nav: [
  { text: '首页', link: '/' },
  
  // 带下拉菜单
  { 
    text: '教程',
    items: [
      { text: '基础', link: '/tutorials/basic' },
      { text: '进阶', link: '/tutorials/advanced' },
    ]
  },
  
  // 外部链接
  { 
    text: 'GitHub',
    link: 'https://github.com/yourname',
  },
]
```

**效果**：
- 顶部横向导航栏
- 文字可点击跳转
- 支持下拉菜单
- 外部链接自动显示图标

#### 2. 左侧边栏（sidebar）- 三栏布局的关键！

```typescript
sidebar: [
  {
    text: '开始使用',           // 分组标题
    collapsed: false,           // 是否折叠（默认 false = 展开）
    items: [
      { 
        text: '快速开始',      // 显示文字
        link: '/get-started'  // 链接地址
      },
    ]
  },
  
  // 嵌套分组
  {
    text: '场景实战',
    collapsed: true,
    items: [
      { text: '公众号创作', link: '/scenarios/wechat' },
      { text: '小红书运营', link: '/scenarios/xiaohongshu' },
      { text: '营销文案', link: '/scenarios/copywriting' },
    ]
  },
]
```

**效果**：
- 左侧垂直导航
- 可折叠/展开
- 当前页面的项会高亮（绿色）
- 支持多级嵌套

#### 3. 右侧目录（outline）- 三栏布局的另一栏！

```typescript
themeConfig: {
  outline: {
    // 目录显示的层级
    // [2] = 只显示 H2 标题
    // [2, 3] = 显示 H2 和 H3 标题
    level: [2, 3],
    
    // 目录标题
    label: '本页目录',
  }
}
```

**效果**：
- 自动从当前页面提取标题
- 生成可点击的目录
- 显示在右侧（默认行为）
- 点击跳转到对应章节

#### 4. 页脚（footer）

```typescript
themeConfig: {
  footer: {
    message: 'CC BY-NC-SA 4.0 | © 2025 把知识变成系统',
    // ↑ 页脚中间的文字
    
    copyright: 'Hana',
    // ↑ 页脚右边的版权信息
  }
}
```

#### 5. 编辑链接

```typescript
themeConfig: {
  editLink: {
    pattern: 'https://github.com/yourname/my-wechat/edit/main/docs/:path',
    // ↑ 编辑链接的模板
    // :path 会被替换为当前页面路径
    
    text: '在 GitHub 上编辑此页',
  }
}
```

**效果**：
- 每个页面底部显示"在 GitHub 上编辑此页"
- 点击直接跳转到 GitHub 编辑页面

---

## 实现三栏布局

### 默认的三栏布局

**好消息**：VitePress 的默认主题**已经是三栏布局**！

**三栏结构**：
```
┌─────────────────────────────────────────────────┐
│         顶部导航栏                      │
├──────────┬──────────────────────────────────┤
│          │                              │
│   左侧   │        中间内容区              │
│   侧边栏  │   (文章、教程等)             │
│          │                              │
│  - 导航   │                              │
│  - 分组   │        ┌────────┐           │
│  - 展开   │        │ 右侧   │           │
│  - 折叠   │        │ 目录   │           │
│          │        │        │           │
│          │        │ - H2   │           │
│          │        │ - H3   │           │
│          │        └────────┘           │
│          │                              │
└──────────┴──────────────────────────────────┘
   栏1              栏2                 栏3
```

### 配置验证

检查你的 `.vitepress/config.mts`：

```typescript
export default defineConfig({
  title: '把知识变成系统',
  themeConfig: {
    // ✅ 配置左侧边栏（左栏）
    sidebar: [
      {
        text: '开始使用',
        items: [
          { text: '快速开始', link: '/get-started' },
          { text: '安装指南', link: '/install' },
        ]
      }
    ],
    
    // ✅ 配置右侧目录（右栏）
    outline: {
      level: [2, 3],  // 显示 H2 和 H3
      label: '本页目录',
    },
  }
})
```

**启动后查看**：

```bash
npm run dev
```

浏览器打开 `http://localhost:5173`，你会看到：
- ✅ 左侧：导航菜单
- ✅ 中间：文章内容
- ✅ 右侧：本页目录

### 自定义样式（可选）

如果想调整三栏的宽度、颜色等，创建：

```bash
mkdir -p .vitepress/theme
```

创建 `.vitepress/theme/index.ts`：

```typescript
import DefaultTheme from 'vitepress/theme'
import type { EnhanceAppContext } from 'vitepress'

export default {
  extends: DefaultTheme,  // 继承默认主题
  
  enhanceApp({ app, router, siteData }) {
    // 可以添加全局样式、注册组件等
    
    // 添加自定义样式
    const style = document.createElement('style')
    style.innerHTML = `
      /* 调整左栏宽度 */
      .VPNavBar {
        max-width: 1200px;
        margin: 0 auto;
      }
    `
    document.head.appendChild(style)
  }
}
```

**说明**：
- 不需要完全重写主题
- 只继承默认主题，添加少量自定义样式
- 适合简单调整

---

## 添加图片放大功能

### 方式 1：使用 medium-zoom 插件（推荐）

这是 learn-opencode 项目使用的方案。

#### 第 1 步：安装 medium-zoom

```bash
npm install -D medium-zoom
```

#### 第 2 步：在客户端代码中使用

创建 `.vitepress/theme/index.ts`：

```typescript
import DefaultTheme from 'vitepress/theme'
import type { EnhanceAppContext } from 'vitepress'
import mediumZoom from 'medium-zoom'

export default {
  extends: DefaultTheme,
  
  enhanceApp({ app, router, siteData }) {
    // 当路由变化时，初始化 medium-zoom
    router.afterEach((to) => {
      // 等待 DOM 更新
      setTimeout(() => {
        // 初始化 medium-zoom
        mediumZoom('img.zoomable', {
          background: 'rgba(0, 0, 0, 0.9)',
          scrollOffset: 0,
          container: null,
          template: '#zoom-overlay',
        })
      }, 100)
    })
  }
}
```

#### 第 3 步：在 Markdown 中使用

```markdown
<!-- 添加 zoomable 类，启用放大 -->
<img 
  src="/images/article-cover.mini.jpeg" 
  data-zoom-src="/images/article-cover.jpeg"
  alt="文章封面"
  class="zoomable"
/>
```

**工作原理**：
- `src` = 小尺寸图片（快速加载）
- `data-zoom-src` = 大尺寸原图（点击放大后显示）
- `class="zoomable"` = 告诉 medium-zoom 处理这张图片

**效果**：
1. 默认显示小图（加载快）
2. 点击图片，平滑放大显示原图
3. 再次点击，关闭放大视图

### 方式 2：创建自定义 Vue 组件

#### 创建放大组件

创建 `.vitepress/components/ImageZoom.vue`：

```vue
<template>
  <div class="image-zoom-container">
    <!-- 缩略图 -->
    <img 
      :src="thumbnail"
      :alt="alt"
      class="image-zoom-thumbnail"
      @click="zoomIn"
    />
    
    <!-- 放大后的原图（点击后显示） -->
    <div 
      v-if="isZoomed" 
      class="image-zoom-overlay"
      @click="zoomOut"
    >
      <img 
        :src="fullSize"
        :alt="alt"
        class="image-zoom-full"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  thumbnail: string  // 小图地址
  fullSize: string  // 大图地址
  alt: string      // 图片描述
}>()

const isZoomed = ref(false)  // 是否已放大

const zoomIn = () => {
  isZoomed.value = true  // 打开放大层
}

const zoomOut = () => {
  isZoomed.value = false  // 关闭放大层
}
</script>

<style scoped>
.image-zoom-container {
  position: relative;
  display: inline-block;
}

.image-zoom-thumbnail {
  cursor: zoom-in;  /* 鼠标变成放大镜图标 */
  max-width: 100%;
  transition: opacity 0.3s;
}

.image-zoom-thumbnail:hover {
  opacity: 0.9;
}

.image-zoom-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  cursor: zoom-out;
}

.image-zoom-full {
  max-width: 90vw;
  max-height: 90vh;
  object-fit: contain;
}
</style>
```

**组件解释**：

```typescript
// template 部分
<template>
  // ↑ Vue 组件的 HTML 结构
  
  <div class="image-zoom-container">
    // ↑ 外层容器
    
    <!-- 缩略图 -->
    <img 
      :src="thumbnail"
      // ↑ :src = 绑定动态属性
      //   读取 props.thumbnail 的值
      
      :alt="alt"
      // ↑ :alt 同上
      
      class="image-zoom-thumbnail"
      // ↑ CSS 类名
      
      @click="zoomIn"
      // ↑ @click = 绑定点击事件
      //   当用户点击图片时，调用 zoomIn 方法
    />
    
    <!-- 放大后的原图 -->
    <div 
      v-if="isZoomed"
      // ↑ v-if = 条件渲染
      //   只有 isZoomed 为 true 时，才显示这个 div
      
      class="image-zoom-overlay"
      @click="zoomOut"
    >
      <img :src="fullSize" :alt="alt" class="image-zoom-full" />
    </div>
  </div>
</template>

// script 部分
<script setup lang="ts">
// ↑ 使用 Vue 3 的 Composition API
// lang="ts" = 使用 TypeScript

import { ref } from 'vue'
// ↑ 导入 ref 函数，用于创建响应式数据

const props = defineProps<{
  // ↑ 定义组件接收的属性
  thumbnail: string  // 缩略图地址
  fullSize: string  // 原图地址
  alt: string      // 图片描述
}>()

const isZoomed = ref(false)
// ↑ 创建响应式变量 isZoomed
//   ref(false) = 初始值是 false
//   当值变化时，Vue 自动更新 UI

const zoomIn = () => {
  // ↑ 定义放大方法
  isZoomed.value = true
  // ↑ 设置 isZoomed 为 true
  //   这会触发 v-if="isZoomed"，显示放大层
}

const zoomOut = () => {
  // ↑ 定义缩小方法
  isZoomed.value = false
}
</script>

// style 部分
<style scoped>
// ↑ scoped = 这些样式只应用于这个组件内部
//   不会影响其他组件
```

#### 在 Markdown 中使用组件

在 `.vitepress/theme/index.ts` 中注册组件：

```typescript
import DefaultTheme from 'vitepress/theme'
import ImageZoom from './components/ImageZoom.vue'

export default {
  extends: DefaultTheme,
  
  enhanceApp({ app }) {
    // 注册全局组件
    app.component('ImageZoom', ImageZoom)
  }
}
```

在 Markdown 文件中使用：

```markdown
<ImageZoom 
  thumbnail="/images/notes.mini.jpeg" 
  fullSize="/images/notes.jpeg" 
  alt="本课核心知识点整理"
/>
```

### 推荐使用 medium-zoom 的原因

| 对比项 | medium-zoom | 自定义组件 |
|--------|-------------|----------|
| 实现难度 | ⭐ 简单 | ⭐⭐⭐ 复杂 |
| 代码量 | 10 行 | 100+ 行 |
| 维护成本 | 低 | 高 |
| 功能完整 | 高（动画、移动端适配） | 需自己实现 |
| 性能 | 优化过 | 需自己优化 |

**结论**：推荐先使用 medium-zoom，等熟悉了再考虑自定义。

---

## 创建第一篇文章

### 文章位置

```
docs/
├── index.md          # 首页
├── get-started.md   # 快速开始
└── articles/        # 文章目录
    ├── wechat/       # 公众号文章
    │   └── server-setup.md
    └── xiaohongshu/ # 小红书文章
```

### 文章模板

创建 `docs/articles/wechat/server-setup.md`：

```markdown
---
title: 服务器开荒笔记（一）：先把终端变得顺手一点
description: 从零开始配置你的终端环境，提升开发体验
date: 2025-01-21
tags:
  - 服务器
  - 终端
  - 开发环境
---

# 服务器开荒笔记（一）：先把终端变得顺手一点

> 一台新服务器到手，第一件事不是安装软件，而是把终端变得顺手。

## 为什么终端很重要？

终端是你与服务器的直接交互界面...

（文章内容）
```

**前置信息解释**：

```yaml
---
title: 服务器开荒笔记（一）...
# ↑ 标题

description: 从零开始配置你的终端环境...
# ↑ 描述（用于 SEO）

date: 2025-01-21
# ↑ 发布日期

tags:
# ↑ 标签（用于分类）
  - 服务器
  - 终端
  - 开发环境
---
# ↑ 前置信息结束
```

---

## 本地预览和部署

### 启动开发服务器

```bash
npm run dev
```

**你会看到**：

```
  VITE v5.0.0  ready in 300 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

**访问**：
- 打开浏览器，访问 `http://localhost:5173`
- 你会看到你的 VitePress 站点

### 热重载（Hot Reload）

**什么是热重载**？

当你修改文件时，VitePress 自动：
1. 检测到文件变化
2. 重新编译这个文件
3. 浏览器自动刷新
4. 你立即看到修改

**不需要**：
- ✅ 不需要手动刷新浏览器
- ✅ 不需要重启开发服务器
- ✅ 不需要手动重新构建

**测试热重载**：

```bash
# 终端1：启动开发服务器
npm run dev

# 终端2：修改文件
# 修改 docs/index.md 的标题
# 保存文件

# 浏览器：自动刷新，显示修改后的标题
```

### 构建生产版本

```bash
npm run build
```

**输出**：

```
vitepress v1.0.0-alpha.15

building client + server bundles...
[...]
build complete in 2.3s.

output directory: .vitepress/dist
```

**生成的文件**：

```
.vitepress/dist/
├── index.html              # 首页
├── assets/                # CSS、JS、图片等资源
│   ├── index-abc123.js
│   └── style-def456.css
├── articles/              # 你的文章
│   ├── wechat/
│   │   └── server-setup.html
└── 404.html              # 404 页面
```

### 部署到 GitHub Pages

**方案 1：使用 gh-pages 分支**

```bash
# 1. 构建站点
npm run build

# 2. 安装 gh-pages 工具
npm install -D gh-pages

# 3. 部署到 gh-pages 分支
npx gh-pages -d .vitepress/dist
```

**方案 2：GitHub Actions 自动部署**

创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs/.vitepress/dist
```

**效果**：
- 每次推送到 main 分支
- 自动构建并部署到 GitHub Pages
- 访问：`https://yourname.github.io/my-wechat/`

---

## 进阶定制

### 自定义首页

默认首页很简单，你可以自定义：

创建 `docs/index.md`：

```markdown
<script setup>
import { ref } from 'vue'

const stats = ref({
  articles: 12,
  prompts: 8,
  categories: 3
})
</script>

<template>
  <div class="home-container">
    <h1>欢迎来到《把知识变成系统》</h1>
    
    <p>用 OpenCode 建立高效的内容生产线</p>
    
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-number">{{ stats.articles }}</div>
        <div class="stat-label">篇文章</div>
      </div>
      
      <div class="stat-card">
        <div class="stat-number">{{ stats.prompts }}</div>
        <div class="stat-label">个提示词模板</div>
      </div>
      
      <div class="stat-card">
        <div class="stat-number">{{ stats.categories }}</div>
        <div class="stat-label">个分类</div>
      </div>
    </div>
    
    <div class="action-buttons">
      <a href="/articles" class="btn primary">浏览文章</a>
      <a href="/prompts" class="btn secondary">查看提示词</a>
    </div>
  </div>
</template>

<style scoped>
.home-container {
  max-width: 960px;
  margin: 0 auto;
  padding: 40px 20px;
  text-align: center;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin: 40px 0;
}

.stat-card {
  padding: 30px;
  border-radius: 8px;
  background: var(--vp-c-bg-soft);
}

.stat-number {
  font-size: 48px;
  font-weight: bold;
  color: var(--vp-c-brand-1);
}

.action-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.btn {
  padding: 12px 30px;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 500;
}

.btn.primary {
  background: var(--vp-c-brand-1);
  color: white;
}

.btn.secondary {
  background: var(--vp-c-bg-soft);
  color: var(--vp-c-text-1);
}
</style>
```

**解释**：

```vue
<script setup>
// ↑ 组件的逻辑部分
// setup = 使用 Composition API

import { ref } from 'vue'
// ↑ 导入响应式 API

const stats = ref({
  // ↑ 创建响应式对象
  //   当值变化时，UI 自动更新
  
  articles: 12,
  prompts: 8,
  categories: 3,
})
</script>

<template>
<!-- ↑ 组件的模板部分 -->
<!-- 编写 HTML 结构 -->

<div class="stats-grid">
  <!-- ↑ 绑定 CSS 类名 -->
  
  <div class="stat-card">
    <div class="stat-number">{{ stats.articles }}</div>
    <!-- ↑ {{ }} = 输出变量值 -->
    <!--   这里会显示数字 12 -->
    
    <div class="stat-label">篇文章</div>
  </div>
</div>
</template>

<style scoped>
/* ↑ 组件的样式部分 */
/* scoped = 样式只应用于这个组件 */
</style>
```

### 深色模式定制

VitePress 默认支持深色/浅色模式切换。

**使用 CSS 变量**：

```vue
<style scoped>
.my-component {
  /* 使用 VitePress 的 CSS 变量 */
  background: var(--vp-c-bg);        /* 背景色（自动适配深浅模式） */
  color: var(--vp-c-text-1);       /* 文字颜色 */
  border-color: var(--vp-c-divider);  /* 边框颜色 */
  
  /* 品牌色 */
  color: var(--vp-c-brand-1);       /* 主品牌色 */
  border-color: var(--vp-c-brand-2); /* 次品牌色 */
}
</style>
```

**效果**：
- 浅色模式：使用浅色背景 + 深色文字
- 深色模式：使用深色背景 + 浅色文字
- 无需手动切换，VitePress 自动处理

### 自定义组件注册

**全局组件**：在任何 Markdown 文件中都能使用

在 `.vitepress/theme/index.ts` 中：

```typescript
import MyComponent from './components/MyComponent.vue'

export default {
  enhanceApp({ app }) {
    app.component('MyComponent', MyComponent)
  }
}
```

使用：

```markdown
<MyComponent />
```

**局部组件**：只在特定目录中使用

创建 `.vitepress/components/Banner.vue`，在 `articles/` 目录的 Markdown 中：

```markdown
<!-- 这个 Banner 组件只在 articles/ 目录下可用 -->
<Banner />
```

---

## 常见问题

### Q1: 配置文件不生效？

**原因**：文件名或位置错误

**检查**：
```
✅ 正确位置：.vitepress/config.mts
❌ 错误位置：config.mts（缺少 .vitepress 目录）

✅ 正确后缀：.mts（TypeScript 模块）
❌ 错误后缀：.js 或 .ts
```

**解决**：确保文件在 `.vitepress/` 目录下，名为 `config.mts`

### Q2: 图片无法显示？

**原因**：路径错误

**检查**：
```
文件位置：
docs/public/images/logo.png

✅ 正确引用：<img src="/images/logo.png" />
❌ 错误引用1：<img src="/public/images/logo.png" />
❌ 错误引用2：<img src="./images/logo.png" />
```

**规则**：
- 从 `public/` 目录之后开始写路径
- 以 `/` 开头（绝对路径）
- 不要包含 `public` 这个词

### Q3: 侧边栏不显示？

**原因**：未配置 sidebar 或链接错误

**检查**：
```typescript
// ✅ 正确配置
sidebar: [
  {
    text: '开始使用',
    items: [
      { text: '快速开始', link: '/get-started' },
      // ↑ 确保 /get-started.md 文件存在
    ]
  }
]
```

### Q4: 修改样式不生效？

**原因**：浏览器缓存或 CSS 优先级

**解决**：
1. 硬刷新浏览器：Ctrl + Shift + R（Mac: Cmd + Shift + R）
2. 增加 CSS 优先级：
```css
.my-component {
  color: red;
}

/* 使用 !important 强制生效 */
.my-component {
  color: red !important;
}
```

3. 检查 scoped：
```vue
<style scoped>  /* 样式只在组件内生效 */
<style>        /* 样式全局生效 */
```

### Q5: 部署后样式丢失？

**原因**：构建时资源路径错误

**检查配置**：
```typescript
{
  // 如果部署在子目录
  base: '/my-wechat/',  // ✅ 正确
  
  // 如果部署在根目录
  base: '/',              // ✅ 正确
  
  // 不要省略 base
  // base: '',              // ❌ 错误
}
```

---

## 总结

### 你学到了什么

1. ✅ **VitePress 基础**
   - 什么是 VitePress
   - 为什么选择 VitePress
   - 核心概念（配置、主题、组件）

2. ✅ **安装和配置**
   - 初始化项目
   - 配置基础设置
   - 理解配置项的含义

3. ✅ **三栏布局**
   - 左侧边栏（sidebar）
   - 右侧目录（outline）
   - 中间内容区

4. ✅ **图片放大功能**
   - medium-zoom 插件
   - 自定义 Vue 组件
   - 在 Markdown 中使用

5. ✅ **创建内容**
   - 文章模板
   - 首页定制
   - 本地预览和部署

### 下一步

1. **实际操作**
   - 按照教程配置你的项目
   - 创建第一篇文章
   - 测试图片放大功能

2. **深入定制**
   - 自定义主题颜色
   - 添加更多组件
   - 优化性能

3. **自动化**
   - 集成图片生成脚本
   - 使用 GitHub Actions 自动部署
   - 添加评论系统（如 Giscus）

---

**创建时间**: 2025-01-22
**版本**: v1.0
**状态**: 待实际操作验证

