<div align="center">

# 🤖 AI Coding Playground

**用 AI 写代码，把脑海中的想法变成真正可以运行的项目。**

这里收藏我使用 AI 编程完成的小游戏、实用工具、创意实验与有趣应用。

[作品展示](#-作品展示) · [项目理念](#-项目理念) · [如何运行](#-如何运行) · [创作方式](#-创作方式)

</div>

---

## 👋 关于这个仓库

`ai-coding-playground` 是我的 AI Coding 作品集，也是一个持续更新的 AI 编程实验场。

我会使用 AI 编程工具，把日常冒出的想法逐步变成小游戏、实用工具、Web 应用与创意实验。AI 会参与需求拆解、技术选型、界面设计、代码实现、调试和迭代，而我负责提出目标、做出判断并验收最终结果。

这些项目不一定庞大，也不一定完美，但都希望做到：

- 💡 **有想法**：解决一个问题，或者带来一点乐趣
- ▶️ **能运行**：不是只有截图或概念，而是可以亲自体验
- 📖 **易理解**：每个项目都有介绍、运行方法和必要说明
- 🔓 **可学习**：公开实现过程与源代码，供学习和交流
- 🤖 **AI 共创**：诚实记录 AI 在项目中的参与方式

> AI 可以让一个想法更快落地，但真正重要的仍然是提出问题、做出选择，以及不断把作品打磨得更好。

---

## 🧩 作品展示

每个作品都是一个相对独立的项目，可以单独安装、运行和体验。

| 项目 | 简介 | 类型 | 技术栈 | 在线体验 |
| :--- | :--- | :---: | :--- | :---: |
| [🌌 **3D 银河**](./projects/3d-galaxy/) | 可环绕、缩放和调节参数的实时粒子银河 | 3D 创意实验 | Three.js · WebGL2 · GLSL | [运行说明](./projects/3d-galaxy/README.md) |
| [✨ **致 yiyi · 银河告白**](./projects/for-yiyi/) | 四幕式互动银河故事，可自定义回忆、日期和名字 | 互动叙事 | WebGL2 · GLSL · Web Audio | [运行说明](./projects/for-yiyi/README.md) |
| [🌙 **月光浮空岛**](./projects/moonlit-floating-island/) | 可探索并点亮魔法水晶的动态 3D 浮空岛 | 3D 创意实验 | Three.js · WebGL · GLSL | [运行说明](./projects/moonlit-floating-island/README.md) |
| [🕳️ **坠入黑洞**](./projects/drop-into-black-hole/) | 可观察引力透镜并穿越事件视界的黑洞体验 | 3D 创意实验 | Three.js · WebGL2 · GLSL | [运行说明](./projects/drop-into-black-hole/README.md) |
| [🌷 **Yiyi 的花园**](./projects/yiyi-garden/) | 在花园里散步、切换天气或自动巡游 | 3D 互动体验 | Three.js · Electron | [网页 / Windows 版](./projects/yiyi-garden/README.md) |
| [🎄 **圣诞树 · 演示版**](./projects/christmas-tree/) | 用粒子和彩灯呈现的互动圣诞树 | 3D 创意实验 | 单文件 HTML | [运行说明](./projects/christmas-tree/README.md) |
| [🎹 **钢琴演奏家**](./projects/pianist/) | 在浏览器里弹钢琴、跟练和播放乐谱 | 音乐互动 | HTML · Web Audio | [运行说明](./projects/pianist/README.md) |
| [🧧 **新年贺卡**](./projects/new-year-card/) | 填写姓名和祝福语，制作中式电子贺卡 | 节日互动 | 单文件 HTML | [运行说明](./projects/new-year-card/README.md) |
| [**潮游**](./projects/chaoyou/) | 《潮游》网页演示版 | 网页演示 | HTML | [运行说明](./projects/chaoyou/README.md) |
| [🪐 **太阳系漫游**](./projects/solar-voyage/) | 在浏览器中探索太阳系 | 网页演示 | 单文件 HTML | [运行说明](./projects/solar-voyage/README.md) |
| [🌍 **下一圈，2027**](./projects/next-orbit-2027/) | 迎接 2027 年的跨年主题网页 | 网页演示 | 单文件 HTML | [运行说明](./projects/next-orbit-2027/README.md) |
| [❄️ **雪线之下**](./projects/snowline/) | 下载后用浏览器打开即可体验 | 网页演示 | 单文件 HTML | [运行说明](./projects/snowline/README.md) |

<!--
新增作品时，可以复制下面这一行：

| [🎮 **项目名称**](./projects/project-name/) | 一句话介绍这个项目 | 游戏 / 工具 / 实验 | Vue · TypeScript · Vite | [立即体验](https://example.com) |
-->

> ⭐ 如果某个作品给了你一点启发，欢迎为仓库点一个 Star。

---

## 🧭 项目理念

这个仓库想探索的不只是“AI 能不能写代码”，还有这些更有意思的问题：

1. 一个普通想法，能否借助 AI 快速变成可玩的作品？
2. 不同 AI 工具分别适合参与产品、设计、开发和测试的哪些环节？
3. 人应该如何描述需求、判断结果，并把 AI 生成的代码变成可靠的软件？
4. AI Coding 能否降低创作门槛，让更多人开始构建自己的工具和游戏？

我会用一个个小项目寻找答案。

---

## 🛠️ 创作方式

一个项目通常会经历以下过程：

```text
灵感 / 问题
    ↓
明确目标与最小可行版本
    ↓
与 AI 讨论方案和技术选型
    ↓
AI 辅助编写、解释和重构代码
    ↓
人工体验、判断、调试与迭代
    ↓
整理文档并发布
```

AI 可能参与的工作包括：

- 梳理需求与拆分任务
- 生成原型和基础代码
- 设计界面与交互方案
- 排查错误与补充测试
- 优化性能与代码结构
- 编写说明文档

所有项目都会经过人工检查和实际运行。AI 是创作伙伴，而不是最终质量的保证者。

---

## 📁 仓库结构

```text
ai-coding-playground/
├── README.md
├── projects/
│   ├── 3d-galaxy/
│   │   ├── README.md
│   │   └── index.html
│   ├── for-yiyi/
│   │   ├── README.md
│   │   └── index.html
│   ├── moonlit-floating-island/
│   │   ├── README.md
│   │   └── index.html
│   ├── new-year-card/
│   ├── chaoyou/
│   ├── solar-voyage/
│   ├── next-orbit-2027/
│   ├── snowline/
│   ├── pianist/
│   ├── christmas-tree/
│   ├── yiyi-garden/
│   └── drop-into-black-hole/
│       ├── README.md
│       └── index.html
└── LICENSE
```

建议每个项目至少包含：

- 项目简介与效果预览
- 技术栈和主要功能
- 本地运行步骤
- AI 参与说明
- 已知问题与后续计划
- 外部素材及其许可来源

---

## 🚀 如何运行

克隆整个仓库：

```bash
git clone https://github.com/chenpaopao/ai-coding-playground.git
cd ai-coding-playground
```

进入想体验的项目，并按照该项目目录中的 `README.md` 操作：

```bash
cd projects/3d-galaxy
```

这些项目均可按照各自 README 中的说明运行。部分单文件项目打开 `index.html` 即可体验，但可能需要联网加载 Three.js。

---

## 🤝 交流与贡献

欢迎通过 Issue：

- 分享你想看到的项目创意
- 反馈 Bug 或体验问题
- 提出功能与代码改进建议
- 交流 AI Coding 的工具、提示词和工作流

如果你想提交代码，请先说明要解决的问题，并尽量让一次提交只关注一件事。

---

## ⚠️ 说明

- 仓库中的项目主要用于学习、实验与作品展示。
- AI 生成的代码可能存在错误、安全风险或兼容性问题，请在用于正式环境前自行审查。
- 第三方模型、图片、音频、字体等素材遵循其原始许可，具体信息会在对应项目中注明。
- 各项目的开源许可可能不同，请以项目目录中的许可说明为准。

---

## 🌱 持续更新

这个仓库会随着新的灵感不断生长：也许是一个五分钟就能上手的小游戏，也许是一个解决日常麻烦的小工具，也许只是一次好奇心驱动的技术实验。

如果你也对 AI Coding 感兴趣，欢迎关注这个仓库，一起探索 AI 究竟能帮助我们创造什么。

<div align="center">

**AI Coding Playground — Imagine it. Build it with AI.**

Made with curiosity, code and AI.

</div>
