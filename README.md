# LT-Viewer

Minecraft 1.20.1 / LittleTiles 结构在线预览器（单文件，无需后端）。

在线地址：https://<你的用户名>.github.io/<仓库名>/

## 部署（GitHub Pages）

1. 新建仓库（public），把本目录所有文件上传到仓库根目录
2. Settings → Pages → Source: Deploy from a branch，Branch: main / (root)，Save
3. 等 1–2 分钟，访问 https://<你的用户名>.github.io/<仓库名>/

命令行方式：

```bash
git init
git add -A
git commit -m "LT-Viewer site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

## 说明

- index.html 即查看器本体，three.js / JSZip / 1968 张贴图 / 2799 条方块中文名全部内嵌，运行时不联网
- 打开后把结构 zip（LT 数据包）拖进页面即可预览；文件只在浏览器本地解析，不上传服务器
- download/ 里附带了当前最新的结构包，方便直接下载
- 更新查看器：覆盖 index.html 重新 push，Pages 自动重建（CDN 缓存几分钟）
