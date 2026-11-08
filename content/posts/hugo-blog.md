---
title: "用 Hugo + PaperMod 搭一个博客并部署到 GitHub Pages"
date: 2026-11-05T16:00:00+08:00
draft: false
tags: ["Hugo", "PaperMod", "GitHub Pages", "CI/CD"]
categories: ["建站"]
summary: "从 hugo new site 到 GitHub Actions 自动发布，把整个流程和三个卡住过的点记录下来，方便以后复现。"
---

## 一、环境准备

```bash
hugo version          # 需要 extended 版本，否则 SCSS 编译会报错
git --version
```

Ubuntu 上装 Hugo 最省事的是官方 `.deb`：

```bash
wget https://github.com/gohugoio/hugo/releases/download/v0.147.9/hugo_extended_0.147.9_linux-amd64.deb
sudo dpkg -i hugo_extended_0.147.9_linux-amd64.deb
hugo version
```

## 二、建站与主题

```bash
hugo new site blog && cd blog
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

用 submodule 而不是直接下载解压，好处是主题版本可追溯，且 GitHub Actions 里加一行 `submodules: recursive` 就能拉到。

## 三、核心配置

`hugo.toml` 里最关键的三处：

```toml
theme = "PaperMod"

[outputs]
  home = ["HTML", "RSS", "JSON"]   # 少了 JSON，搜索页永远没结果

[[menu.main]]
  identifier = "search"
  name = "搜索"
  url = "/search/"
  weight = 60
```

搜索页需要单独一个 `content/search.md`：

```yaml
---
title: "搜索"
layout: "search"
---
```

## 四、本地预览

```bash
hugo server --bind 0.0.0.0 -D
```

`--bind 0.0.0.0` 是为了让宿主机也能访问 `http://虚拟机IP:1313`；默认只监听 `127.0.0.1`，宿主机会打不开——这是第一个坑。

## 五、部署到 GitHub Pages

`.gitignore` 里必须有 `public/`，构建产物交给 CI 生成：

```
public/
resources/
.hugo_build.lock
```

工作流 `.github/workflows/hugo.yaml` 用 `peaceiris/actions-hugo` + `actions-gh-pages` 部署到 `gh-pages` 分支，然后 GitHub 仓库 Settings → Pages 里选 `gh-pages` 分支。

## 六、踩过的坑

1. **CSS 全丢**：`baseURL` 写成了 `https://username.github.io`（少了结尾斜杠），导致资源路径变成 `username.github.iocss/...`。
2. **Actions 报 `theme not found`**：`checkout` 少了 `submodules: recursive`。
3. **搜索没结果**：`[outputs]` 里漏了 `JSON`，浏览器控制台能看到 `index.json` 404。

## 七、小结

Hugo 的构建是「内容 + 模板 + 配置」三者的静态拼装，理解了目录结构和 `baseURL` 的作用，剩下都是配置细节。真正的效率提升来自 CI：写完 Markdown，`git push`，剩下的交给 Actions。
