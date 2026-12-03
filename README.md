# myblog

博客文章仓库。这里只存文章，主题和前端渲染在 [`soak`](https://github.com/205637827/soak) 仓库。

## 目录结构

```
content/
└── posts/
    └── <文章slug>/
        └── index.mdx
```

每篇文章是一个文件夹，里面一个 `index.mdx`。文件名固定叫 `index.mdx`，文件夹名就是文章 slug（URL 路径）。

## 文章格式

文件开头是 frontmatter，用 `---` 包住：

```yaml
---
title: "文章标题"
slug: "article-slug"
description: "摘要"
created: 2026-12-03 09:00:00
updated: 2026-12-03 09:00:00
draft: false
comment: true
toc: true
tags: ["标签1", "标签2"]
categories: ["建站心得"]
---

正文从这里开始，支持 Markdown 和 MDX。
```

必填字段：`title`、`created`。其他都有默认值。

`categories` 填分类名称，必须和 soa k 主题 `config/navbar.ts` 里的 `name` 一致，否则分类页不生成。当前可选分类：

- 建站心得
- 软件分享
- 一些教程
- 杂七杂八

## 发布方式

推荐用在线写作后台（见交付说明里的链接）：填标题、选分类、写正文、点发布，后台会自动把文章提交到这个仓库，然后 GitHub Actions 会把文章同步到 soak 主题并触发前端重新构建部署。

也可以手动在这里新建文件夹和 `index.mdx`，推送后同样会自动同步。
