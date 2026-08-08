# Gridea Pro Theme Indigo

Material Design 风格的 [Gridea Pro](https://www.gridea.pro/) 博客主题，基于 [hexo-theme-indigo](https://github.com/yscoder/hexo-theme-indigo) 迁移，使用 EJS 模板引擎。

本主题尽量保留原版 Indigo 的页面结构、排版、配色、波纹交互、瀑布流列表、分享、搜索、打赏和文章阅读体验，并按照 Gridea Pro 的模板变量、菜单、评论、搜索索引与静态资源规范完成适配。

## Feature

1. 面向现代桌面和移动浏览器的响应式 Material Design 界面。
2. 使用原生 JavaScript 实现主要交互，不依赖 jQuery。
3. 内置 Roboto 字体、FontAwesome 4.6.3 图标与主题样式，无需额外编译 Less。
4. 保留 [Waves](https://github.com/fians/Waves) 波纹交互效果。
5. 支持首页文章摘要、分类、标签和数字分页。
6. 支持归档、分类详情、标签详情和标签汇总瀑布流页面。
7. 支持文章目录、图片灯箱、最后更新时间、版权声明、打赏和上下篇导航。
8. 支持微博、微信、QQ、Facebook、Twitter 等分享方式。
9. 通过 Gridea Pro 自动生成的 `/api/search.json` 实现静态站内搜索。
10. 支持 Valine、Waline、Twikoo、Gitalk、Giscus、Disqus 和 Cusdis 评论。
11. 支持 KaTeX 公式输出，并可按需启用 MathJax 处理未预渲染的公式源码。
12. 支持 Busuanzi 访问统计、动态标题、ICP 备案和自定义 JavaScript。
13. 提供首页、文章、归档、分类、标签、关于和 404 页面。

## Useage

### 安装

1. 下载或复制整个主题目录，放入 Gridea Pro 用户主题目录（Windows 默认通常为 `C:\Users\<用户名>\Documents\Gridea Pro\themes\indigo\`）。
2. 在站点主题设置中选择 `indigo`。
3. 根据需要填写主题配置、导航菜单和评论设置。
4. 重新预览或生成站点。

> 主题提供丰富的自定义配置，使用时可根据自己的喜好自由搭配，也可以全部保持默认值直接使用。

### 页面与菜单

主题支持以下页面模板：

| 页面 | 模板 | 说明 |
| --- | --- | --- |
| 首页 | `templates/index.ejs` | 文章列表、摘要和分页 |
| 文章 | `templates/post.ejs` | 正文、目录、打赏、分享和评论 |
| 归档 | `templates/archives.ejs` | 按年份分组的文章列表和分页 |
| 分类详情 | `templates/category.ejs` | 当前分类文章列表和分页 |
| 标签详情 | `templates/tag.ejs` | 当前标签的响应式瀑布流文章列表，显示日期、分类和标签链接，支持文章总数副标题、标签导航及数字分页 |
| 标签汇总 | `templates/tags.ejs` | 按非空标签分组的响应式瀑布流文章列表，支持标签总数副标题和标签导航 |
| 关于 | `templates/about.ejs` | 作者信息与关于内容 |
| 404 | `templates/404.ejs` | 未找到页面 |

导航菜单由 Gridea Pro 管理。主题会根据链接自动推断常见菜单图标，并使用最长路径匹配当前活动菜单。

标签汇总页和标签详情页默认显示标签导航条：汇总页高亮“全部”，详情页高亮当前标签，并自动过滤没有文章的标签。桌面端可通过省略号按钮展开或收起全部标签，移动端则使用可横向滚动的标签列表。标签汇总为空时显示“暂无标签”，标签详情没有文章时显示“该标签下暂无文章”。

### 主要配置

所有主题选项均在 Gridea Pro 的主题设置面板中配置。

#### 基础设置

| 配置 | 说明 |
| --- | --- |
| 站点名称、首页主标题、首页副标题 | 控制浏览器标题和首页头部文案 |
| 作者名、作者介绍、邮箱、关于文字 | 控制侧栏和关于页作者信息 |
| 头像、建站年份、ICP 备案号 | 控制作者图片与页脚信息 |

#### 样式与布局

| 配置 | 说明 |
| --- | --- |
| 背景图、侧栏背景 | 控制侧栏品牌区域背景 |
| 主色调 | 用于浏览器 `theme-color`；页面主体配色仍由主题 CSS 决定 |
| 隐藏侧栏 | 控制文章页和关于页的默认侧栏状态 |
| 归档与分类页副标题 | 分别控制归档、分类页面的统计副标题 |
| 标签汇总页副标题 | `showTagsSubtitle` 控制是否显示“N 个标签”，默认关闭 |
| 标签详情页副标题 | `showTagSubtitle` 控制是否显示该标签的“N 篇文章”总数，默认关闭 |
| 标签导航条 | `showTabsBar` 控制标签汇总页和详情页顶部的标签导航，默认开启；不影响分类详情页 |

#### 文章功能

| 配置 | 说明 |
| --- | --- |
| 阅读全文 | 自定义首页摘要后的链接文字 |
| 显示目录 | 根据正文标题自动生成文章目录 |
| 显示打赏、打赏标题、收款码 | 配置微信和支付宝打赏 |
| 显示版权、版权声明 | 控制文章版权区域 |
| 显示最后更新 | 使用文章更新时间，缺失时回退到发布时间 |
| 数学公式 | 按需加载 MathJax 处理未预渲染公式 |
| 启用灯箱 | 为正文图片提供查看与缩放交互 |

首页摘要优先使用文章显式摘要；没有显式摘要时回退正文并按固定 200 个普通文本字符截断。摘要会删除图片和普通 HTML，同时保留 Gridea Pro 已生成的完整 KaTeX HTML，避免重复或混合渲染公式。

#### 搜索、分享与统计

| 配置 | 说明 |
| --- | --- |
| 显示搜索、搜索提示词 | 通过 `/api/search.json` 搜索标题、标签和正文 |
| 显示分享 | 启用顶栏和文章页分享入口 |
| 动态标题 | 配置离开和返回页面时的标题文字 |
| 显示访问量 | 启用 Busuanzi 站点 UV、PV 和文章 PV |
| 页脚版权声明 | 支持包含链接的 HTML 内容 |

> 搜索必须通过 Web 服务器访问生成站点。直接双击本地 HTML 文件时，浏览器通常会阻止对 `/api/search.json` 的请求。

### 评论

评论平台通过 Gridea Pro 的全局评论设置配置，而不是主题自定义配置。当前支持：

- Valine：`appId`、`appKey`、`serverURLs`
- Waline：`serverURLs`
- Twikoo：`envId`
- Gitalk：`clientId`、`clientSecret`、`repo`、`owner`、`admin`
- Giscus：`repo`、`repoId`、`category`、`categoryId`
- Disqus：`shortname`
- Cusdis：`appId`、`host`

评论服务需要对应平台账号、应用配置及可访问的网络环境。

### 已知配置限制

以下选项目前虽然保留在 `config.json` 中，但尚未完整接入主题输出：

- `accentColor`：不会动态修改页面强调色。
- `gaCode`、`baiduTongji`：尚未注入统计脚本。
- `disqusShortname`：评论实际读取 Gridea Pro 全局评论设置。
- `customCSS`：尚未输出；`customJS` 已接入。

## 迁移

本主题由原版 Hexo 主题 `hexo-theme-indigo` 迁移为 Gridea Pro 主题。迁移过程中主要完成了以下适配：

- 将 Hexo EJS helper 和页面变量替换为 Gridea Pro 模板变量。
- 使用 Gridea Pro 菜单、分页、评论和 `/api/search.json` 数据。
- 使用浏览器端 JavaScript 生成文章目录。
- 将主题静态资源调整为 Gridea Pro 的 `/styles`、`/scripts` 和 `/media` 输出路径。
- 保留原版页面结构、主要类名、Material Design 样式和交互语义。

## 致谢

- 原主题：[hexo-theme-indigo](https://github.com/yscoder/hexo-theme-indigo)，作者 [yscoder](https://github.com/yscoder)
- 博客生成工具：[Gridea Pro](https://www.gridea.pro/)
- 波纹效果：[Waves](https://github.com/fians/Waves)
- 图标：[Font Awesome](https://fontawesome.com/)
- 数学公式：[KaTeX](https://katex.org/) 与 [MathJax](https://www.mathjax.org/)

## 许可证

本项目采用 [MIT License](https://opensource.org/licenses/MIT) 开源协议发布。

主题内置的 Font Awesome、Waves、Roboto 等第三方资源仍分别遵循各自许可证。原版 `hexo-theme-indigo` 采用 [The Unlicense](https://unlicense.org/)，将其代码贡献至公有领域。

主题设置中的页脚 CC BY-NC-SA 4.0 文案用于博客内容声明，不代表主题源代码许可证。

## 其他版本主题

- [hexo-theme-indigo](https://github.com/yscoder/hexo-theme-indigo)
- [vuepress-theme-indigo](https://github.com/yscoder/vuepress-theme-indigo)
