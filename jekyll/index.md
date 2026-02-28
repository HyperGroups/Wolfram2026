---
layout: default
title: Wolfram2026
---

# {{ site.name }}

{{ site.description }}

本站聚焦 Wolfram / Mathematica 最新札记与文章，采用 Markdown + Jekyll 构建，部署于 GitHub Pages。主题来自 [MathematicaLegacy](https://github.com/HyperGroups/MathematicaLegacy)。

---

## 文章列表

{% for post in site.posts %}
- [{{ post.date | date: "%Y-%m-%d" }} {{ post.title }}]({{ site.baseurl }}{{ post.url }})
{% endfor %}
