# 海丰红场 · 三维建筑艺术展示

基于 Three.js 的红宫红场旧址（广东海丰）三维建筑艺术展示，**单文件 HTML**，无需构建、无外部依赖，打开即可运行。

![license](https://img.shields.io/badge/license-MIT-f3c969)
![build](https://img.shields.io/badge/build-none-brightgreen)
![pages](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f)

## 在线预览

👉 **https://yueliup.github.io/haifeng-hongchang/**

## 特性

- **单文件交付**：HTML + CSS + JS（含 Three.js 运行时）全部内联，双击 `index.html` 即可离线运行
- **程序化建模**：红宫、红场大门、彭湃铜像等建筑全部由代码生成，另含可选 GLB 铜像模型（解析失败时自动回退为程序化铜像）
- **日/夜双模式**：一键切换光照、天空与灯光氛围
- **多机位导览**：内置视角列表，点击建筑可平滑飞行聚焦
- **交互控制**：左键环绕、滚轮缩放、右键平移、自动环绕、复位视角
- **响应式**：适配桌面与移动端视口

## 本地运行

```bash
# 方式一：直接双击 index.html

# 方式二：起一个静态服务器（推荐，避免个别浏览器对本地文件的限制）
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 部署

仓库根目录即站点根目录，已启用 GitHub Pages（branch: `main`，path: `/`）。
推送到 `main` 后由 Pages 自动构建发布，无需任何 CI 配置。

## 目录结构

```
.
├── index.html    # 完整应用（单文件）
├── README.md
├── LICENSE
└── .nojekyll     # 跳过 Jekyll 处理，确保静态资源原样发布
```

## 版权与致谢

场景与代码用于建筑艺术展示与学习交流。红宫红场旧址位于广东省汕尾市海丰县，为全国重点文物保护单位。
