# verdure · 低饱和浅绿 + 暖白的连载小说站

一套零后端、纯静态的个人小说/同人作品网站。内容写在 Markdown 里，Python 脚本自动生成整站，GitHub Actions 提交后自动发布到 GitHub Pages。配色为低饱和鼠尾草绿（#5f8268）+ 暖白（#fffdf8）。

## 目录结构

```
verdure-site/
├── content/site.json        # 站点与作品配置（站名、作者、作品信息、首页文案）
├── chapters/01.md...        # 连载章节，一行标题 + 正文，数字编号自动排序
├── stories/evening-breeze.md# 单篇完结作品全文
├── build.py                 # 构建脚本：把上面的内容生成静态 HTML
├── chapter_source.py        # 章节/单篇解析
├── validate.py              # 发布前校验链接与元数据
├── style.css                # 全站样式（配色变量在文件开头 :root）
├── app.js                   # 阅读器交互：字号/字体/主题/收藏/进度/搜索
├── fonts/                   # Orbitron 字体（英文大标题）
├── .github/workflows/pages.yml  # 自动构建发布工作流
└── dist/                    # 构建输出（不用手动改，发布的就是这里）
```

## 本地预览

需要 Python 3.10+，无第三方依赖：

```bash
cd verdure-site
python3 build.py
python3 validate.py
python3 -m http.server 8000 --directory dist
```

浏览器打开 http://localhost:8000 查看。

## 改成你自己的站

**1. 站点信息**：编辑 `content/site.json`
- `name`：站名（导航栏、页脚、标题栏）
- `author`：作者署名（封面、作品页）
- `description`：站点描述（搜索结果、分享卡片）
- `hero`：首页大标题两行 `codes`、眉标 `kicker`、宣言 `manifesto`、底部三行文字、结尾签名 `signature`

**2. 作品信息**：同一个 JSON 里的 `works`
- 第一本是连载（`chapters_directory` 指向章节目录）
- 其余作品用 `"format": "single"` + `source_file` 指向单篇文件
- 每本可改 `title`、`english_title`、`subtitle`、`description`、`status`、`tags`

**3. 章节**：在 `chapters/` 里放 `01.md`、`02.md`...
```text
第一章 你的章节标题

这是第一段正文。
这是第二段正文。
```
第一行是标题，下面是正文（按行分段）。可选在标题下方写 `日期：2026-11-08`。字数、目录、翻页、站点地图都会自动更新。

**4. 配色**：`style.css` 第 2 行的 `:root` 集中定义了所有颜色：
- `--bg`：暖白背景
- `--surface`：浅绿表面
- `--ink`：正文深墨绿
- `--muted`：次要灰绿
- `--line`：淡绿描边
- `--accent`：低饱和绿（链接、按钮、书封）

书封的绿色渐变在 `.book-cover` 和 `.cover-light` 规则里（搜索 `#6d9175`）。阅读器三种主题（白底/暖纸/夜间）在文件末尾 `[data-reader-theme=...]` 处。改完重新 `python3 build.py` 即可。

**5. 部署到 GitHub Pages**
1. 在 GitHub 新建一个仓库（建议用你的用户名），把本项目文件推到 `main` 分支。
2. 仓库 Settings → Pages → Source 选 **GitHub Actions**。
3. 若仓库不是网站根目录（子路径），把 `content/site.json` 的 `origin` 填成完整网址，例如 `https://用户名.github.io/仓库名`；Actions 里会自动注入正确地址，一般不用填。
4. 把 `build.py` 里 `REPOSITORY` 默认值 `your-username/your-repo` 改成你的 `用户名/仓库名`（用于生成"章节管理"里的 GitHub 编辑链接）。
5. 推送后到 Actions 等待绿色勾号，再访问 Pages 网址。以后每次提交到 main 都会自动重新生成发布。

## 功能

- 首页大标题（Orbitron 科幻字体）+ CSS 锥形渐变绘制的书封，无需图片素材
- 作品目录、章节搜索与正倒序切换
- 阅读器：字号加减、宋体/黑体切换、白底/暖纸/夜间三主题、收藏、阅读进度记忆、复制链接、返回顶部
- 阅读进度与收藏只存在读者自己的浏览器（localStorage），不需要登录和数据库
- 完整 SEO：JSON-LD 结构化数据、sitemap、robots、canonical、og 标签
- "章节管理"页可跳到 GitHub 网页编辑器直接改章节，不装任何本地环境
