# 个人博客（Hugo + PaperMod）

《Linux 基础及应用》结课作业。站点在 Linux 虚拟机上构建，本地预览与 GitHub Pages 双通道访问。

## 技术栈

- Hugo（extended，静态站点生成）
- PaperMod 主题（git submodule 引入）
- GitHub Actions + peaceiris/actions-gh-pages 自动构建并发布到 `gh-pages`

## 目录结构

```
.
├── hugo.toml                    # 站点配置：主题、六菜单、JSON 输出、首页信息
├── content/
│   ├── about.md                 # 关于页：姓名 / 专业 / 照片
│   ├── archives.md              # 归档页（layout: archives）
│   ├── search.md                # 搜索页（layout: search）
│   └── posts/                   # 文章（draft: false）
├── static/images/               # 图片资源
├── themes/PaperMod/             # git submodule
└── .github/workflows/hugo.yaml  # CI：构建 + 部署
```

## 本地运行

```bash
# 1. 克隆（含主题子模块）
git clone --recursive https://github.com/USERNAME/USERNAME.github.io.git
cd USERNAME.github.io

# 2. 启动，允许宿主机访问
hugo server --bind 0.0.0.0 -D

# 3. 虚拟机内访问 http://localhost:1313
#    宿主机访问 http://<虚拟机IP>:1313
```

打包静态文件：

```bash
hugo --minify --gc      # 产物在 public/
```

## 部署到 GitHub Pages

1. 新建仓库（不要勾选 README / .gitignore 初始化），本地 `git remote add origin` 后推送 `main` 分支；
2. 确认 `.gitignore` 含 `public/`，构建产物不进仓库；
3. Actions 首次运行成功后，仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch → `gh-pages` / root**；
4. 几分钟后访问 `https://USERNAME.github.io/`。

## 关键配置说明

| 配置 | 作用 |
| --- | --- |
| `theme = "PaperMod"` | 启用主题 |
| `[outputs] home = ["HTML","RSS","JSON"]` | 生成 `index.json`，搜索页的数据源 |
| `[[menu.main]]` × 6 | 首页 / 关于 / 标签 / 分类 / 归档 / 搜索 |
| `[params.homeInfoParams]` | 首页个人简介 |
| `submodules: recursive` | CI 里拉取主题的关键，缺了会报 theme not found |

## 遇到的问题与解决办法

1. **宿主浏览器打不开 `http://IP:1313`**
   原因：`hugo server` 默认只监听 `127.0.0.1`。
   解决：启动时加 `--bind 0.0.0.0`，必要时在防火墙放行 1313。

2. **GitHub Pages 上样式全丢**
   原因：`baseURL` 缺少结尾斜杠，资源被拼成 `https://username.github.iocss/style.css`。
   解决：`baseURL` 写成 `https://USERNAME.github.io/`，本地构建也保持一致。

3. **Actions 报 `module "PaperMod" not found`**
   原因：`actions/checkout` 默认不拉子模块。
   解决：`with: submodules: recursive`（并保留 `.gitmodules`）。

4. **搜索框输入无结果**
   原因：`[outputs]` 里没有 `JSON`，`/index.json` 返回 404。
   解决：补上 `home = ["HTML", "RSS", "JSON"]`，`hugo` 重新构建。

5. **改了 systemd/配置后没生效**
   通用套路：配置类先校验（`sshd -t`、`hugo --panicOnWarning`），服务类先 `daemon-reload`，再 `restart`，最后看 `journalctl`。

## 许可

内容为课程学习记录，主题版权归 PaperMod 作者所有。
