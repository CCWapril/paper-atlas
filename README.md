# Paper Atlas

An interactive star map for exploring and searching research papers on LLMs, recommender systems, AI, and scaling.

Paper Atlas 是一个可交互、可检索的论文星图，整理大语言模型、推荐系统、多模态与 Scaling Up 方向的研究论文。

- **在线访问**：[ccwapril.github.io/paper-atlas](https://ccwapril.github.io/paper-atlas/)
- **代码仓库**：[github.com/CCWapril/paper-atlas](https://github.com/CCWapril/paper-atlas)

## 主要功能

- **交互式星图**：按研究领域聚类，支持拖动、缩放、分类筛选和查看论文详情。
- **论文检索**：搜索标题、作者、机构、研究笔记和个人笔记。
- **筛选与排序**：按分类、年份和机构筛选，支持多种排序方式与结果布局。
- **个人整理**：收藏论文，记录和导出个人笔记。
- **原文链接**：跳转至 arXiv 或论文官方页面。

收藏与个人笔记保存在当前浏览器的 localStorage 中，不会上传或共享。

## 本地运行

本项目使用原生 HTML、CSS 和 JavaScript，无需安装依赖或构建。

```bash
git clone https://github.com/CCWapril/paper-atlas.git
cd paper-atlas
python3 -m http.server 8000
```

然后在浏览器中打开 [http://localhost:8000](http://localhost:8000)。

请通过本地服务器访问，不要直接双击 `index.html`，以免浏览器阻止加载论文数据。

## 数据与部署

- 论文数据位于 `data/papers.json`。
- 数据同步脚本位于 `scripts/sync_data.py`。
- 网站通过 GitHub Pages 发布，更新推送到 `main` 分支后自动部署。
