本仓库存储[谭长德网志](https://tanchangde.com/)源文件。网站基于 [Quarto](https://quarto.org/docs/websites/) 构建，通过 GitHub Actions 渲染后发布到 `gh-pages` 分支。

## 目录与关键配置

根目录主要保留站点入口与发布必需文件：

- Quarto 配置与页面入口：`_quarto.yml`、`index.qmd`、`about.qmd`、`subscribe.qmd`
- 站点级样式与静态资源：`custom.scss`、`favicon.png`、`fonts/`
- 本地化与参考文献：`_language-zh.yml`、`chinese-gb7714-2005-numeric.csl`
- 发布配置与校验文件：`CNAME`（自定义域名）、`d38c7dd7d9bc1f5ecaec28c68956ff21.txt`（站点校验；二者均列入 `_quarto.yml` 的 `project.resources`，渲染时复制到站点）
- 栏目页：`columns/`；文章：`posts/<日期>-<英文短名>/index.qmd`，图片等资源放在对应文章目录

关键配置见 `_quarto.yml`：

- `project.type: website`，`website.site-url: https://tanchangde.com/`
- `freeze: auto`：站点整体渲染时，仅源码发生变化的计算文档重新执行，结果写入 `_freeze/`
- `execute.cache: true`：knitr 分块缓存，保留在本机，不提交
- `preview.browser: true`、`preview.watch-inputs: true`：本地预览自动打开浏览器并监听源文件

`index.qmd` 是文章列表，按 `date desc` 排序并生成 RSS（`feed: type: partial`）。新建文章目录（含 `index.qmd`）后会被自动收录。

## 撰写新文章

1. 新建 `posts/YYYY-MM-DD-slug/index.qmd`，按 Quarto 博客约定填写 front matter：

   ```yaml
   ---
   title: "文章标题"
   description: "一句话摘要"
   author:
     - 谭长德
   date: 2026-12-02
   date-modified: last-modified
   categories: ["投研笔记"]
   image: "cover.jpg"   # 可选，放在同目录
   ---
   ```

   - `date` 决定文章列表与 RSS 的顺序；`date-modified: last-modified` 用于显示页面上的“最后修改日期”，不影响排序。
   - 未写完可加 `draft: true`：预览时可见，正式渲染时页面为空白，且不会出现在列表、导航、站点地图和搜索中；发布前删除该字段。
   - 多位作者用 YAML 列表填写 `author`。
   - 注意：GitHub Actions 是全新检出，文件修改时间会变成构建时间，`last-modified` 在线上通常显示为发布当天。若需保留真实修改日期，请写固定值（如 `date-modified: 2026-12-02`）。

2. 本地预览（在仓库根目录执行）：

   ```bash
   quarto preview
   ```

   Quarto 官网说明：网站预览默认复用最近一次的执行结果以加快启动。若修改了 R/Python 代码块或输入数据，需先单独渲染该文章——单文件渲染总会执行代码——预览才会反映新结果：

   ```bash
   quarto render posts/2026-12-01-qqq-tqqq-drawdown-backtest/index.qmd
   ```

3. 提交前检查：

   - 含代码块的文章：上一步 `quarto render <文件>` 会更新该文章的 `_freeze/posts/<文章>/`（含 `index/execute-results/html.json` 与 `figure-html/` 图表），以及 `posts/<文章>/index_files/` 中的渲染文件；需与 `.qmd` 一并提交。
   - 纯文字文章：也建议本地 `quarto render <文件>`，检查文章页与列表页输出。
   - 若改动的是输入数据而非 `.qmd`：按 Quarto 官方建议，删除项目根目录的 `_freeze` 后整体 `quarto render` 刷新全部冻结结果；若只有该文章使用这份数据，也可只删除 `_freeze/posts/<文章>/` 后重新渲染该文件。
   - `_site/` 是最终 HTML，已被 `.gitignore` 忽略，不要提交；`*_cache/` 同样不提交。

## 发布

本站发布链路（`.github/workflows/publish.yml`）：

```text
本地 commit + push origin master
  → GitHub Actions（push 到 master 或手动 workflow_dispatch）
  → quarto-dev/quarto-actions/setup@v2 + publish@v2（target: gh-pages，permissions: contents: write）
  → 渲染整站并推送到 gh-pages 分支 → tanchangde.com
```

1. 提交源码与变化的冻结结果：

   ```bash
   # 提交文章目录（含 index.qmd、图片、index_files 等）
   git add posts/<...>/
   # 含代码块的文章再提交冻结结果
   git add _freeze/posts/<...>/
   git commit -m "docs: 新增或更新文章"
   ```

2. 推送到 `master`（本站分支不是 `main`）：

   ```bash
   git push origin master
   ```

3. 在 Actions 确认 `Quarto Publish` 成功：<https://github.com/tanchangde/tanchangde.github.io/actions> ，再访问 <https://tanchangde.com/> 或对应文章 URL 验收。`gh-pages` 分支是发布产物，不要直接编辑。

## 修改已发布文章

- 流程同上：改 `.qmd` → 本地 `quarto render <文件>` → 提交 `.qmd`、变化的 `_freeze` 与 `index_files`（如有）→ push `master`。
- 若文章维护 `ChangeLog` / `变更日志` 小节，在文末补一条日期与说明，随源码一起提交。
- `date` 不变，文章顺序不会变；`date-modified` 的显示受构建环境影响，见“撰写新文章”中的说明。

## 为什么 `_freeze/` 要提交

- `freeze: auto` 下，站点整体渲染（CI 就是整体渲染）只在源码 hash 变化时重新执行计算；未变化的文章直接读取 `_freeze`。
- **本仓库的 workflow 只安装 Quarto，没有安装 R**。含 R 代码的文章必须依赖已提交的 `_freeze`；若源码变化而冻结结果未同步，CI 会尝试执行 R 代码并失败。
- `_freeze` 保存引擎输出的 markdown（含 frontmatter）、图表等。Quarto 官方建议将其纳入版本控制，这样他人在本地渲染时无需复现原始计算环境。
- 因此改作者、摘要等 frontmatter 也会让冻结结果失效，需要本地单文件 render 后提交更新后的 `_freeze`。
- `execute.cache: true` 产生的 `*_cache/` 只是本机 knitr 缓存，不进入版本控制，CI 不依赖它。

参考文档：

- 博客与文章元数据：<https://quarto.org/docs/websites/website-blog.html>
- 执行管理与 freeze：<https://quarto.org/docs/projects/code-execution.html#freeze>
- GitHub Pages 发布：<https://quarto.org/docs/publishing/github-pages.html>
- `quarto preview`：<https://quarto.org/docs/cli/preview.html>
- 日期关键字：<https://quarto.org/docs/reference/dates>
