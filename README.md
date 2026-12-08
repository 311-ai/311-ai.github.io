# 松风斋 · 古风个人博客

一座以水墨、宣纸、朱砂为骨的古风个人博客，纯静态页面（HTML + CSS + 原生 JS），无需构建、可直接部署于 GitHub Pages。开箱即用，访问即见。

> 结庐在人境，而无车马喧。

## 页面一览

| 文件 | 说明 |
| --- | --- |
| `index.html` | 首页：山水页首、近日文章、关于一瞥 |
| `posts.html` | 文章目录 |
| `about.html` | 关于斋主 |
| `post-1.html` | 文章《茶烟一缕》（闲居） |
| `post-2.html` | 文章《听雨》（随笔） |
| `post-3.html` | 文章《雪夜读书》（读书） |
| `css/style.css` | 全站样式（宣纸底色、墨色、朱砂、山水 SVG、印章） |
| `js/main.js` | 滚动淡入、回到顶部 |

## 如何改成你自己的

1. **斋名与署名**：全站搜「松风斋」「松风居士」，替换为你的博客名与笔名。
2. **页首题字**：在 `index.html` 中修改 `<h1>` 与 `.hero-tagline`、`.hero-desc`。
3. **关于页**：编辑 `about.html` 里的简介与标签。
4. **写新文章**：复制任意 `post-N.html`，改标题、正文、日期，再在 `posts.html` 与 `index.html` 里加一条链接即可。
5. **配色**：在 `css/style.css` 顶部 `:root` 中调整 `--cinnabar`（朱砂）、`--indigo`（黛青）、`--paper`（宣纸）等变量。

## 本地预览

直接双击 `index.html` 即可浏览；或在目录下运行任意静态服务器，例如：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 GitHub Pages

本站已按 GitHub Pages 的静态托管要求组织：仓库根目录即站点根目录，并放置 `.nojekyll` 以跳过 Jekyll 处理。

开启方式：仓库 `Settings → Pages`，Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存即可。稍候访问 `https://<你的用户名>.github.io/<仓库名>/`。

---

© 2026 松风斋 · 浮生若梦，且行且记
