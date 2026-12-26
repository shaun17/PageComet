<p align="center">
  <img src="public/pagecomet-icon.png" alt="PageComet 图标" width="148">
</p>

<h1 align="center">PageComet</h1>

<p align="center"><strong>在 Notion 里写，发布成自己的静态网站。</strong></p>

<p align="center">
  开源个人网站模板：Notion 存内容，Astro 在构建时生成静态页面，<br>
  再上传到 Cloudflare Pages。访客打开网站时不经过 Notion。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22.13%2B-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 22.13+">
  <img src="https://img.shields.io/badge/Astro-7-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro 7">
  <a href="https://github.com/shaun17/PageComet/actions/workflows/fixture-ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/shaun17/PageComet/fixture-ci.yml?branch=main&style=flat-square&label=tests" alt="测试状态"></a>
  <img src="https://img.shields.io/badge/license-MIT-34C759?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <a href="https://wenren.cc">线上示例</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#配置参考">配置参考</a> ·
  <a href="#部署">部署</a> ·
  <a href="#开发">开发</a>
</p>

## PageComet 是什么？

PageComet 是一个个人网站模板。文章写在 Notion 数据库里，随手记的短内容用 Notion 表单提交；运行一条命令，它会读取这些内容，把图片下载到本地，生成一套静态网页并上传到 Cloudflare Pages。

网站分四栏：职业经历、个人作品、文稿、流水账。前三栏是有独立页面的文章，流水账是集中在一页、按时间排列的短内容。

<p align="center">
  <img src="docs/images/home.png" alt="PageComet 示例站首页" width="720">
</p>

上图是仓库自带的示例内容。[wenren.cc](https://wenren.cc) 是用它搭建并加了个人功能的真实网站。

## 功能

- **用 Notion 写作**：支持标题、列表、代码、表格、分栏、图片、视频、音频等常用块，完整列表见[支持的内容](#支持的内容)。
- **表单发流水账**：在 Notion 表单里填一句话、传几张图就是一条，不用写标题、摘要或 Slug。长文字自动折叠，图片和视频始终可见。
- **媒体存到自己的站点**：Notion 的图片链接会过期，构建时会把上传到 Notion 的媒体下载下来，随网站一起发布。下载过的文件有缓存，下次构建直接复用。
- **站内链接自动改写**：文章之间的 Notion 页面链接会变成站内地址。
- **外链摘要**：构建时读取正文外链的标题和简介。抓取失败时保留普通链接。
- **Mermaid 图表**：代码块语言选 Mermaid，构建时直接画成 SVG。
- **发布前检查**：字段不对、内容缺失或产物里出现密钥时，构建会停下来，线上网站保持原样。
- **搜索与分享信息**：自动生成 sitemap、robots.txt、规范地址、分享卡片和结构化数据。
- **浅色与深色**：跟随系统外观切换。

## 安装

需要 Git 和 Node.js 22.13 或更高版本。预览示例站不需要 Notion 或 Cloudflare 账号：

```sh
git clone https://github.com/shaun17/PageComet.git
cd PageComet
npm ci
npm run dev:fixture
```

打开终端里显示的地址，就能看到上图的示例站。使用 nvm 时，可以先运行 `nvm install`，它会按 `.nvmrc` 安装对应版本。

### 交给 Agent

也可以把安装、配置和发布交给能操作终端的 Coding Agent。把下面这段话发给它：

```text
请按照 https://github.com/shaun17/PageComet 的 README 和 docs/agent-deploy.md，在我的环境中完成 PageComet 的安装、配置、测试与 Cloudflare Pages 发布。不要把任何密钥或个人配置提交到 Git；需要 Notion、Cloudflare 登录或个人资料时，只向我索取当前步骤必需的信息。完成后验证正式地址，并汇报测试、构建、部署和线上检查结果。
```

Agent 只在 Notion、Cloudflare 授权和个人资料处需要你参与。它的执行步骤和完成标准写在 [`docs/agent-deploy.md`](docs/agent-deploy.md)。

## 快速开始

从示例站到自己的网站，需要一个 Notion 工作区和一个 Cloudflare 账号。

1. 复制两份配置文件，它们都不会被 Git 提交：

   ```sh
   cp site.config.example.mjs site.config.mjs
   cp .env.example .env && chmod 600 .env
   ```

2. 在 `site.config.mjs` 里填写名字、简介、联系方式和网址，见[创建本机站点配置](#创建本机站点配置)。
3. 在 Notion 建好文章和流水账两个数据库，再建一个只读 Integration，见[准备两个 Notion 内容源](#准备两个-notion-内容源)。
4. 把 Integration 密钥、两个 Data Source ID 和 Cloudflare 项目名填进 `.env`，见[环境变量](#环境变量)。
5. 在本地查看真实内容：

   ```sh
   npm run validate:site-config
   npm run dev
   ```

6. 登录 Cloudflare，创建项目并发布：

   ```sh
   npm run cloudflare:login
   npm run pages:create    # 只在第一次运行
   npm run deploy
   ```

## 日常更新

内容改完后运行 `npm run deploy`，网站才会更新。

| 想做的事 | 在哪里操作 |
|---|---|
| 发布文章 | 在文章数据库新建页面，填好字段和正文，把 `状态` 改为 `已发布` |
| 下线文章 | 把 `状态` 改为 `草稿` 或 `归档` |
| 调整文章顺序 | 勾选 `置顶`，或填写 `排序` |
| 发一条流水账 | 填写 Notion 表单 |
| 撤下一条流水账 | 勾选 `隐藏` |
| 修改简介、联系方式、栏目名称 | 编辑 `site.config.mjs` |
| 更换图标 | 替换 `public/favicon.svg` |

首页每栏显示前四条，其余在“更多”里。文章按 `置顶`、`排序`、`发布日期` 的先后排列；流水账始终按日期倒序。

## 配置参考

### 创建本机站点配置

`site.config.mjs` 存放会公开显示的信息，格式以 [`site.config.example.mjs`](site.config.example.mjs) 为准。启动时会逐项检查，写错会指出具体字段。

| 键 | 说明 |
|---|---|
| `locale` | 页面语言标记，例如 `zh-CN`。不会翻译界面文字。 |
| `timeZone` | IANA 时区，例如 `Asia/Shanghai`，决定流水账显示哪一天。 |
| `origin` | 正式网址，必须是 HTTPS 且不带路径。没有域名时填 `https://<项目名>.pages.dev`。 |
| `brand` | 名字、浏览器标题、分享标题、页首小字和默认描述。 |
| `home` | 首页大标题、标题里的链接指向哪一栏、个人简介。 |
| `contacts` | 联系方式。`external` 为 `true` 时在新标签页打开，且只能是网页地址。 |
| `categories` | 四栏的名称、编号、说明，以及对应的 Notion 分类选项。 |
| `designCredit` | 页脚的设计致谢。 |
| `features.linkPreviews` | 是否抓取正文外链的标题和简介。 |
| `content.legacyPageAliases` | 迁移过 Notion 页面时使用：`旧页面 ID → 新页面 ID`，让旧链接指向新文章。没有就留 `{}`。 |

四栏的 `key` 固定为 `career`、`works`、`writing`、`journal`，不能增减或改名；`label` 等显示文字可以随意改。前三栏的 `notionOption` 要和文章数据库里 `分类` 的选项一致。

### 准备两个 Notion 内容源

文章和流水账各用一个数据库。字段名和类型必须与下表完全一致，多出来的字段不影响使用。

#### 文章数据库

| 字段 | Notion 类型 | 必填 | 规则 |
|---|---|---|---|
| `标题` | Title | 是 | 最多 100 个字符 |
| `Slug` | Text | 是 | 网址的最后一段：小写字母、数字和中划线，最多 80 个字符，全站不能重复 |
| `分类` | Select | 是 | 选项与 `career`、`works`、`writing` 的 `notionOption` 一致 |
| `状态` | Select | 是 | 必须有 `草稿`、`已发布`、`归档` 三个选项，只发布 `已发布` |
| `摘要` | Text | 是 | 最多 200 个字符 |
| `发布日期` | Date | 是 | 用于显示和排序 |
| `排序` | Number | 否 | 0–9999 的整数，越小越靠前；留空按 1000 处理 |
| `置顶` | Checkbox | 否 | 排在最前 |
| `外部链接` | URL | 否 | `http` 或 `https` 地址 |
| `GitHub 仓库` | URL | 否 | 仓库首页，例如 `https://github.com/owner/repository` |
| `标签` | Multi-select | 否 | 只能用于文稿，其他分类填写会让构建失败 |
| `封面` | Files & media | 否 | 留空时使用 Notion 页面封面 |

正文直接写在页面里，已发布的文章不能没有正文。

#### 流水账数据库

| 字段 | Notion 类型 | 谁来填 | 规则 |
|---|---|---|---|
| `内容` | Title | 必填 | 显示为普通文字，不是标题 |
| `补充内容` | Text | 可选 | 换行会分成多段 |
| `素材` | Files & media | 可选 | 图片、视频或音频，按上传顺序显示 |
| `嵌入链接` | URL | 可选 | HTTPS 地址；YouTube、Vimeo、Loom 显示播放器，其他显示链接 |
| `发布时间` | Date | 可选 | 补发旧内容时指定日期 |
| `创建时间` | Created time | 自动 | `发布时间` 为空时使用 |
| `隐藏` | Checkbox | 可选 | 勾选后不出现在网站上 |

网站只读取这些字段，不读取流水账页面的正文。

#### 私有 Form

在流水账数据库里新增一个 Form 视图，按顺序放入 `内容`（必填）、`补充内容`、`素材`、`嵌入链接`。其余字段不用放进表单，需要改日期或隐藏时在表格视图里操作。

只给自己用的话，保持私有 Form，不要开启匿名提交。创建方法见 [Notion 表单指南](https://www.notion.com/help/guides/use-forms-to-collect-organize-and-act-on-responses-in-notion)。

#### 只读 Integration

1. 在 Notion 创建 Internal Integration，只给读取内容的权限。
2. 打开两个数据库，分别从右上角菜单用 `Add connections` 连接它。
3. 在两个数据库的 `Manage data sources` 里各复制一个 Data Source ID。

Data Source ID 不是浏览器地址里的 Database ID，两者的区别见 [Notion 文档](https://developers.notion.com/guides/data-apis/working-with-databases)。查询返回 404 时，通常是数据库还没有连接 Integration。

### 环境变量

`.env` 存放密钥和账号信息：

| 变量 | 必填 | 说明 |
|---|---|---|
| `NOTION_TOKEN` | 是 | Integration 密钥，以 `ntn_` 或 `secret_` 开头 |
| `NOTION_DATA_SOURCE_ID` | 是 | 文章数据库的 Data Source ID |
| `NOTION_JOURNAL_DATA_SOURCE_ID` | 是 | 流水账数据库的 Data Source ID |
| `ALLOW_EMPTY_SITE` | 否 | 默认 `false`：一篇已发布文章都没有时停止构建，避免权限出错把网站清空 |
| `CLOUDFLARE_PAGES_PROJECT` | 发布时 | Pages 项目名：小写字母、数字和中划线，最多 58 个字符 |
| `CLOUDFLARE_API_TOKEN` | 否 | 无法用浏览器登录时填写，例如 CI |
| `CLOUDFLARE_ACCOUNT_ID` | 否 | 与 API Token 一起填写 |

## 支持的内容

| 内容 | 文章 | 流水账 |
|---|---|---|
| 段落、文字样式、链接 | ✓ | ✓ |
| 四级标题、列表、待办、折叠、引用、标注、代码、表格、分栏、分隔线、同步块 | ✓ | — |
| Mermaid 图表 ¹ | ✓ | — |
| 图片：AVIF、GIF、JPEG、PNG、WebP，单个最大 10 MiB | ✓ | ✓ |
| 视频：MP4、WebM，单个最大 25 MiB | ✓ | 仅 MP4 ² |
| 音频：AAC、FLAC、M4A、MP3、Ogg、WAV、WebM，单个最大 25 MiB | ✓ | 除 WebM ² |
| YouTube、Vimeo、Loom 播放器 | ✓ | ✓ |
| 书签和外链摘要 | ✓ | ✓ ³ |
| 公式 | 显示源码 | — |
| 文件、PDF、子页面、子数据库、目录、面包屑 | 构建失败 | — |

¹ 支持流程图、状态图、时序图、类图和 ER 图，其他类型显示源码。<br>
² 只看文件名无法判断 WebM 是视频还是音频，所以流水账遇到它会停止构建。<br>
³ 流水账没有书签块；文字里的外链同样会生成摘要。

遇到不支持的块时，构建会停下来并指出是哪篇文章、哪种块，不会悄悄丢掉内容。

## 部署

`npm run deploy` 依次执行四步，任何一步失败都不会上传：

1. 用示例内容跑完整测试。
2. 从 Notion 读取真实内容，生成 `dist/`。
3. 检查 `dist/`：有没有密钥、Notion 临时链接、远程图片、缺失或损坏的媒体、超过 25 MiB 的文件。
4. 用 Wrangler 上传到 Cloudflare Pages。

在 macOS 上也可以双击 [`deploy.command`](deploy.command)，它会先检查 Node.js 版本和配置，缺依赖时自动安装，没有登录 Cloudflare 时打开授权页面。

**自定义域名**：首次发布后，在 Cloudflare Pages 项目里添加域名并按提示配置 DNS，再把 `site.config.mjs` 的 `origin` 改成它并重新发布。

**在 CI 里发布**：仓库自带的 GitHub Actions 只跑测试，不会发布。自己搭建时，需要在运行前生成 `site.config.mjs`，并用 Secret 提供上面的环境变量，包括 Cloudflare 的 API Token 和账户 ID。

## 凭据与联网

| 凭据 | 用途 | 发布时传给 |
|---|---|---|
| Notion 密钥与 Data Source ID | 构建时读取内容 | 构建步骤，不传给 Wrangler |
| Cloudflare API Token 与账户 ID | 上传网站 | Wrangler，不传给构建步骤 |

上传前，`npm run deploy` 会在产物里查找这些凭据的真实值，以及它们的 URL、Base64、十六进制等编码形式。单独运行 `npm run verify:dist` 时没有真实值可比对，只检查密钥格式和临时链接。

构建时会访问 Notion、正文引用的图片和网页，并通过 Cloudflare 的公共 DNS 确认这些地址不在内网。把 `features.linkPreviews` 设为 `false` 可以不抓取外链网页。

访客打开网站时，页面、字体、图片和 Notion 上传的媒体都来自你自己的域名。只有嵌入的 YouTube、Vimeo、Loom 播放器和外链音视频会连接第三方。

## 开发

### 命令

| 命令 | 用途 | 需要个人配置 |
|---|---|---|
| `npm run dev:fixture` | 用示例内容启动开发服务器 | 否 |
| `npm run build:fixture` | 用示例内容生成网站 | 否 |
| `npm run check` | Astro 与 TypeScript 类型检查 | 否 |
| `npm test` | 仓库检查、类型检查、示例构建、全部测试和产物检查 | 否 |
| `npm run dev` | 用 Notion 内容启动开发服务器 | 是 |
| `npm run validate:site-config` | 检查 `site.config.mjs` | 是 |
| `npm run build` | 用 Notion 内容生成 `dist/` | 是 |
| `npm run verify:dist` | 检查 `dist/` | 先构建 |
| `npm run preview` | 本地预览 `dist/` | 先构建 |
| `npm run pages:dev` | 构建后用 Wrangler 在本地模拟 Pages | 是 |
| `npm run cloudflare:login` | 用浏览器登录 Cloudflare | Cloudflare 账号 |
| `npm run pages:create` | 按 `.env` 里的名字创建 Pages 项目 | 是 |
| `npm run deploy` | 测试、构建、检查并发布 | 是 |

### 目录结构

```text
src/config/        站点配置的校验与读取
src/lib/notion/    Notion 接口、字段校验、正文解析、媒体下载
src/lib/network/   只允许访问公网的请求层
src/content/       内容整理、站内链接、外链摘要、Mermaid 与示例内容
src/components/    页面组件和 Notion 块组件
src/pages/         首页、栏目、文章、流水账、404、sitemap、robots
scripts/           发布、产物检查、仓库检查等脚本
tests/             单元测试和页面验收测试
```

### 参与贡献

从最新的 `main` 创建 `contrib/<功能名>` 分支，只提交不依赖个人内容的通用改动，`npm test` 通过后提交 PR。完整约定见 [`AGENTS.md`](AGENTS.md)。

## 从旧版升级

早期版本把流水账放在文章数据库里，现在需要迁出来，否则构建会停止：

1. 按上面的说明建好流水账数据库和表单。
2. 把旧流水账的正文搬到字段里：文字放 `内容` 和 `补充内容`，图片、视频、音频放 `素材`，视频网址放 `嵌入链接`，原日期放 `发布时间`。
3. 把文章数据库里的旧流水账移走，或取消 `已发布`。
4. 在 `site.config.mjs` 里补上 `timeZone`，在 `.env` 里补上 `NOTION_JOURNAL_DATA_SOURCE_ID`。
5. 运行 `npm run build` 和 `npm run preview`，核对条目后再发布。

## 当前限制

- 不会自动同步。在 Notion 改完内容，要重新发布才会生效。
- 栏目固定为四个，不能增减。
- 界面固定文字（如“更多”）是中文，修改 `locale` 不会翻译。
- 流水账没有单条页面，首页的条目会跳到流水账页的对应位置。
- 公式只显示源码，不会排版。
- 外链视频和音频不会下载，源地址失效后就无法播放。
- 没有现成的 Notion 模板可以复制，两个数据库需要按字段表手动创建。
- 使用 Cloudflare Pages 的 [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)，这类项目不能再改成由 Cloudflare 监听 Git 推送；需要时要另建项目。

## 致谢

- 设计灵感来自 [Ryo Lu](https://ryo.lu/)。
- 字体使用 [Geist 与 Geist Mono](https://github.com/vercel/geist-font)，遵循 [SIL Open Font License 1.1](public/fonts/OFL.txt)。

## 许可证

代码使用 [MIT](LICENSE) 许可证，第三方说明见 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)。
