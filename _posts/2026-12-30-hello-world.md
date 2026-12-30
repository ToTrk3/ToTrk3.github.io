---
layout: post
title: "第一篇：用 GitHub Pages 搭建博客"
date: 2026-12-30 22:10:00 +0800
categories: [随笔]
tags: [GitHub Pages, Jekyll]
---

博客上线了。基于 GitHub Pages + Jekyll（minima 主题），免费、无需服务器，写 Markdown 后 `git push` 即可发布。

## 如何写新文章

在 `_posts/` 目录新建文件，命名格式 `YYYY-MM-DD-标题.md`，开头加上：

```
---
layout: post
title: "文章标题"
date: 2026-12-31 10:00:00 +0800
categories: [分类]
tags: [标签1, 标签2]
---

正文写在这里，支持标准 Markdown 与代码高亮。
```

然后提交推送：

```
git add .
git commit -m "新增文章"
git push
```

等几分钟，刷新 `https://ToTrk3.github.io` 就能看到新文章。
