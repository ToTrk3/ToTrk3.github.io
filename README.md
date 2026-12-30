# 学习笔记（ToTrk3.github.io）

个人技术博客，基于 GitHub Pages + Jekyll（minima 主题）。

## 写文章

在 `_posts/` 下新建 `YYYY-MM-DD-标题.md`，带 Front Matter：

```
---
layout: post
title: "文章标题"
date: 2026-12-31 10:00:00 +0800
categories: [AI Infra]
tags: [标签1, 标签2]
---

正文（支持 Markdown 与代码高亮）。
```

`categories` 填对应栏目名，文章会自动出现在该栏目页下。可选栏目：AI Infra、Agent 开发、开发组件、云原生、系统运维、随笔。

## 新增一个栏目（扩展）

1. 在 `_config.yml` 的 `nav` 列表里加一行：`- title: 栏目名` 和 `url: /categories/slug/`
2. 新建 `categories/slug.md`，照抄现有分类页，把 `title`、`permalink`、`cat="栏目名"` 改成新的
3. 写文章时 `categories: [栏目名]` 即可

## 发布

```
git add . && git commit -m "更新内容" && git push
```

几分钟后刷新 `https://ToTrk3.github.io` 生效。本地预览需装 Ruby + Jekyll 后运行 `bundle exec jekyll serve`。
