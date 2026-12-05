# BlowrJam 博客使用指南

个人博客，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，推送到 `main` 后由 GitHub Actions 自动构建并部署到 GitHub Pages。

- 线上地址：<https://vikingshow.github.io/>
- 仓库：`VikingShow/vikingshow.github.io`
- 部署工作流：`.github/workflows/hugo.yaml`

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `content/posts/` | 文章（Markdown） |
| `content/` | 其他页面，如关于页、搜索页 |
| `archetypes/default.md` | `hugo new` 新建文章时的模板 |
| `static/` | 静态文件，图片可放 `static/images/` |
| `themes/PaperMod/` | 主题（git submodule，不要直接改） |
| `hugo.toml` | 站点配置 |
| `layouts/` | 需要覆盖主题模板时使用（目前为空） |
| `public/` | 构建产物，已忽略，**不要手动编辑或提交** |

## 一、本地环境（只做一次）

1. 安装 Hugo extended（版本需 ≥ 0.158.0）：

   ```bash
   # Arch Linux
   sudo pacman -S hugo
   # macOS
   brew install hugo
   ```

   检查：

   ```bash
   hugo version
   ```

2. 克隆仓库（带子模块）：

   ```bash
   git clone --recurse-submodules git@github.com:VikingShow/vikingshow.github.io.git
   cd vikingshow.github.io
   ```

   如果已经克隆但 `themes/PaperMod/` 是空的：

   ```bash
   git submodule update --init --recursive
   ```

## 二、日常写作流程

### 1. 新建文章

在仓库根目录执行：

```bash
hugo new posts/my-new-post.md
```

会基于 `archetypes/default.md` 生成 `content/posts/my-new-post.md`，默认 `draft = true`。
**写完后务必把 `draft` 改成 `false`，否则不会发布。**

### 2. 本地预览

```bash
hugo server -D
```

打开 <http://localhost:1313/>，修改文件会自动刷新。`-D` 表示包含草稿。`Ctrl+C` 停止。

### 3. 提交发布

```bash
git add -A
git commit -m "post: 文章标题"
git push origin main
```

推送后 GitHub Actions 会自动构建部署，通常 20 秒到 1 分钟。在仓库的 **Actions** 页面查看进度；两个 job（`build`、`deploy`）都变绿即发布成功。

## 三、文章 Front Matter

新建文章默认长这样：

```toml
---
title = 'My New Post'
date = '2026-12-05T...'
draft = true
tags: []
categories: []
ShowToc: true
TocOpen: true
---
```

常用字段：

| 字段 | 说明 |
| --- | --- |
| `title` | 标题 |
| `date` | 发布日期，未来日期默认不会被构建 |
| `draft` | `true` 为草稿，线上不发布 |
| `tags` / `categories` | 标签、分类 |
| `summary` | 列表页显示的摘要（不写则截取正文） |
| `cover.image` | 封面图，如 `cover = { image = "/images/cover.jpg", alt = "封面" }` |
| `showToc` / `tocOpen` | 是否显示目录 / 默认展开 |
| `hiddenInHomeList` | `true` 时不在首页列表显示 |
| `disableShare` | `true` 时隐藏分享按钮 |

日期建议写成 `2026-12-05` 或带时间的完整格式。站点是中文，`title` 用中文没问题。

## 四、写文章常用技巧

### 图片

方式一：放到 `static/images/`，正文里引用：

```markdown
![说明文字](/images/foo.png)
```

方式二（推荐，文章和图片放一起）：用页面包（page bundle）：

```bash
hugo new posts/my-post/index.md
```

然后把图片放进 `content/posts/my-post/`，正文直接：

```markdown
![说明文字](foo.png)
```

### 代码块

````markdown
```bash
hugo server -D
```
````

站点已开启代码复制按钮（`ShowCodeCopyButtons`）。

### 草稿与定时发布

- 草稿：`draft = true`，本地 `hugo server -D` 可见，线上不发布。
- 定时：把 `date` 设为未来时间，到期后下次构建会自动发布（前提是 `draft = false`）。

## 五、站点配置（`hugo.toml`）

当前配置：

```toml
baseURL = 'https://vikingshow.github.io/'
locale = 'zh-cn'
languageCode = 'zh-cn'
defaultContentLanguage = 'zh-cn'
title = 'BlowrJam'
theme = 'PaperMod'

[params]
  defaultTheme = "auto"
  ShowReadingTime = true
  ShowCodeCopyButtons = true
```

注意 `[params]` 这个段落名不能拼错，否则里面的配置全部不生效。

### 添加菜单

在 `hugo.toml` 末尾追加：

```toml
[[menu.main]]
  name = "文章"
  url = "/posts/"
  weight = 10

[[menu.main]]
  name = "标签"
  url = "/tags/"
  weight = 20

[[menu.main]]
  name = "关于"
  url = "/about/"
  weight = 30
```

### 关于页

新建 `content/about.md`：

```markdown
---
title: "关于"
date: 2026-12-05
---

这里写关于你和这个博客的介绍。
```

### 归档页

新建 `content/archives.md`：

```markdown
---
title: "归档"
layout: "archives"
url: "/archives/"
summary: "archives"
---
```

再在菜单里加一项 `url = "/archives/"`。

### 搜索页

1. `hugo.toml` 中开启 JSON 输出：

   ```toml
   [outputs]
     home = ["HTML", "RSS", "JSON"]
   ```

2. 新建 `content/search.md`：

   ```markdown
   ---
   title: "搜索"
   layout: "search"
   url: "/search/"
   summary: "search"
   placeholder: "搜索文章..."
   ---
   ```

3. 菜单里加 `url = "/search/"`。

### 其他常用 PaperMod 参数（放在 `[params]` 下）

```toml
[params]
  ShowShareButtons = true      # 分享按钮
  ShowBreadCrumbs = true       # 面包屑
  ShowPostNavLinks = true      # 上一篇/下一篇
  ShowCodeCopyButtons = true
  ShowReadingTime = true
  ShowToc = true               # 全局默认显示目录
  TocOpen = false
  DateFormat = "2006-01-02"    # 列表页日期格式
  mainSections = ["posts"]     # 首页列表只显示 posts
```

## 六、发布与部署

### 自动部署

- 工作流：`.github/workflows/hugo.yaml`
- 触发条件：推送到 `main`，或在 Actions 页面手动 `Run workflow`
- 构建步骤大致为：检出代码（含子模块）→ 安装 Hugo → `hugo --gc --minify` → 上传 artifact → 部署到 Pages
- 部署产物是 `public/`，但它是自动生成的，不要提交（已在 `.gitignore` 中）

### 首次在 GitHub 上配置（已配置好，供参考）

1. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
2. 推送代码后等待 Actions 完成。
3. 如首次部署失败并提示 Pages 未启用，可在 `configure-pages` 步骤加 `enablement: true`。

### 主题更新

```bash
git submodule update --remote themes/PaperMod
git add themes/PaperMod
git commit -m "chore: update PaperMod"
git push
```

更新前先在本地 `hugo server` 预览，确认样式和功能正常。

## 七、常见问题排查

| 现象 | 排查方向 |
| --- | --- |
| 线上 404 | 去 **Actions** 看最近一次运行是否失败；确认 Pages 的 Source 是 **GitHub Actions** |
| 日志出现 `hugo: command not found` | workflow 缺少安装 Hugo 的步骤，检查 `.github/workflows/hugo.yaml` 里的 `Install Hugo CLI` |
| 推送后页面没变化 | Actions 还没跑完；等它变绿后强制刷新（`Ctrl+Shift+R`），CDN 可能有延迟 |
| 新文章不显示 | `draft = true`？`date` 是未来时间？是否在 `content/posts/` 下？是否设了 `hiddenInHomeList`？ |
| 首页空白 | `content/` 里没有文章；先写一篇并设为 `draft = false` |
| 本地样式错乱/主题缺失 | `git submodule update --init --recursive` |
| 改了 `[params]` 不生效 | 拼写是否正确（是 `params` 不是 `parmas`）；用 `hugo config` 检查是否被读取 |
| 本地构建报错 | 先跑一次 `hugo --gc --minify` 看完整报错，修好再推送 |

## 八、常用命令速查

```bash
hugo new posts/my-post.md      # 新建文章
hugo server -D                 # 本地预览（含草稿）
hugo --gc --minify             # 本地模拟生产构建，检查错误
hugo config                    # 查看最终生效的配置
git status                     # 查看改动
git add -A && git commit -m "post: 标题"
git push origin main           # 推送即发布
```

## 九、发布检查清单

- [ ] `draft` 已改为 `false`
- [ ] `date` 不是未来时间（除非就是要定时发布）
- [ ] 本地 `hugo server -D` 预览无误
- [ ] `hugo --gc --minify` 构建无报错
- [ ] 提交并推送到 `main`
- [ ] Actions 中 `build` 和 `deploy` 均为绿色
- [ ] 打开线上页面确认更新
