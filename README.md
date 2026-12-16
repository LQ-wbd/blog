# My Blog

一个简洁、现代、适合长期写作的 Astro 中文博客。

## 使用方式

1. 把整个项目上传到 GitHub。
2. 在 Cloudflare Pages 中连接这个 GitHub 仓库。
3. 构建命令：`npm run build`
4. 输出目录：`dist`
5. 部署后，在 Cloudflare Pages 的 Custom domains 中绑定你的域名。

## 修改站点信息

- `astro.config.mjs`：把 `https://example.com` 改成你的真实域名。
- `src/config.ts`：修改博客标题、描述、作者。
- `src/content/blog/`：新增 Markdown 文章。

## 写文章

复制 `src/content/blog/hello-world.md`，修改 frontmatter 和正文即可。

文章格式：

```md
---
title: 文章标题
description: 文章简介
pubDate: 2026-10-21
tags: ["随笔", "生活"]
---

正文……
```
