# 奋斗小分队 - Landing Page

> 一个使用现代 UI/UX 设计系统构建的实验性演示项目

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-success)](https://DawnCclin.github.io/struggle-team/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 📖 项目简介

这是一个为"奋斗小分队"工作室创建的专业 Landing Page，展示了如何运用系统化的 UI/UX 设计原则来构建现代化、高转化率的网站。

本项目是一个**实验性演示（Experimental Demo）**，用于探索和实践：
- 基于数据驱动的设计系统选择
- 前卫的视觉设计与用户体验
- 高性能的单页面应用实现

## 🎨 设计系统

本项目使用了 **UI/UX Pro Max** 设计系统框架，通过以下技术实现：

### 设计原则
- **风格定位**: Vibrant & Block-based（充满活力的块状设计）
- **色彩系统**: 蓝色系 (#3B82F6) + 紫色 + 橙色渐变
- **字体组合**: Space Grotesk (标题) + DM Sans (正文)
- **视觉效果**: 大字号、大间距、渐变、浮动动画

### 设计决策依据
- 产品类型：技术服务 Landing Page
- 目标用户：大学生、毕业设计需求方
- 核心诉求：技术实力展示、信任建立、转化引导

## ✨ 主要特性

### 🎯 业务功能
- **服务展示**: 6大服务类型（Web开发、移动应用、AI、数据分析等）
- **技术栈展示**: 15+ 主流技术栈可视化展示
- **案例作品集**: 4个精选项目案例
- **团队优势**: 核心竞争力与合作流程说明
- **联系方式**: 邮箱、微信等多渠道联系方式

### 🎨 设计特点
- ✅ 响应式设计，完美适配所有设备
- ✅ 平滑滚动与视差动画效果
- ✅ 渐变色卡片与悬停交互
- ✅ 现代化的 Glassmorphism 风格
- ✅ 无障碍访问支持（A11y）

### ⚡ 技术亮点
- 纯 HTML + Tailwind CSS，无需构建工具
- 使用 CDN 加载，快速部署
- 遵循 Web 性能最佳实践
- SEO 友好的语义化标签

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| HTML5 | 页面结构 |
| Tailwind CSS | 样式框架（CDN） |
| JavaScript | 交互逻辑 |
| Google Fonts | 字体加载 |
| SVG | 图标与 Favicon |

## 🚀 快速开始

### 本地预览

1. 克隆仓库
```bash
git clone https://github.com/DawnCclin/struggle-team.git
cd struggle-team
```

2. 使用任意 HTTP 服务器打开
```bash
# 方法1: 使用 Python
python -m http.server 8000

# 方法2: 使用 Node.js
npx serve

# 方法3: 直接用浏览器打开 index.html
```

3. 在浏览器中访问
```
http://localhost:8000
```

### 在线访问

🌐 **Live Demo**: https://DawnCclin.github.io/struggle-team/

## 📁 项目结构

```
.
├── index.html          # 主页面
├── favicon.svg         # 网站图标
├── .gitignore         # Git 忽略规则
└── README.md          # 项目文档
```

## 🎯 设计系统详解

### 色彩方案
```css
Primary:    #3B82F6  /* 蓝色 - 科技感、信任 */
Secondary:  #60A5FA  /* 浅蓝 - 辅助色 */
CTA:        #F97316  /* 橙色 - 行动号召 */
Background: #F8FAFC  /* 浅灰 - 背景 */
Text:       #1E293B  /* 深灰 - 文字 */
```

### 字体系统
```
标题字体: Space Grotesk (400, 500, 600, 700)
正文字体: DM Sans (400, 500, 700)
```

### 动效规范
- 悬停过渡: 200-300ms
- 滚动动画: 平滑滚动
- 浮动元素: 6s ease-in-out 循环

## 📊 性能优化

- ✅ 使用 CDN 加载资源
- ✅ 图标使用 SVG 格式
- ✅ 渐进式加载策略
- ✅ 无障碍访问 (WCAG 2.1 AA)
- ✅ 移动端优先的响应式设计

## 🔧 自定义修改

### 修改联系方式
编辑 `index.html` 中的以下部分：
```html
<!-- 邮箱 -->
<a href="mailto:xlgogogo1@163.com">

<!-- 微信号 -->
<span>微信: cx1580313</span>
```

### 修改内容
所有内容都在 `index.html` 中，使用语义化的注释标记了各个区块：
- Hero Section: 首屏英雄区
- Tech Stack: 技术栈展示
- Services: 服务项目
- Portfolio: 案例展示
- Advantages: 团队优势
- Contact: 联系方式

## 📝 部署到 GitHub Pages

1. Fork 或 Clone 本仓库
2. 在仓库设置中启用 GitHub Pages
3. 选择 `main` 分支和 `/ (root)` 目录
4. 等待几分钟即可访问

详细教程见：[GitHub Pages 文档](https://docs.github.com/en/pages)

## 🤝 贡献

这是一个实验性演示项目，欢迎提出建议和改进：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m '添加某个特性'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目仅用于学习和演示目的。

## 📮 联系方式

- **邮箱**: xlgogogo1@163.com
- **微信**: cx1580313
- **工作时间**: 9:00-22:00

---

## 🎓 设计资源

本项目使用的 UI/UX 设计系统包含：
- 50+ 设计风格库
- 97 个精选配色方案
- 57 组字体搭配
- 99 条 UX 最佳实践
- 25 种图表类型
- 9 个技术栈指南

**设计理念**: 数据驱动的设计决策，而非主观判断。

---

<div align="center">
  <strong>让技术成就梦想</strong>
  <br/>
  Made with ❤️ by 奋斗小分队
</div>

