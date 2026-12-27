# LT-Viewer

Minecraft 1.20.1 / LittleTiles 结构在线预览器（单文件，无需后端）。

在线地址：https://gardenia-gentlemen.github.io/LT-Viewer/

## 目录内容

- `index.html`：查看器本体。three.js、JSZip、1968 张贴图、2799 条方块中文名全部内嵌，运行时不联网。
- `.nojekyll`：关闭 Jekyll，静态文件原样发布。
- `README.md`：本说明。

本仓库只托管查看器，不附带数据包；结构与数据包由「结构书 / 字体 / 灯具 / 小型结构 / 树木」分包或 `AllInOne` 合并包另行分发，`download/` 目录为空。

## 使用

- 打开页面，把结构 zip（LT 数据包）拖进页面即可预览；也支持载入 `.snbt`、粘贴 LittleTiles 结构字符串或手动输入。
- 文件只在浏览器本地解析，不上传服务器。
- 操作：拖动旋转、滚轮/双指缩放、双击重置视图、点击方块看坐标；`←` / `→` 切换模型，空格、`E`、`R` 快捷控制。
- 夜晚模式：结构最大边小于 16 格时地板 16×16；大于等于 16 格时地板按结构宽、深各加 16 格（四边各外扩 8 格）。

## 更新

覆盖 `index.html` 后重新提交并 push，GitHub Pages 自动重建（CDN 缓存需几分钟）。

## 部署（GitHub Pages）

1. 仓库设为 public，把本目录文件放到仓库根目录
2. Settings → Pages → Source: Deploy from a branch，Branch: main / (root)，Save
3. 等 1–2 分钟访问 https://gardenia-gentlemen.github.io/LT-Viewer/
