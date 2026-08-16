# 14-文章创作与Front-Matter

对应原版 Suka 文档的 [开始创作](https://theme-suka.skk.moe/docs/writing/) 章节。

## 创建文章

### 命令行

```bash
hexo new <文章标题>
```

### 手动创建

在站点根目录的 `source/_posts/` 下新建 `.md` 文件即可，文件名会决定文章 URL。

## Front-Matter

除 Hexo 官方 Front-Matter（`title` / `date` / `tags` / `categories` / `permalink` 等，见 [Hexo 文档](https://hexo.io/zh-cn/docs/front-matter)）以外，本主题扩展了以下参数：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `thumbnail` | 空 | 文章缩略图地址（首页卡片背景图） |
| `toc` | `true` | `false` 时关闭该文章的目录 |
| `busuanzi_offset` | `0` | 该文章的不蒜子阅读量起始偏移 |
| `license` | 主题配置 | 覆盖该文章的版权协议文本 |
| `hide_license` | `false` | `true` 时隐藏该文章的版权声明 |
| `comments` | `true` | `false` 时关闭该文章的评论区 |
| `top` | `false` | `true` 时文章在首页置顶 |

### 示例

```markdown
---
title: 示例文章
date: 2026-08-16 12:00:00
tags: [教程]
categories: [技术]
thumbnail: /img/cover.jpg
toc: true
comments: true
license: '本文使用 <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" target="_blank">CC BY-NC-SA 4.0</a> 协议'
---

正文内容...
```

### 摘要控制

- 使用 `<!-- more -->` 手动精确截断摘要（推荐）
- 未手动截断时，取 `post.entry_excerpt`（默认 120 字）作为摘要，见 [[05-文章与目录]]

## 相关页面

- [[05-文章与目录]]
- [[13-独立页面]]
