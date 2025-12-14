# Prism

![Status](https://img.shields.io/badge/Status-Active_Development-emerald)
![Stack](https://img.shields.io/badge/Stack-SvelteKit_Running_on_Bun-black?logo=bun)
![License](https://img.shields.io/badge/License-MIT-blue)

**Prism** 是一个面向创作者的实验性工具，旨在通过 **代码与 AI** 重新定义演示文稿与视频动画的生产流程。

> "Leaving the traditional architectural system to build a new digital workflow." — Auren

## 🌟 Vision

Prism 不仅仅是一个 PPT 替代品。它的核心目标是：
1.  **Script-to-Video**: 将文本脚本直接转换为可视化的动态演示。
2.  **Programmatic Design**: 用编程思维（Svelte Components）管理视觉元素，而非手动拖拽。
3.  **AI Integration**: 集成 LLM 辅助生成结构化内容与分镜。

## 🛠 Tech Stack

本项目追求极致的开发效率与运行性能（The "Half a Programmer" Way）：

-   **Runtime & Manager**: [Bun](https://bun.sh) (All-in-one toolkit)
-   **Framework**: [SvelteKit](https://svelte.dev) (Svelte 5 + Vite)
-   **Language**: TypeScript
-   **Styling**: Tailwind CSS v4 + `@tailwindcss/typography`
-   **Editor**: Zed / Antigravity

## 🚀 Getting Started

确保你已经安装了 [Bun](https://bun.sh)。

### 1. 初始化依赖
```bash
bun install
````

### 2\. 启动开发服务器

```bash
bun dev
```

### 3\. 构建生产版本

```bash
bun run build
```

## 📂 Project Structure

```text
prism_svelte_bun/
├── src/
│   ├── lib/           # 核心组件库 (Prism UI & Logic)
│   ├── routes/        # SvelteKit 页面路由
│   └── app.html       # 入口文件
├── static/            # 静态资源
├── package.json       # 依赖管理
├── svelte.config.js   # Svelte 配置
└── bun.lockb          # 二进制锁定文件 (Faster than yarn.lock)
```

## 📝 Roadmap

  - [x] **Project Init**: 初始化 SvelteKit + Tailwind + TypeScript 环境 (on Bun)
  - [ ] **Core UI**: 搭建基础的编辑器界面 (Editor / Preview Split View)
  - [ ] **Timeline Engine**: 实现基础的基于帧或时间的动画控制
  - [ ] **Export Module**: 导出为视频或静态页面
  - [ ] **AI Agent**: 接入 Hono 后端，实现 Prompt 到动画脚本的转换

-----

Created by **Auren's TechLab** (一个设计师，半个程序员).
