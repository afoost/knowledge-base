# biglau 的知识库 · Quartz 站点

把本机 Obsidian 知识库 `D:\个人知识库` 发布成网站，静态托管在 GitHub Pages。

- 构建工具：[Quartz v5](https://quartz.jzhao.xyz) v5.5.0
- 站点地址：<https://afoost.github.io/knowledge-base/>
- 仓库：<https://github.com/afoost/knowledge-base>
- 部署方式：GitHub Actions（`.github/workflows/deploy.yml`），推送到 `main` 分支即自动构建发布

> 站点身份（GitHub 用户名 / 仓库名 / baseUrl）的唯一事实来源在
> 项目目录的 `scripts/publish.ps1` 顶部，不在本文件。

## 目录结构

```
.
├── content/              站点内容（由 sync-content.ps1 从知识库同步而来）
├── quartz/               Quartz 源码
│   └── styles/custom.scss  中文排版覆盖
├── quartz.config.yaml    站点配置（中文 locale、配色、字体策略、插件开关）
├── site/                 站点自有文件（首页 index.md，不来自知识库）
├── scripts/
│   ├── sync-content.ps1  知识库 → content/ 同步脚本
│   └── static-server.mjs 本地静态服务器（模拟 GitHub Pages 行为）
└── public/               构建产物（git 忽略）
```

## 日常使用

### 1. 改了知识库之后，同步内容

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\sync-content.ps1
```

脚本会把 `D:\个人知识库` 的 Markdown 复制到 `content/`，并做两处转换：

- 各目录的 `README.md` → `index.md`（Quartz 用 `index.md` 作目录索引页），
  同时自动把 README 的 H1 写成 frontmatter `title`、第一段正文写成 `description`，
  这样目录页显示的是「03 核心｜法规注册与指导原则」而不是文件夹名。
- `site/` 下的站点自有文件（首页）一并复制到 `content/` 根。

知识库是**只读源**，脚本永远不写回知识库。

### 2. 本地预览

```powershell
cd quartz
npx quartz build --serve --port 8080
```

或者用静态服务器预览构建产物（更接近 GitHub Pages 的行为，包括无 `.html` 后缀的路径）：

```powershell
node scripts\static-server.mjs quartz\public 8100 /knowledge-base
# 然后访问 http://localhost:8100/knowledge-base/
```

### 3. 推送部署

```powershell
cd quartz
git add -A
git commit -m "内容更新"
git push origin main
```

GitHub Actions 会自动构建并发布到 GitHub Pages（约 2–3 分钟）。

> 更省事的是用项目根目录的 `scripts\publish.ps1`——它会一次做完
> 同步知识库 → 校验 `baseUrl` 与仓库地址一致 → 提交 → 推送。

### 已上线的地址

- 站点：<https://afoost.github.io/knowledge-base/>
- 仓库：<https://github.com/afoost/knowledge-base>
- 构建日志：<https://github.com/afoost/knowledge-base/actions>

> **URL 形态**：Quartz 生成 `page.html`（文件）而非 `page/index.html`（目录），
> 站内链接都是**无尾斜杠**形式。实测 GitHub Pages：无尾斜杠 `200` 零重定向，
> 带尾斜杠 `308` 重定向到无尾斜杠。**不要给站内链接加尾斜杠。**

## 关键配置说明

| 配置 | 值 | 原因 |
| --- | --- | --- |
| `locale` | `zh-CN` | 界面文案（搜索框、日期、目录标签）走中文翻译 |
| `theme.fontOrigin` | `local` | 见下方「字体」 |
| `plugins: @quartz-community/cname` | `enabled: false` | 见下方「CNAME」 |
| `plugins: @quartz-community/og-image` | `enabled: false` | 社交图床要请求外部服务，中文站点用不上 |
| `plugins: @quartz-themes/core` | `enabled: false` | 不用 Obsidian 主题，用 `theme.colors` 自定配色 |

### 字体

`theme.fontOrigin` 用 `local`（不加载任何字体文件），正文走系统中文字体栈：

```
Noto Sans SC → PingFang SC → Hiragino Sans GB → Microsoft YaHei → Source Han Sans SC → sans-serif
```

**为什么不用 `selfHosted`**：`selfHosted` 会在构建时从 Google Fonts 下载字体随站点分发，
但构建用的是 Node 的 `fetch`（没有浏览器 UA），拿不到 `unicode-range` 分片的 woff2，
只能拿到整套 TTF——实测 3 个字重共 **30 MB**，站点体积从 1.75 MB 涨到 30 MB。
改用系统字体后字体流量归零，首屏更快，也不依赖 `fonts.googleapis.com`（国内不可达）。

### CNAME

`@quartz-community/cname` 插件会把 `baseUrl` 的主机名写进 `public/CNAME`。
部署到 `<用户名>.github.io/<仓库名>` 时，主机名是 `<用户名>.github.io`——
那是用户的**个人主页域名**，写进 CNAME 会让 GitHub Pages 把整个个人主页域名解析到本仓库，
后果超出预期。**只有用自有域名时**才应该启用这个插件。

## 中文相关的注意事项

- **URL 会被小写化**。Quartz v5 生成的所有 URL 都转小写并加连字符，
  所以 `02_核心_兽药GCP临床试验` 目录的地址是 `/02_核心_兽药gcp临床试验`。
- **字体覆盖要改 CSS 变量**。Quartz 基础样式用 `font-family: var(--bodyFont)`，
  在 `custom.scss` 里直接写 `body { font-family: ... }` 会被覆盖，
  正确做法是改写 `--bodyFont` / `--headerFont` / `--titleFont` / `--codeFont`。
- **页面结构**。Quartz v5 的正文容器是 `main.center`，不是 `article.article`；
  段落被包在 `div.el-p > p` 里，选 CSS 选择器时注意。

## 内容边界

`quartz.config.yaml` 的 `ignorePatterns` 排除了 `private`、`templates`、`.obsidian`、
`.workbuddy`；`.gitignore` 也再挡一层，防止私密内容误进版本库。

知识库本身约定「完全本地，不对外发送」。站点托管在 GitHub Pages，
内容随仓库公开可见——如后续有内容需要保密，放进 `content/private/`，
或改用私有仓库配合付费 Pages。

## 升级 Quartz

```bash
cd quartz
git fetch upstream v5
git merge upstream/v5      # 解决 quartz.config.yaml 与 custom.scss 的冲突
npm install
npx quartz plugin install --latest
```

上游完整文档留在 `_upstream-quartz-docs/`（未纳入版本库），可查配置项与插件说明。
