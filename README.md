# Wolfram2026

Wolfram / Mathematica 札记与文章站点。根目录三层级：

| 目录 | 用途 |
|------|------|
| `content/` | 写作素材（草稿、笔记） |
| `jekyll/` | Jekyll 开发项目（主题、布局、配置） |
| `docs/` | 最终站点（`jekyll build` 输出，GitHub Pages 可选的 /docs 部署源） |

## 本地开发

```bash
cd jekyll
bundle install
bundle exec jekyll serve
```

浏览器访问 <http://localhost:4000/Wolfram2026/>。

## 构建站点

```bash
cd jekyll
bundle exec jekyll build
```

输出到 `docs/` 目录。

## 部署

Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`，Branch 选 `main`，Folder 选 `/docs`。构建后将 `docs/` 提交并推送即可。

## 写作流程

1. 在 `content/drafts/` 或 `content/notes/` 写草稿
2. 整理后移到 `jekyll/_posts/`，按 `YYYY-MM-DD-slug.md` 命名
3. 执行 `jekyll build` 生成 `docs/`
