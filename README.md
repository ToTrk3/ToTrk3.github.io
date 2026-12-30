# 学习笔记（ToTrk3.github.io）

个人技术博客，基于 GitHub Pages + Jekyll（minima 主题）。

## 栏目结构

- 学习笔记（首页）
- AI Infra
  - 前置知识
  - CUDA 编程
- Agent 开发
- 开发组件
- 随笔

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

`categories` 填对应栏目名，文章会自动出现在该栏目页下。

**写到 AI Infra 的子栏目时，把父栏目和子栏目一起填**，这样文章会同时出现在子栏目页和 AI Infra 总览：

```
categories: [AI Infra, 前置知识]    # 或 [AI Infra, CUDA 编程]
```

## 新增一个栏目（扩展）

1. 在 `_config.yml` 的 `nav` 列表里加一行：`- title: 栏目名` 和 `url: /categories/slug/`
2. 新建 `categories/slug.md`，照抄现有分类页，把 `title`、`permalink`、`cat="栏目名"` 改成新的
3. 若要加子栏目：在父栏目 `nav` 项下加 `children:` 列表；新建子栏目页并在父栏目页的「子栏目」区块加一个链接
4. 写文章时 `categories` 填对应栏目名即可

## 发布

```
git add . && git commit -m "更新内容" && git push
```

几分钟后刷新 `https://ToTrk3.github.io` 生效。本地预览需装 Ruby + Jekyll 后运行 `bundle exec jekyll serve`。
