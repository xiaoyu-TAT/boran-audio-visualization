# CosmicGestureLab | 小雨实验室

![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Three.js](https://img.shields.io/badge/Three.js-r160-black) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Vision-orange)

**CosmicGestureLab** 是一个基于 WebGL 的沉浸式前端实验项目，将**3D 粒子系统**、**实时音频频谱分析**与**手势识别技术**融合，创造出一个可交互的赛博朋克宇宙空间。

---

## ✨ 核心特性

*   **🌌 动态粒子宇宙**
    *   36,000+ 个动态计算的粒子点云，支持辉光（Bloom）与景深效果。
    *   内置 9 种数学几何形态（虫洞隧道、数据螺旋、赛博波场、莫比乌斯环等），支持按键平滑切换。
*   **🎵 实时音频可视化**
    *   利用 Web Audio API 解析音频频谱。
    *   **低频 (Bass)**：驱动粒子震动与环境光晕。
    *   **中频 (Mid)**：控制漩涡扭曲与空间形变。
    *   **高频 (High)**：触发粒子的高光闪烁效果。
*   **🖐️ AI 手势交互**
    *   集成 Google MediaPipe Hands 视觉模型。
    *   通过摄像头实时捕捉手部动作：
        *   **手掌张开**：宇宙膨胀，粒子扩散。
        *   **手掌收缩/握拳**：宇宙坍缩，黑洞引力增强。
*   **🎛️ 玻璃拟物化 UI**
    *   全中文科幻风格 HUD 界面 (Glassmorphism)。
    *   提供完整的参数控制台（粒子密度、辉光强度、频段权重等）。

---

## 🛠️ 技术栈

*   **渲染引擎**: [Three.js](https://threejs.org/) (WebGL)
*   **计算机视觉**: [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) (Hand Landmarker)
*   **音频处理**: Web Audio API
*   **后期处理**: Three.js EffectComposer (UnrealBloomPass)
*   **开发语言**: 原生 JavaScript (ES6 Modules)

---

## 🚀 快速开始

本项目设计为**单文件应用**，无需复杂的构建流程。

### 方法 1: 使用 VS Code Live Server (推荐)
由于浏览器安全策略（CORS），直接双击打开 HTML 文件可能会导致摄像头或音频加载失败。建议使用本地服务器：

1. 克隆或下载本项目。
2. 在 VS Code 中安装 "Live Server" 插件。
3. 右键点击 `index.html`，选择 "Open with Live Server"。

### 方法 2: 部署到静态 Web 服务
将 `index.html` 部署到 GitHub Pages, Vercel 或 Netlify 即可直接访问。

---

## 🎮 操作指南

### 键盘控制
| 按键 | 功能 |
| :--- | :--- |
| **Space (空格)** | 切换下一个几何形态 (虫洞 -> 螺旋 -> 莫比乌斯环...) |

### 界面控制
*   **上传音频文件**：点击控制台中的按钮选择 `.mp3` 或 `.wav` 文件。
*   **滑块调节**：实时调整低中高频对画面的影响权重、粒子大小及发光强度。

### 手势控制
*   确保浏览器已授予摄像头权限。
*   将手掌举至摄像头前：
    *   **靠近镜头/张开手**：粒子系统向外爆发。
    *   **远离镜头/捏合**：粒子系统向内收缩。

---

## 📝 注意事项

1.  **性能要求**：本项目包含大量粒子计算与后期泛光处理，建议在配有独立显卡的设备上运行。
2.  **浏览器兼容性**：推荐使用最新版 Chrome、Edge 或 Safari (支持 WebGL2 和 WebGPU)。
3.  **音频版权**：项目仅提供可视化功能，不包含任何预设音乐文件，请自行上传本地音频体验。

---

## ⚖️ 开源协议

MIT License. Copyright (c) 2024 小雨实验室.
