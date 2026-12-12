# Hit the Road Jack

灯下夜读 · VENI VENI —— 一个单文件的 3D 翻页书阅读器。

## 简介

该项目由 GPT 生成，原文件为 `VeniVeni.html`。页面使用 Canvas + Three.js 实现三维翻页效果，字体、依赖与图片均已内嵌在单个 HTML 文件中，无需构建步骤。

功能包括：

- 3D 翻页书本效果，支持鼠标拖拽查看边缘
- 键盘左右方向键翻页、进度条跳转
- 全屏阅读、适应窗口、翻页声音开关
- 支持导入本地 PDF 或封面/封底图片

## 本地运行

直接用浏览器打开 `index.html` 即可。也可以在此目录启动静态服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 自定义书籍内容

通过 HTTP(S) 访问时，页面会自动检测以下文件（若存在则优先使用）：

- `assets/cover.jpg` — 封面
- `assets/back.jpg` — 封底
- `assets/book.pdf` — 书籍 PDF

若没有这些文件，页面会使用内嵌的默认内容。也可以在页面右上角用文件夹按钮手动导入本地 PDF 或图片。

## 部署

托管于 GitHub Pages，仓库地址：<https://github.com/shuzhi02121/Hit_the_Road_Jack>

站点地址：<https://shuzhi02121.github.io/Hit_the_Road_Jack/>
