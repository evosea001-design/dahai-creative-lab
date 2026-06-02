# Dahai Creative Lab 🎨✨

> **A digital media artist's tech playground — breaking the boundary between design and AI.**
> **一个数字媒体艺术生的技术实验场——用代码打破设计与AI的边界。**

This monorepo collects all my hands-on projects as a **digital media arts student who codes**. Each project proves that designers can build their own tools, not just use them. From AI style transfer to voice input plugins, this is a record of growth — from **using tools** to **building them**.

---

## Projects / 项目一览

| # | Project | Description | Stack |
|---|---------|-------------|-------|
| 1 | **AI Creative Engine** `ai-creative-engine/` | AI创意引擎 — 基于 DeepSeek API 的创意内容生成工具，支持图像提示词、视频脚本、设计简报三种模式 | Next.js 16, TypeScript, Tailwind CSS v4, DeepSeek API |
| 2 | **AI Style Transfer Studio** `ai-style-transfer-studio/` | AI风格迁移 — 火山引擎 Ark 驱动的图片风格迁移工具，6种艺术风格，含用户系统和作品画廊 | Next.js 16, React 19, Prisma, Turso, NextAuth v5, Docker |
| 3 | **Portfolio Website** `portfolio-website/` | 个人作品集 — 暗色蓝紫宇宙主题静态站，5个交互工具（Prompt卡片生成器、多终端预览、工作流节点图、色彩析出、创意实验） | HTML, CSS, JavaScript (纯静态) |
| 4 | **Speech Float** `speech-float/` | 语音浮窗 — 灵动岛风格语音转文字工具，Python Tkinter桌面版 + Web版双实现 | Python, Tkinter, Web Speech API |
| 5 | **VSCode Speech Input** `vscode-speech-input/` | VSCode语音输入插件 — 使用 Web Speech API 语音转文字直接插入编辑器 | Node.js, Web Speech API, VS Code Extension API |

---

## Why This Matters / 意义

> **EN:** As a full-time student without external funding, API costs are the biggest bottleneck keeping my projects from growing. These open-source projects prove what's possible when a designer learns to code — and every contribution, credit, or collaboration helps push further.
>
> **中文：** 作为没有外部资助的全日制学生，API费用是限制我项目发展的最大瓶颈。这些开源项目证明了设计师学会编程后能做什么——每一份支持、积分或合作，都在帮我走得更远。

---

## Quick Start / 快速开始

Each project has its own README with setup instructions. Generally:

```bash
# AI projects (Next.js)
cd ai-creative-engine
npm install
cp .env.example .env.local  # add your API key
npm run dev
```

Static sites like `portfolio-website/` can be opened directly in a browser or deployed to Netlify/GitHub Pages.

---

## License / 许可证

Each project retains its original license. See individual project directories for details.
