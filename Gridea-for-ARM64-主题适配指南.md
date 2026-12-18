[返回 Wiki 首页](https://github.com/Gridea-Community/gridea-arm64/wiki)

**适用版本：Gridea for ARM64 v0.1.9（Build 69）及更高版本**

本文面向 Gridea 第三方主题开发者、主题维护者及具有一定前端开发经验的用户，介绍如何为现有主题适配 Gridea for ARM64 提供的新功能

Gridea for ARM64 延续了原版 Gridea 的主题目录结构和 EJS 模板渲染方式。已有主题可以根据实际需求进行增量适配，无需重新开发整个主题

从 v0.1.9 开始，Gridea for ARM64 正式支持文章分类、独立分类页面、自定义 SEO 描述和 Sitemap 生成，同时提供四款 ARM64 增强版内置主题

本文中的代码示例基于 v0.1.9 正式版的渲染接口和内置主题实现

## 目录

- [适配范围](#适配范围)
- [主题目录结构](#主题目录结构)
- [模板变量说明](#模板变量说明)
- [文章分类](#文章分类)
- [分类索引页面](#分类索引页面)
- [分类详情页面](#分类详情页面)
- [分类图标](#分类图标)
- [自定义 SEO 描述](#自定义-seo-描述)
- [社交分享与页面元数据](#社交分享与页面元数据)
- [Sitemap 站点地图](#sitemap-站点地图)
- [Front Matter 兼容](#front-matter-兼容)
- [博客全文搜索与组合筛选](#博客全文搜索与组合筛选)
- [跟随系统深色模式](#跟随系统深色模式)
- [文章阅读统计](#文章阅读统计)
- [文章目录](#文章目录)
- [相邻文章导航](#相邻文章导航)
- [文章置顶标记](#文章置顶标记)
- [主题自定义配置](#主题自定义配置)
- [向下兼容](#向下兼容)
- [适配测试](#适配测试)
- [参考主题与源码](#参考主题与源码)

## 适配范围

Gridea for ARM64 的部分功能由客户端直接完成，部分功能需要主题读取相应的模板变量才能展示在网站前台

| 功能 | 是否需要修改主题 | 适配方式 |
| --- | --- | --- |
| 文章分类展示 | 需要 | 读取 `post.category` |
| 分类链接 | 需要 | 读取 `post.categoryLink` |
| 分类图标 | 需要 | 使用 `post.categoryIcon` |
| 分类索引页面 | 需要 | 增加 `categories.ejs` |
| 分类详情页面 | 需要 | 增加 `category.ejs` |
| 分类分页 | 需要 | 使用 `pagination` |
| 分类描述 | 需要 | 使用 `category.description` |
| 自定义 SEO 描述 | 部分需要 | 使用 `post.description` |
| 社交分享摘要 | 需要 | 修改页面元数据 |
| Sitemap 生成 | 无需 | 客户端自动生成 |
| 自定义 Front Matter 保留 | 无需 | 客户端自动处理 |
| 文章筛选与批量管理 | 无需 | 客户端自动处理 |
| Gridea Remote 编辑与发布 | 无需 | 与桌面客户端共用文章数据 |
| 博客全文搜索与组合筛选 | 可选 | 增加搜索模板及 JavaScript |
| 博客深色模式 | 可选 | 增加主题配置和 CSS |
| 阅读统计 | 可选 | 使用 `post.stats` |
| 文章目录 | 可选 | 使用 `post.toc` |
| 相邻文章导航 | 可选 | 使用 `post.prevPost` 和 `post.nextPost` |
| 文章置顶标记 | 可选 | 使用 `post.isTop` |

对于已经正常运行的第三方主题，建议优先适配**文章分类**、**分类页面**和**自定义 SEO 描述**，再根据主题设计选择其他功能

## 主题目录结构

Gridea 的主题通常保存在站点源文件夹的 `themes` 目录中

以下是一个支持 v0.1.9 新功能的主题目录结构示例

```text
themes/
└── your-theme/
    ├── config.json
    ├── assets/
    │   ├── styles/
    │   │   └── main.less
    │   └── media/
    │       └── gridea-search.js
    └── templates/
        ├── index.ejs
        ├── post.ejs
        ├── archives.ejs
        ├── tag.ejs
        ├── tags.ejs
        ├── category.ejs
        ├── categories.ejs
        └── includes/
            ├── head.ejs
            ├── header.ejs
            ├── sidebar.ejs
            ├── post-list.ejs
            ├── category-data.ejs
            ├── category-index.ejs
            ├── search.ejs
            └── footer.ejs
```

部分主题使用 `_blocks`、`partials` 或其他目录存放公共模板，请根据实际主题结构调整文件位置和引用路径

| 文件 | 主要用途 |
| --- | --- |
| `config.json` | 主题基本信息和自定义配置 |
| `index.ejs` | 首页 |
| `post.ejs` | 文章详情页 |
| `archives.ejs` | 文章归档页 |
| `tag.ejs` | 单个标签页 |
| `tags.ejs` | 全部标签页 |
| `category.ejs` | 分类详情页 |
| `categories.ejs` | 分类索引页 |
| `head.ejs` | 页面标题、SEO 信息和资源引用 |
| `post-list.ejs` | 文章列表 |
| `category-data.ejs` | 分类数据预处理，可选 |
| `category-index.ejs` | 分类索引展示组件，可选 |
| `search.ejs` | 搜索及筛选组件 |
| `main.less` | 主题样式 |
| `gridea-search.js` | 前台搜索脚本 |

其中 `category.ejs` 和 `categories.ejs` 是适配分类功能时需要重点关注的模板

> [!TIP]
> 开始修改前，请备份站点的 `themes` 和 `config` 目录。建议使用站点副本进行开发和测试，确认页面生成正常后再替换正式站点的主题

## 模板变量说明

### v0.1.9 新增及调整的变量

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `post.category` | String | 文章分类名称 |
| `post.categoryLink` | String | 文章所属分类的完整链接，存在时提供 |
| `post.categoryIcon` | String | 文章所属分类的图标名称 |
| `post.description` | String | 最终使用的文章描述，支持自定义 SEO |
| `post.hasCustomDescription` | Boolean | 当前文章是否正在使用有效的自定义 SEO 描述 |
| `site.categories` | String[] | 有效分类名称列表 |
| `site.categoryDetails` | Object[] | 包含链接、图标、描述和文章数量的分类列表 |
| `site.categoryIndexPath` | String | 分类索引页的实际输出目录 |
| `category` | Object | 当前分类详情页的分类对象 |
| `categoryPageUrl` | String | 当前分类详情页的完整地址，包含分页路径 |

其中 `post.description` 是原有变量，v0.1.9 扩展了它的生成规则

### 分类对象

在分类详情页和 `site.categoryDetails` 中，每个分类对象包含以下属性

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `category.name` | String | 分类名称 |
| `category.slug` | String | 分类 URL 标识 |
| `category.link` | String | 分类详情页完整链接 |
| `category.icon` | String | 分类图标名称 |
| `category.description` | String | 分类描述 |
| `category.count` | Number | 分类中公开展示的文章数量 |

一个分类对象的数据结构示例如下

```json
{
  "name": "使用教程",
  "slug": "tutorial",
  "link": "https://example.com/category/tutorial/",
  "icon": "ri-book-open-line",
  "description": "关于 Gridea 的使用方法与操作指南",
  "count": 12
}
```

### 常用文章变量

| 变量 | 说明 |
| --- | --- |
| `post.title` | 文章标题 |
| `post.link` | 文章完整链接 |
| `post.content` | 渲染后的文章正文 HTML |
| `post.abstract` | 渲染后的文章摘要 HTML |
| `post.description` | 文章描述 |
| `post.feature` | 文章特色图片地址 |
| `post.date` | 文章日期 |
| `post.dateFormat` | 格式化后的文章日期 |
| `post.category` | 文章分类名称 |
| `post.tags` | 文章标签数组 |
| `post.isTop` | 是否置顶 |
| `post.hideInList` | 是否在文章列表中隐藏 |
| `post.toc` | 文章目录 HTML |
| `post.stats` | 文章阅读统计 |
| `post.prevPost` | 上一篇文章 |
| `post.nextPost` | 下一篇文章 |

### 常用站点变量

| 变量 | 说明 |
| --- | --- |
| `site.posts` | 站点中已发布的文章 |
| `site.tags` | 站点标签 |
| `site.categories` | 分类名称列表 |
| `site.categoryDetails` | 完整分类对象列表 |
| `site.menus` | 站点菜单 |
| `site.customConfig` | 当前主题的自定义配置 |
| `themeConfig.siteName` | 站点名称 |
| `themeConfig.siteDescription` | 站点描述 |
| `themeConfig.domain` | 站点地址 |

> [!NOTE]
> 不同页面提供的模板变量有所不同。例如 `post` 主要用于文章详情页，`category` 和 `categoryPageUrl` 用于分类详情页
>
> `site.posts` 包含已经发布但设置为隐藏的文章。自行生成分类列表、搜索索引或文章推荐时，请过滤 `post.hideInList`

## 文章分类

**自 v0.1.9 起提供**

Gridea for ARM64 支持独立的文章分类管理。每篇文章可以设置一个分类，同时保留多个标签

用户可以在客户端中新建、重命名和删除分类，并设置分类 URL、图标和描述

例如，一篇文章可以具有以下属性

| 属性 | 内容 |
| --- | --- |
| 标题 | 如何部署 Gridea Remote |
| 分类 | 使用教程 |
| 标签 | Gridea、Docker、macOS |

### 分类 URL

用户可以在创建分类时自行指定 URL 标识。留空时，Gridea 会自动生成一个 10 位随机短地址

分类改名后会保留原来的 URL、图标和描述。分类仍被文章引用时，客户端会限制删除分类和修改 URL

主题开发者应直接使用客户端提供的分类链接，避免根据分类名称自行拼接地址

### 在文章详情页显示分类

修改 `templates/post.ejs`，在发布日期或标签附近加入以下代码

```ejs
<% if (post.category) { %>
  <span class="post-category">
    <% if (post.categoryIcon) { %>
      <i
        data-category-icon="<%= post.categoryIcon %>"
        aria-hidden="true"
      ></i>
    <% } %>

    <% if (post.categoryLink) { %>
      <a href="<%= post.categoryLink %>">
        <%= post.category %>
      </a>
    <% } else { %>
      <%= post.category %>
    <% } %>
  </span>
<% } %>
```

当主题提供分类详情模板时，有效分类可以获得对应的完整链接。缺少分类链接时，上述代码会直接显示分类名称

### 在文章列表中显示分类

在首页文章列表或公共文章列表模板中加入分类信息

```ejs
<% posts.forEach(function(post) { %>
  <article class="post-item">
    <h2>
      <a href="<%= post.link %>">
        <%= post.title %>
      </a>
    </h2>

    <div class="post-meta">
      <time><%= post.dateFormat %></time>

      <% if (post.category) { %>
        <span class="post-category">
          <% if (post.categoryLink) { %>
            <a href="<%= post.categoryLink %>">
              <%= post.category %>
            </a>
          <% } else { %>
            <%= post.category %>
          <% } %>
        </span>
      <% } %>
    </div>
  </article>
<% }); %>
```

如果主题已有文章循环，请直接将分类判断加入现有循环中

### 在侧边栏显示分类及数量

```ejs
<% if (
  Array.isArray(site.categoryDetails) &&
  site.categoryDetails.length
) { %>
  <section class="category-list">
    <h3>文章分类</h3>

    <ul>
      <% site.categoryDetails.forEach(function(category) { %>
        <li>
          <a href="<%= category.link %>">
            <% if (category.icon) { %>
              <i
                data-category-icon="<%= category.icon %>"
                aria-hidden="true"
              ></i>
            <% } %>

            <%= category.name %>

            <span class="category-count">
              <%= category.count %>
            </span>
          </a>
        </li>
      <% }); %>
    </ul>
  </section>
<% } %>
```

`site.categoryDetails` 由分类详情页生成逻辑提供，使用该变量时应同时适配分类详情模板

分类数量以公开展示的文章为准。草稿及隐藏文章不会出现在分类详情页中，但仍会影响客户端内分类的使用状态和锁定规则

## 分类索引页面

**自 v0.1.9 起提供**

分类索引页面用于展示站点中的全部有效分类，用户可以通过该页面进入不同的分类详情页

### 创建分类索引模板

在主题中创建以下文件

```text
templates/categories.ejs
```

基础模板示例如下

```ejs
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1"
    >

    <title>文章分类 | <%= themeConfig.siteName %></title>

    <link
      rel="stylesheet"
      href="<%= themeConfig.domain.replace(/\/+$/, '') %>/styles/main.css"
    >
  </head>

  <body>
    <main class="categories-page">
      <h1>文章分类</h1>

      <%
        const categories = Array.isArray(site.categoryDetails)
          ? site.categoryDetails
          : []
      %>

      <% if (categories.length) { %>
        <ul class="category-list">
          <% categories.forEach(function(category) { %>
            <li>
              <a href="<%= category.link %>">
                <% if (category.icon) { %>
                  <i
                    data-category-icon="<%= category.icon %>"
                    aria-hidden="true"
                  ></i>
                <% } %>

                <%= category.name %>
                <span><%= category.count %> 篇</span>
              </a>
            </li>
          <% }); %>
        </ul>
      <% } else { %>
        <p>暂无分类</p>
      <% } %>
    </main>
  </body>
</html>
```

实际适配时，可以复用主题已有的 Head、导航栏、侧边栏和页脚组件

### 添加分类导航入口

默认情况下，分类索引页面的地址为

```text
https://example.com/categories/
```

如果站点中已有页面占用了该路径，Gridea 会根据实际情况调整输出目录

建议使用 `site.categoryIndexPath` 获取实际路径

```ejs
<%
  const base = themeConfig.domain.replace(/\/+$/, '')
  const categoryIndexPath = site.categoryIndexPath || 'categories'
  const categoryIndexUrl = base + '/' + categoryIndexPath + '/'
%>

<% if (
  Array.isArray(site.categoryDetails) &&
  site.categoryDetails.length
) { %>
  <a href="<%= categoryIndexUrl %>">
    分类
  </a>
<% } %>
```

如果已有站点菜单中包含分类入口，请避免重复添加

### 显示未分类文章

未分类文章的 `post.category` 为空字符串

主题可以在分类索引中增加未分类分组

```ejs
<%
  const uncategorizedPosts = site.posts.filter(post =>
    !post.hideInList && !post.category
  )
%>

<% if (
  site.customConfig.showUncategorized &&
  uncategorizedPosts.length
) { %>
  <section class="uncategorized-posts">
    <h2>未分类</h2>

    <ul>
      <% uncategorizedPosts.forEach(function(post) { %>
        <li>
          <a href="<%= post.link %>">
            <%= post.title %>
          </a>
        </li>
      <% }); %>
    </ul>
  </section>
<% } %>
```

未分类分组由主题根据文章数据展示，可以通过主题自定义配置控制是否开启

## 分类详情页面

**自 v0.1.9 起提供**

Gridea 支持为每个有效分类生成独立的静态页面，并自动处理分类文章分页

### 模板路径

推荐使用以下路径

```text
templates/category.ejs
```

同时兼容以下目录结构

```text
templates/category/index.ejs
```

如果两个文件同时存在，客户端优先使用 `templates/category.ejs`

### 默认页面地址

假设站点域名为 `https://example.com`，分类 URL 为 `tutorial`，生成后的页面地址通常如下

```text
https://example.com/category/tutorial/
https://example.com/category/tutorial/page/2/
https://example.com/category/tutorial/page/3/
```

如果分类目录与现有站点路径冲突，客户端会调整实际输出路径

请优先使用 `category.link`、`categoryPageUrl` 和 `pagination` 中提供的地址

### 分类详情页变量

| 变量 | 说明 |
| --- | --- |
| `category.name` | 当前分类名称 |
| `category.slug` | 当前分类 URL 标识 |
| `category.icon` | 当前分类图标 |
| `category.description` | 当前分类描述 |
| `category.link` | 分类首页完整链接 |
| `category.count` | 分类文章总数 |
| `categoryPageUrl` | 当前分页完整链接 |
| `posts` | 当前分页中的文章 |
| `pagination.prev` | 上一页地址 |
| `pagination.next` | 下一页地址 |
| `site` | 站点数据 |
| `menus` | 站点菜单 |
| `themeConfig` | 主题基本配置 |

### 创建分类详情模板

以下示例提供分类名称、图标、描述、文章列表和分页导航

```ejs
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1"
    >

    <title>
      <%= category.name %> | <%= themeConfig.siteName %>
    </title>

    <meta
      name="description"
      content="<%= category.description || themeConfig.siteDescription || '' %>"
    >

    <link rel="canonical" href="<%= categoryPageUrl %>">

    <link
      rel="stylesheet"
      href="<%= themeConfig.domain.replace(/\/+$/, '') %>/styles/main.css"
    >
  </head>

  <body>
    <main class="category-page">
      <header class="category-header">
        <h1>
          <% if (category.icon) { %>
            <i
              data-category-icon="<%= category.icon %>"
              aria-hidden="true"
            ></i>
          <% } %>

          <%= category.name %>
        </h1>

        <span class="category-count">
          共 <%= category.count %> 篇文章
        </span>

        <% if (category.description) { %>
          <p class="category-description">
            <%= category.description %>
          </p>
        <% } %>
      </header>

      <section class="post-list">
        <% posts.forEach(function(post) { %>
          <article>
            <h2>
              <a href="<%= post.link %>">
                <%= post.title %>
              </a>
            </h2>

            <time><%= post.dateFormat %></time>

            <% if (post.abstract) { %>
              <div class="post-abstract">
                <%- post.abstract %>
              </div>
            <% } %>
          </article>
        <% }); %>
      </section>

      <% if (pagination.prev || pagination.next) { %>
        <nav class="pagination" aria-label="分类文章分页">
          <% if (pagination.prev) { %>
            <a rel="prev" href="<%= pagination.prev %>">
              上一页
            </a>
          <% } %>

          <% if (pagination.next) { %>
            <a rel="next" href="<%= pagination.next %>">
              下一页
            </a>
          <% } %>
        </nav>
      <% } %>
    </main>
  </body>
</html>
```

### 分类分页

分类详情页使用客户端配置的文章分页数量

客户端会自动完成以下操作

- 筛选当前分类中已发布且未隐藏的文章
- 根据分页数量生成对应页面
- 提供当前分页的文章列表
- 提供上一页与下一页链接
- 将生成的分类页面加入 Sitemap

主题直接遍历 `posts` 即可，无需再次对 `site.posts` 进行分页

### 分类描述

用户填写的分类描述可以通过 `category.description` 获取

建议仅在分类详情页的标题附近展示分类描述。分类描述为空时，隐藏对应区域

```ejs
<% if (category.description) { %>
  <p class="category-description">
    <%= category.description %>
  </p>
<% } %>
```

## 分类图标

**自 v0.1.9 起提供**

Gridea 内置 Remix Icon 分类图标选择功能，用户可以在客户端中搜索并选择分类图标

主题可以通过以下两个变量读取图标名称

| 变量 | 使用场景 |
| --- | --- |
| `post.categoryIcon` | 文章列表、文章详情页 |
| `category.icon` | 分类索引页、分类详情页 |

### 使用客户端生成的图标样式

```ejs
<% if (category.icon) { %>
  <i
    data-category-icon="<%= category.icon %>"
    aria-hidden="true"
  ></i>
<% } %>
```

Gridea 会在站点生成过程中，将实际使用的有效分类图标转换为对应的 CSS 样式，并添加到生成的主题样式中

主题通过 `data-category-icon` 属性即可使用这些图标，无需为分类图标额外引入完整的 Remix Icon 字体库

请确保页面正常加载生成后的 `styles/main.css`

### 提供默认分类图标

当用户未选择图标时，主题可以使用自己的默认图标

```ejs
<% if (category.icon) { %>
  <i
    data-category-icon="<%= category.icon %>"
    aria-hidden="true"
  ></i>
<% } else { %>
  <span class="default-category-icon" aria-hidden="true">
    📁
  </span>
<% } %>

<span><%= category.name %></span>
```

### 图标样式

客户端生成的分类图标使用当前文字颜色，主题可以通过 CSS 控制显示效果

```css
[data-category-icon] {
  color: inherit;
  font-style: normal;
}

.post-category {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 4px;
  background: rgba(128, 128, 128, 0.12);
  font-size: 0.85em;
}

.category-count {
  margin-left: 6px;
  opacity: 0.65;
}
```

## 自定义 SEO 描述

**自 v0.1.9 起提供**

文章作者可以在 Gridea 客户端中为单篇文章设置独立的 SEO 描述，用于搜索引擎摘要和社交分享等场景

### 描述生成规则

| 文章设置 | 使用的描述 |
| --- | --- |
| 开启自定义 SEO 并填写有效内容 | 自定义 SEO 描述 |
| 开启自定义 SEO 但内容为空 | 自动生成的文章描述 |
| 关闭自定义 SEO | 自动生成的文章描述 |
| 原版 Gridea 创建的旧文章 | 自动生成的文章描述 |

自动描述沿用原有逻辑，从去除 HTML 标签后的正文中截取前 120 个字符

关闭自定义 SEO 后，已经填写的描述仍会保留在文章数据中，方便以后重新启用

主题开发者可以直接读取 `post.description` 获取最终使用的文章描述

### 旧主题兼容机制

当文章启用了有效的自定义 SEO 描述时，Gridea 会检查生成后的文章页面，并对 `<head>` 中的标准 description 标签进行处理

- 替换已有的 `<meta name="description">`
- 缺少对应标签时自动补充
- 移除重复的标准 description 标签

具有正常 HTML `<head>` 结构的旧主题可以直接获得基础的自定义 SEO 描述支持

如果主题还需要将文章描述用于社交分享、站内展示或其他页面元数据，建议主动适配 `post.description`

### 修改公共 Head 模板

通常需要修改以下文件之一

```text
templates/includes/head.ejs
templates/_blocks/head.ejs
templates/post.ejs
```

建议根据当前页面类型选择对应的描述内容

| 页面 | 描述来源 |
| --- | --- |
| 文章详情页 | `post.description` |
| 分类详情页 | `category.description`，为空时使用站点描述 |
| 首页 | 主题自定义站点摘要或站点描述 |
| 标签及归档页 | 主题自定义站点摘要或站点描述 |

参考实现如下

```ejs
<%
  const article = typeof post !== 'undefined' ? post : null

  const section =
    typeof categoryPageUrl !== 'undefined' &&
    typeof category !== 'undefined'
      ? category
      : null

  const siteDescription =
    site.customConfig.metaDescription ||
    themeConfig.siteDescription ||
    ''

  const rawDescription = article
    ? article.description || ''
    : (section && section.description) || siteDescription

  const entities = {
    amp: '&',
    lt: '<',
    gt: '>',
    quot: '"',
    '#34': '"',
    '#39': "'",
    apos: "'"
  }

  const description = article
    ? rawDescription.replace(
        /&(amp|lt|gt|quot|#34|#39|apos);/g,
        (_, key) => entities[key]
      )
    : rawDescription
%>

<meta name="description" content="<%= description %>">
```

v0.1.9 渲染器会对自定义 SEO 描述预先进行 HTML 转义。以上代码参考 ARM64 增强版默认主题的处理方式，在输出前统一处理常见 HTML 实体，避免特殊字符重复转义

使用以上代码时，请替换主题原有的 description 标签

### 判断是否使用自定义描述

```ejs
<% if (post.hasCustomDescription) { %>
  <!-- 当前文章使用自定义 SEO 描述 -->
<% } %>
```

### SEO 描述与文章摘要

文章描述、文章摘要和文章正文具有不同的用途

| 使用场景 | 推荐变量 |
| --- | --- |
| 搜索引擎描述 | `post.description` |
| 社交分享描述 | `post.description` |
| 首页文章摘要 | `post.abstract` |
| 文章完整内容 | `post.content` |

建议保留主题原有的文章摘要展示逻辑，让作者能够分别控制搜索引擎描述和博客首页展示的内容

## 社交分享与页面元数据

v0.1.9 增强版默认主题完善了 Open Graph 元数据。第三方主题可以使用相同的文章和分类数据改善社交平台的链接分享效果

以下示例沿用上一节定义的 `article`、`section` 和 `description` 变量，以及主题传入的 `siteTitle`

### Open Graph

```ejs
<meta property="og:title" content="<%= siteTitle %>">
<meta property="og:description" content="<%= description %>">
<meta
  property="og:type"
  content="<%= article ? 'article' : 'website' %>"
>

<% if (article) { %>
  <meta property="og:url" content="<%= article.link %>">

  <% if (article.category) { %>
    <meta
      property="article:section"
      content="<%= article.category %>"
    >
  <% } %>

  <% if (themeConfig.showFeatureImage && article.feature) { %>
    <meta property="og:image" content="<%= article.feature %>">
  <% } %>
<% } else if (section) { %>
  <meta property="og:url" content="<%= categoryPageUrl %>">
<% } %>
```

### 规范链接

文章详情页可以使用文章完整链接，分类详情页可以使用当前分页地址

```ejs
<% if (article) { %>
  <link rel="canonical" href="<%= article.link %>">
<% } else if (section) { %>
  <link rel="canonical" href="<%= categoryPageUrl %>">
<% } %>
```

分类分页使用 `categoryPageUrl` 可以保留当前页面的实际分页地址

### 文章关键词

```ejs
<% if (article && article.tags && article.tags.length) { %>
  <meta
    name="keywords"
    content="<%= article.tags.map(tag => tag.name).join(', ') %>"
  >
<% } %>
```

### 隐藏文章的索引控制

对于设置为隐藏的文章，可以加入以下标签

```ejs
<% if (article && article.hideInList) { %>
  <meta name="robots" content="noindex">
<% } %>
```

`noindex` 可以向搜索引擎表达不希望收录该页面的意愿。隐藏文章仍然可以通过直接访问文章链接打开

### Atom 订阅

```ejs
<link
  rel="alternate"
  type="application/atom+xml"
  title="<%= themeConfig.siteName %>"
  href="<%= themeConfig.domain.replace(/\/+$/, '') %>/atom.xml"
>
```

### 分页导航

```ejs
<% if (typeof pagination !== 'undefined' && pagination) { %>
  <% if (pagination.prev) { %>
    <link rel="prev" href="<%= pagination.prev %>">
  <% } %>

  <% if (pagination.next) { %>
    <link rel="next" href="<%= pagination.next %>">
  <% } %>
<% } %>
```

## Sitemap 站点地图

**自 v0.1.9 起提供**

Gridea for ARM64 支持在生成站点时自动创建 XML 格式的 Sitemap

默认访问地址为

```text
https://example.com/sitemap.xml
```

客户端会根据实际生成的站点页面和正式站点地址构建站点地图，并将生成的分类索引、分类详情及分页纳入 Sitemap

### 主题适配要求

Sitemap 由客户端在站点生成阶段处理，主题无需额外创建专用的 Sitemap 模板

主题开发者需要注意以下事项

- 使用客户端提供的文章、标签及分类链接
- 避免在模板中硬编码分类目录和分页地址
- 确保站点正式地址配置正确
- 自定义页面生成后，检查对应的页面地址及收录情况

### 已有自定义 Sitemap

如果站点的 `static` 目录中已经存在以下文件

```text
static/sitemap.xml
```

Gridea 会优先保留已有文件

如果希望使用客户端自动生成的 Sitemap，请先备份并移除原有的自定义 Sitemap 文件，再重新生成站点

### 本地预览

本地预览时，页面链接可能使用本地预览服务器地址。Sitemap 使用站点配置中的正式地址构建

完成主题适配后，建议检查生成目录中的 `sitemap.xml`，确认页面地址和分类链接符合预期

## Front Matter 兼容

**自 v0.1.9 起提供**

Gridea for ARM64 在编辑和保存文章时支持保留客户端未识别的 Markdown Front Matter 字段，改善与第三方工具及自定义文章属性之间的兼容性

例如，一篇文章可以包含以下内容

```yaml
---
title: Gridea 使用教程
category: 使用教程
tags:
  - Gridea
  - macOS
seoEnabled: true
seoDescription: 本文介绍如何使用 Gridea 管理和发布个人博客
author: Benjamin
series: Gridea 入门教程
---
```

以下字段由 v0.1.9 客户端直接支持

| Front Matter 字段 | 类型 | 用途 |
| --- | --- | --- |
| `category` | String | 文章分类 |
| `seoEnabled` | Boolean | 是否启用自定义 SEO 描述 |
| `seoDescription` | String | 自定义 SEO 描述内容 |

`author`、`series` 等其他自定义字段可以在文章保存时得到保留

当前主题渲染器按照既定字段构建模板数据。自定义 Front Matter 字段的保留范围是文章源文件，主题应使用已经提供的模板变量读取文章信息

### 原版 Gridea 兼容副本

v0.1.9 支持通过「导出为原版 Gridea 格式」创建独立的站点副本

导出时，用户可以选择移除分类、自定义 SEO 等扩展字段

如果主题需要同时兼容原版 Gridea 和 Gridea for ARM64，请确保缺少这些字段时仍然可以正常生成文章和站点页面

## 博客全文搜索与组合筛选

**v0.1.9 增强版默认主题提供**

增强版默认主题支持访客在博客首页直接搜索文章，并组合使用多种筛选条件

- 文章标题
- 文章正文
- 文章标签
- 文章分类
- 仅显示置顶文章
- 无标签文章
- 未分类文章，可通过主题配置开启

搜索采用生成站点时构建索引、访客浏览器本地执行筛选的方式，无需部署额外的搜索服务

### 增加主题配置

在主题 `config.json` 的 `customConfig` 数组中加入

```json
{
  "name": "enableSearch",
  "label": "首页全文搜索（会增加首页大小）",
  "group": "文章",
  "value": false,
  "type": "switch"
}
```

### 搜索索引数据

搜索索引可以通过 `site.posts` 构建

```ejs
<%
  const entries = site.posts
    .filter(post => !post.hideInList)
    .map(post => ({
      title: post.title,
      link: post.link,
      category: post.category || '',
      pinned: Boolean(post.isTop),
      tags: post.tags.map(tag => ({
        name: tag.name,
        link: tag.link
      })),
      text: post.content
        .replace(/<(script|style)\b[^>]*>[\s\S]*?<\/\1>/gi, ' ')
        .replace(/<[^>]+>/g, ' ')
        .replace(/\s+/g, ' ')
    }))
%>

<template data-index><%= JSON.stringify(entries) %></template>
```

以上示例展示搜索索引的基本构建方式。实际使用时，应根据主题搜索脚本所需的数据结构进行调整

建议通过 `<template>` 保存经过转义的 JSON 数据，并在浏览器中读取

```javascript
const index = document.querySelector('template[data-index]')

if (index) {
  const entries = JSON.parse(index.content.textContent)
  console.log(entries.length)
}
```

### 使用增强版默认主题的搜索组件

如果希望复用完整的搜索与组合筛选功能，可以参考 Fly 主题中的以下文件

| 文件 | 用途 |
| --- | --- |
| [category-data.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/category-data.ejs) | 分类数据预处理 |
| [search.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/search.ejs) | 搜索框、筛选控件及索引生成 |
| [gridea-search.js](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/assets/media/gridea-search.js) | 搜索与组合筛选逻辑 |
| [main.less](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/assets/styles/main.less) | 搜索组件样式 |

复用完整组件时，请保留模板与 JavaScript 之间对应的类名、数据属性和索引字段

Fly 主题使用 `category-data.ejs` 在页面渲染时准备 `site.categoryView`，供分类导航和搜索组件共用。该变量由主题自行构建

在首页加载搜索组件之前，需要先完成对应的分类数据初始化

```ejs
<%- include('./includes/category-data') %>

<% if (site.customConfig.enableSearch) { %>
  <%- include('./includes/search') %>
<% } %>
```

在页面底部加载搜索脚本

```ejs
<% if (site.customConfig.enableSearch) { %>
  <script
    src="<%= themeConfig.domain.replace(/\/+$/, '') %>/media/gridea-search.js"
  ></script>
<% } %>
```

如果公共 Head 模板已经加载了 `category-data.ejs`，可以直接复用已经初始化的数据

> [!NOTE]
> 搜索索引包含公开文章的正文文本，会增加首页文件大小。文章数量较多的网站可以根据实际需要决定是否开启
>
> 生成搜索索引时，请过滤隐藏文章，避免将其内容写入公开搜索索引

## 跟随系统深色模式

**v0.1.9 增强版默认主题提供**

主题可以根据访客设备的系统外观设置自动切换浅色和深色配色

### 增加主题配置

```json
{
  "name": "systemDark",
  "label": "系统深色时使用深色配色",
  "group": "外观",
  "value": false,
  "type": "switch"
}
```

### 修改页面模板

在各页面的 `<html>` 元素中加入条件判断

```ejs
<html<% if (site.customConfig.systemDark) { %> class="gridea-auto"<% } %>>
```

如果主题原有的 `<html>` 元素已经包含其他样式类，请合并对应的类名

### 增加深色样式

在主题的 `assets/styles/main.less` 中加入以下样式，并根据主题配色调整

```css
@media (prefers-color-scheme: dark) {
  html.gridea-auto {
    color-scheme: dark;
  }

  html.gridea-auto body {
    background: #181818;
    color: #e5e5e5;
  }

  html.gridea-auto a {
    color: #8ab4f8;
  }

  html.gridea-auto pre,
  html.gridea-auto code {
    background: #252525;
    color: #e5e5e5;
  }

  html.gridea-auto blockquote {
    color: #b0b0b0;
    border-color: #555;
  }

  html.gridea-auto input,
  html.gridea-auto select {
    background: #252525;
    color: #e5e5e5;
    border-color: #555;
  }
}
```

建议同时检查以下页面元素

- 导航栏和侧边栏
- 文章标题及正文
- 文章卡片
- 分类索引和分类详情页
- 搜索框和筛选控件
- 代码块和语法高亮
- 表格及引用
- 评论区域
- 页脚

博客前台深色模式由主题控制，与 Gridea 客户端自身的外观设置相互独立

## 文章阅读统计

**v0.1.9 增强版默认主题改进**

Gridea 提供文章字数和预计阅读时间等统计数据，主题可以直接读取 `post.stats`

| 变量 | 说明 |
| --- | --- |
| `post.stats.words` | 文章字数统计 |
| `post.stats.minutes` | 预计阅读分钟数 |
| `post.stats.time` | 预计阅读时长，单位为毫秒 |
| `post.stats.text` | 格式化的阅读时间文本 |

### 增加主题配置

```json
{
  "name": "showReadingStats",
  "label": "显示字数和预计阅读时间",
  "group": "文章",
  "value": true,
  "type": "switch"
}
```

### 显示阅读统计

```ejs
<% if (
  post.stats &&
  site.customConfig.showReadingStats !== false
) { %>
  <span class="reading-stats">
    <%= post.stats.words %> 字
    ·
    约 <%= Math.max(1, post.stats.minutes) %> 分钟
  </span>
<% } %>
```

可以将阅读统计放在发布日期、分类和标签附近

## 文章目录

**v0.1.9 增强版默认主题改进**

Gridea 在渲染 Markdown 时会生成文章目录 HTML，主题可以通过 `post.toc` 直接使用

### 增加主题配置

```json
{
  "name": "openPostToc",
  "label": "显示文章目录",
  "group": "文章",
  "value": true,
  "type": "switch"
}
```

### 显示文章目录

```ejs
<% if (
  site.customConfig.openPostToc !== false &&
  post.toc &&
  post.toc.includes('<a ')
) { %>
  <details class="post-toc">
    <summary>文章目录</summary>
    <%- post.toc %>
  </details>
<% } %>
```

上述示例使用 HTML 原生的 `details` 和 `summary` 元素实现折叠目录

如果文章未生成有效的目录链接，目录区域会自动隐藏

### 目录样式示例

```css
.post-toc {
  margin: 24px 0;
  padding: 12px 18px;
  border: 1px solid rgba(128, 128, 128, 0.25);
  border-radius: 8px;
}

.post-toc summary {
  cursor: pointer;
  font-weight: 600;
}

.post-toc a {
  display: inline-block;
  padding: 4px 0;
}
```

如果主题使用 Vue 等前端框架处理页面内容，可以参考内置主题，在相应的文章正文和目录区域使用 `v-pre`，避免模板表达式被再次解析

## 相邻文章导航

**v0.1.9 增强版默认主题改进**

文章详情页可以通过 `post.prevPost` 和 `post.nextPost` 获取相邻文章的信息

在 `templates/post.ejs` 的文章正文之后加入以下代码

```ejs
<% if (!post.hideInList && (post.prevPost || post.nextPost)) { %>
  <nav class="post-navigation">

    <% if (post.prevPost) { %>
      <a
        class="previous-post"
        rel="prev"
        href="<%= post.prevPost.link %>"
      >
        上一篇：<%= post.prevPost.title %>
      </a>
    <% } %>

    <% if (post.nextPost) { %>
      <a
        class="next-post"
        rel="next"
        href="<%= post.nextPost.link %>"
      >
        下一篇：<%= post.nextPost.title %>
      </a>
    <% } %>

  </nav>
<% } %>
```

首篇文章、末篇文章或隐藏文章可能缺少对应的相邻文章数据，因此需要分别判断变量是否存在

## 文章置顶标记

**v0.1.9 增强版默认主题改进**

通过 `post.isTop` 可以判断当前文章是否被设置为置顶文章

在文章列表标题附近加入以下代码

```ejs
<% if (post.isTop) { %>
  <span class="post-pinned">置顶</span>
<% } %>
```

样式示例

```css
.post-pinned {
  display: inline-block;
  padding: 2px 8px;
  margin-right: 6px;
  border-radius: 4px;
  background: #fff0e5;
  color: #bf5700;
  font-size: 12px;
  font-weight: 500;
}
```

如果主题支持深色模式，请同时调整置顶标记在深色背景下的配色

## 主题自定义配置

ARM64 增强版默认主题通过 `config.json` 中的 `customConfig` 数组提供多个功能开关，方便用户直接在 Gridea 的主题设置页面管理博客前台功能

第三方主题可以根据自身设计选择需要的配置项

### 配置项速览

| 配置名称 | 类型 | 默认值 | 用途 |
| --- | --- | --- | --- |
| `enableSearch` | switch | `false` | 首页全文搜索与组合筛选 |
| `showReadingStats` | switch | `true` | 阅读统计 |
| `openPostToc` | switch | `true` | 文章目录 |
| `metaDescription` | input | `""` | 站点搜索摘要 |
| `systemDark` | switch | `false` | 跟随系统深色模式 |
| `showPostCategory` | switch | `true` | 显示文章分类 |
| `showCategoryNavigation` | switch | `true` | 显示分类入口 |
| `showUncategorized` | switch | `false` | 显示未分类分组 |

以上配置名称沿用 ARM64 增强版默认主题的命名方式。第三方主题可以自行定义配置名称及对应的显示逻辑

### 完整配置示例

```json
{
  "customConfig": [
    {
      "name": "enableSearch",
      "label": "首页全文搜索（会增加首页大小）",
      "group": "文章",
      "value": false,
      "type": "switch"
    },
    {
      "name": "showReadingStats",
      "label": "显示字数和预计阅读时间",
      "group": "文章",
      "value": true,
      "type": "switch"
    },
    {
      "name": "openPostToc",
      "label": "显示文章目录",
      "group": "文章",
      "value": true,
      "type": "switch"
    },
    {
      "name": "metaDescription",
      "label": "站点搜索摘要",
      "group": "SEO",
      "value": "",
      "type": "input"
    },
    {
      "name": "systemDark",
      "label": "系统深色时使用深色配色",
      "group": "外观",
      "value": false,
      "type": "switch"
    },
    {
      "name": "showPostCategory",
      "label": "显示文章分类",
      "group": "文章分类",
      "value": true,
      "type": "switch"
    },
    {
      "name": "showCategoryNavigation",
      "label": "显示分类入口",
      "group": "文章分类",
      "value": true,
      "type": "switch"
    },
    {
      "name": "showUncategorized",
      "label": "显示未分类分组",
      "group": "文章分类",
      "value": false,
      "type": "switch"
    }
  ]
}
```

请将需要的配置对象合并到主题已有的 `customConfig` 数组中，保留原有主题名称、版本号、作者信息和其他配置

添加配置项后，还需要在对应模板中读取这些配置，控制功能的显示和加载

### 默认开启的功能

```ejs
<% if (
  site.customConfig.showPostCategory !== false &&
  post.category
) { %>
  <span class="post-category">
    <%= post.category %>
  </span>
<% } %>
```

### 默认关闭的功能

```ejs
<% if (site.customConfig.enableSearch) { %>
  <%- include('./includes/search') %>
<% } %>
```

### 分类导航入口

```ejs
<% if (
  site.customConfig.showCategoryNavigation !== false &&
  site.categoryIndexPath &&
  Array.isArray(site.categoryDetails) &&
  site.categoryDetails.length
) { %>
  <a href="<%= themeConfig.domain.replace(/\/+$/, '') %>/<%= site.categoryIndexPath %>/">
    分类
  </a>
<% } %>
```

通过以上判断，即使已有站点尚未保存新增的配置项，也可以按照主题预设的默认行为显示

## 向下兼容

如果主题需要同时支持原版 Gridea 和较早版本的 Gridea for ARM64，建议对新增变量进行存在性判断

### 分类字段

```ejs
<% if (post.category) { %>
  <span><%= post.category %></span>
<% } %>
```

### 分类对象列表

```ejs
<%
  const categories = Array.isArray(site.categoryDetails)
    ? site.categoryDetails
    : []
%>
```

### 自定义 SEO 状态

```ejs
<% if (post.hasCustomDescription === true) { %>
  <!-- 使用自定义 SEO 描述 -->
<% } %>
```

### 公共模板中的页面变量

在首页、标签页和归档页中，部分文章变量及分类变量可能不存在

可以在公共模板中使用以下方式判断

```ejs
<%
  const article = typeof post !== 'undefined'
    ? post
    : null

  const currentCategory = typeof category !== 'undefined'
    ? category
    : null
%>
```

如果需要兼容会将 `category.ejs` 作为普通自定义页面处理的旧版客户端，还应在分类详情模板中判断 `category` 和 `categoryPageUrl` 是否存在，避免访问未定义变量

### EJS 输出与 HTML 转义

EJS 提供两种常见的内容输出方式

| 写法 | 用途 |
| --- | --- |
| `<%= value %>` | 输出经过 HTML 转义的文本 |
| `<%- value %>` | 直接输出 HTML 内容 |

文章标题、分类名称、分类描述、标签名称等普通文本应使用转义输出

```ejs
<%= post.title %>
<%= post.category %>
<%= category.description %>
```

客户端已经渲染完成的文章正文、摘要和目录 HTML 可以使用原始 HTML 输出

```ejs
<%- post.content %>
<%- post.abstract %>
<%- post.toc %>
```

### 已有站点的主题升级

Gridea for ARM64 v0.1.9 在升级、启动、切换站点和重新生成网站时，会保留已有主题文件、当前主题选择和自定义配置

仅当某款内置主题的整个目录不存在时，初始化过程才会补充对应的默认主题

第三方主题发布新版本时，建议保留已有配置项的名称和数据类型，为新增配置提供合理的默认值，并在更新说明中列出需要用户手动调整的内容

## 适配测试

完成主题修改后，建议在站点副本中使用 Gridea 的本地预览功能进行测试

### 文章分类

- [ ] 设置分类的文章可以正常显示分类名称
- [ ] 没有分类的文章不会出现空白分类标记
- [ ] 分类名称中的中文、空格及特殊字符可以正常显示
- [ ] 分类图标可以正常显示
- [ ] 未选择图标时能够使用主题默认图标
- [ ] 分类描述为空时不会出现空白区域
- [ ] 分类文章数量统计正确
- [ ] 分类改名后原有链接仍然有效
- [ ] 未分类分组可以正常开启和关闭

### 分类页面

- [ ] 分类索引页能够正常生成
- [ ] 点击分类可以进入对应的分类详情页
- [ ] 自定义分类 URL 可以正常访问
- [ ] 自动生成的分类 URL 可以正常访问
- [ ] 分类文章超过分页数量时能够正确分页
- [ ] 上一页和下一页链接正确
- [ ] 分类分页使用正确的 canonical 地址
- [ ] 草稿和隐藏文章不会出现在公开分类列表中
- [ ] 站点路径发生冲突时，导航仍然使用实际生成的链接

### SEO 与社交分享

- [ ] 开启自定义 SEO 后，文章页面使用填写的描述
- [ ] 关闭自定义 SEO 后，恢复自动生成的描述
- [ ] 自定义描述为空时能够正确回退
- [ ] 引号、`&`、`<`、`>` 等特殊字符没有重复转义
- [ ] 页面中只有一个标准 description 标签
- [ ] Open Graph 描述与当前页面内容一致
- [ ] 分类详情页可以使用分类描述
- [ ] 首页和归档页面使用正确的站点描述

### Sitemap

- [ ] 正式站点地址配置正确
- [ ] 自动生成的 `sitemap.xml` 可以正常读取
- [ ] 分类索引及分类详情页地址正确
- [ ] 分类分页地址正确
- [ ] 已有自定义 Sitemap 能够得到保留

### 全文搜索与筛选

- [ ] 可以搜索文章标题、正文和标签
- [ ] 可以按分类筛选
- [ ] 可以按标签筛选
- [ ] 可以筛选置顶文章
- [ ] 可以组合使用关键词和筛选条件
- [ ] 清空筛选条件后恢复初始状态
- [ ] 隐藏文章不会进入公开搜索索引
- [ ] 关闭搜索功能后首页可以正常加载

### 页面显示

- [ ] 浅色和深色模式下的文字均清晰可读
- [ ] 手机、平板和桌面浏览器布局正常
- [ ] 文章目录可以正常展开和跳转
- [ ] 无目录文章不会出现空白目录区域
- [ ] 阅读统计可以正常显示或关闭
- [ ] 上一篇与下一篇链接正确
- [ ] 置顶文章标记正常
- [ ] 图片、公式、代码块和表格显示正常

### 兼容性

- [ ] 原有站点的主题自定义配置仍然有效
- [ ] 缺少新增配置项时可以正常渲染
- [ ] 未设置分类和自定义 SEO 的旧文章可以正常发布
- [ ] 本地预览与生成后的静态页面显示一致
- [ ] 如果主题声明支持旧版客户端，已使用对应版本进行生成测试

## 参考主题与源码

Gridea for ARM64 v0.1.9 提供以下四款增强版内置主题

| 主题 | 版本 | 源码 |
| --- | --- | --- |
| Fly | `1.0.0-arm64` | [查看源码](https://github.com/Gridea-Community/gridea-arm64/tree/v0.1.9/public/default-files/themes/fly) |
| Notes | `1.2.0-arm64` | [查看源码](https://github.com/Gridea-Community/gridea-arm64/tree/v0.1.9/public/default-files/themes/notes) |
| Paper | `1.0.0-arm64` | [查看源码](https://github.com/Gridea-Community/gridea-arm64/tree/v0.1.9/public/default-files/themes/paper) |
| Simple | `1.1.0-arm64` | [查看源码](https://github.com/Gridea-Community/gridea-arm64/tree/v0.1.9/public/default-files/themes/simple) |

### 推荐参考文件

以下文件以 Fly 主题为例，均对应 v0.1.9 正式版

| 文件 | 参考内容 |
| --- | --- |
| [config.json](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/config.json) | 主题功能开关及配置 |
| [head.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/head.ejs) | SEO 描述、Open Graph 和页面元数据 |
| [category-data.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/category-data.ejs) | 分类数据预处理及导航 |
| [category-index.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/category-index.ejs) | 分类索引展示 |
| [categories.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/categories.ejs) | 分类索引页面 |
| [category.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/category.ejs) | 分类详情页 |
| [post.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/post.ejs) | 文章分类、阅读统计、目录和相邻文章导航 |
| [post-list.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/post-list.ejs) | 文章列表、分类与置顶标记 |
| [search.ejs](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/templates/includes/search.ejs) | 首页搜索及筛选控件 |
| [gridea-search.js](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/assets/media/gridea-search.js) | 前台搜索与组合筛选 |
| [main.less](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/public/default-files/themes/fly/assets/styles/main.less) | 分类、搜索和深色模式样式 |

### 客户端渲染源码

如果需要进一步了解模板数据的生成方式，可以参考以下文件

| 文件 | 说明 |
| --- | --- |
| [renderer.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/server/renderer.ts) | 文章、分类、标签、分页及 Sitemap 生成 |
| [categories.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/server/categories.ts) | 分类数据管理 |
| [category-icons.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/server/category-icons.ts) | 分类图标及样式生成 |
| [article-options.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/helpers/article-options.ts) | 文章分类及 SEO 字段处理 |
| [seo.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/server/seo.ts) | 文章 SEO 描述兼容处理 |
| [front-matter.ts](https://github.com/Gridea-Community/gridea-arm64/blob/v0.1.9/src/server/front-matter.ts) | Front Matter 字段保存与兼容 |

## 相关链接

- [Gridea for ARM64 项目主页](https://github.com/Gridea-Community/gridea-arm64)
- [Gridea for ARM64 v0.1.9 发布说明](https://github.com/Gridea-Community/gridea-arm64/releases/tag/v0.1.9)
- [v0.1.9 全部内置主题](https://github.com/Gridea-Community/gridea-arm64/tree/v0.1.9/public/default-files/themes)
- [Gridea Remote 使用指南](https://github.com/Gridea-Community/gridea-arm64/wiki/Gridea-Remote)
- [反馈主题兼容性问题](https://github.com/Gridea-Community/gridea-arm64/issues)
- [原版 Gridea](https://github.com/getgridea/gridea)