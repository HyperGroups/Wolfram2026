# Wolfram2026

Wolfram / Mathematica 札记与文章站点。根目录三层级：

| 目录 | 用途 |
|------|------|
| `content/` | 写作素材（草稿、笔记） |
| `jekyll/` | Jekyll 开发项目（主题、布局、配置） |
| `site/` | 最终站点（`jekyll build` 输出，用于部署） |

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

输出到 `site/` 目录。

## 部署

GitHub Pages 可选择部署来源：

- **方式 A**：Settings → Pages → 选 `gh-pages` 分支（需 CI 将 `site/` 推送到该分支）
- **方式 B**：Settings → Pages → 选 `main` 分支，Root 选 `/` 或 `/docs`（若使用 docs 需改 `_config.yml` 的 destination）

## 写作流程

1. 在 `content/drafts/` 或 `content/notes/` 写草稿
2. 整理后移到 `jekyll/_posts/`，按 `YYYY-MM-DD-slug.md` 命名
3. 执行 `jekyll build` 生成 `site/`
