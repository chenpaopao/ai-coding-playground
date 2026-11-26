# 资源来源与许可

## 本项目自身

`electron/`、`src/`、`scripts/`、`tests/`、`build/` 下的代码与由它们生成的内容，以 MIT 许可提供。

## 美术、音频与字体

| 内容 | 来源 |
| --- | --- |
| 地形、花卉、草、树、灌木、藤蔓、建筑、石块等全部 3D 模型 | 由 `src/scene`、`src/vegetation` 中的代码在运行时生成 |
| 草地、泥土、碎石、石材、木材、树皮、叶片、水面法线等全部纹理 | 由 `src/scene/textures.js` 在运行时生成 |
| 天空、云、星空、太阳与月亮 | 着色器实时绘制（`src/scene/createSky.js`） |
| 远景树的贴图 | 启动时由本项目的树模型离屏渲染得到 |
| 风声、雨声、水声、鸟鸣 | 由 `src/audio/AudioManager.js` 用 WebAudio 实时合成 |
| 应用图标 `build/icon.ico` | 由 `scripts/make-icon.mjs` 用代码绘制 |
| 园名牌与界面文字 | 使用操作系统自带的字体（楷体、微软雅黑、Segoe UI 等），**不随应用分发任何字体文件** |

项目中**没有**任何第三方模型、贴图、HDRI、音频或字体文件，也不从网络加载任何资源。

## 随应用分发的第三方软件

| 组件 | 用途 | 许可 |
| --- | --- | --- |
| [Three.js](https://github.com/mrdoob/three.js) 0.187（含 `examples/jsm` 中的 OrbitControls、EffectComposer、RenderPass、UnrealBloomPass、OutputPass、ShaderPass） | 3D 渲染，由 Vite 打包进 `dist/` | MIT |
| [Electron](https://github.com/electron/electron) 39 | 桌面运行时 | MIT |
| Chromium 及其依赖（随 Electron 分发，包括 FFmpeg、ANGLE、SwiftShader 等） | 浏览器内核 | BSD 等，完整清单见安装目录下的 `LICENSES.chromium.html` |

Electron 的许可文本见安装目录下的 `LICENSE.electron.txt`。

## 仅在开发与打包时使用（不随应用分发）

| 组件 | 用途 | 许可 |
| --- | --- | --- |
| [Vite](https://github.com/vitejs/vite) | 前端构建 | MIT |
| [electron-builder](https://github.com/electron-userland/electron-builder) | 生成安装版与便携版 | MIT |
| NSIS | 安装器（由 electron-builder 下载并调用） | zlib/libpng |
| [puppeteer-core](https://github.com/puppeteer/puppeteer) | 端到端测试 | Apache-2.0 |
