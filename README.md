# fufu-plugin-moments

Halo 2.0 的瞬间管理插件，提供一个轻量级的内容发布功能，支持发布图文、视频、音频等内容。

> 本仓库是 [halo-sigs/plugin-moments](https://github.com/halo-sigs/plugin-moments) 的复刻版本，在官方插件的基础上增加了**自定义点赞数量**、**定时发布**、**图片顺序调整**、**标签快速插入**等功能，其余能力与上游保持一致。

![Preview](./images/plugin-moments-preview.png)

## 相比官方版本的额外功能

### 自定义点赞数量

- 发布瞬间时点右下角的点赞按钮（爱心图标）即可指定点赞数量，已发布的瞬间在编辑模式下也能修改。
- 数值写入 Halo 的计数器，而主题端展示读取的正是它，所以访客点赞会在你设定的数值上继续累加，不是写死的假数字。
- 编辑时如果没有改动这个数字，保存不会回写计数器，不会覆盖真实点赞。

### 定时发布

- 发布时间选择器支持选择未来的时间，选好后按钮上会显示「定时发布：2026-10-26 09:00」。
- 到点之前，前台列表、`/moments` 主题路由、RSS、公共 API、站内搜索都不会出现这条瞬间；到点自动出现。
- 是否可见按请求实时判断，不依赖任何定时任务，因此服务重启或停机都不会导致漏发。
- 后台瞬间列表会用「定时发布」标记待发布的瞬间；编辑时点「恢复当前时间」即可改为立即发布。

### 图片顺序调整

- 未发布时（发布框或编辑模式），每张图片左上角有眼睛按钮，点开后图片的上下左右出现箭头。
- 点击箭头会与对应方向的相邻图片交换位置，箭头会跟随图片移动，再点一次眼睛即可退出。
- 只有一张图片时不显示该按钮；已发布后的展示效果不受影响。
- 只有一张图片时按原图比例完整展示，不再裁成正方形；两张及以上才使用正方形缩略图。

### 标签快速插入

- 编辑框左下角、图片按钮的右边是标签按钮，点开后列出当前已有的标签，选中即可插入到正文。
- 插入的标签与手动输入 `#标签` 的效果一致，保存时会自动同步为瞬间的标签。

## 功能特性

- 支持发布图文、视频、音频等多媒体内容
- 心情与天气：选择心情，一键获取当前位置和天气，随瞬间保存
- 后续：为瞬间追加带时间的补充记录，保留原内容
- 提供标签管理功能，支持按标签筛选瞬间
- 主题端 `/moments` 列表路由和 `/moments/{name}` 详情路由
- 提供匿名可访问的公共 REST API，方便前端框架构建客户端渲染瞬间列表
- RSS 订阅支持，路由为 `/moments/rss.xml`
- 支持将瞬间数据同步至 Halo 搜索系统
- 支持通过 MCP Server 查询、获取、发布和删除瞬间

## 安装使用

1. 下载，在 [Releases](https://github.com/likeMiku520/fufu-plugin-moments/releases) 中下载最新版本的 JAR 文件。
2. 安装，插件安装和更新方式可参考：<https://docs.halo.run/user-guide/plugins>
3. 安装完成之后，访问 Console 左侧的**瞬间**菜单项，即可进行管理。
4. 前台访问地址为 `/moments`，需要注意的是，此插件需要主题提供模板（`moments.html`）才能访问 `/moments`。
5. 此插件也提供了 RSS 订阅的路由，可以访问 `/moments/rss.xml`。
6. 此插件将数据同步至 Halo 搜索，type 为 `moment.moment.halo.run`。

> 环境要求：Halo >= 2.26.0。

> 本插件与官方版本使用相同的插件名（`PluginMoments`），安装本版本会替换掉官方版本，两者无法同时安装。

## 版本说明

- 最新版本：[v1.4.1](https://github.com/likeMiku520/fufu-plugin-moments/releases/tag/v1.4.1) — 适配 Halo 2.28.1 后台深色模式，Console 与个人中心的瞬间列表、发布编辑框及各类浮层改用 Halo 设计令牌并保留旧版本浅色回退，功能与数据模型保持不变。
- 历史版本与每个版本的更新内容见 [Releases](https://github.com/likeMiku520/fufu-plugin-moments/releases)。

## 心情与天气

在 Console 或个人中心的瞬间发布框中，点击图片按钮旁的爱心图标，在浮层中选择心情，再点击「获取位置和天气」。也可以手动填写，或只记录心情。点击「完成」、右上角关闭按钮、浮层外部或按 Esc 可收起浮层，内容会保留在当前瞬间草稿中；再次点击已选心情可以取消，点击「移除」可清除心情、天气和位置。

自动获取需要 HTTPS（本地 localhost 也可）和浏览器定位权限。仅在点击获取时，将设备当前位置发送至 [BigDataCloud](https://www.bigdatacloud.com/docs/free-api/free-reverse-geocode-to-city-api) 获取地名，以及 [Open-Meteo](https://open-meteo.com/en/docs) 获取天气；不保存经纬度。任一服务失败时可重试或手动填写，不影响其他内容。

位置和天气以获取时的快照保存，随瞬间的公开/私有状态展示。默认免密钥天气服务适用于非商业用途，商业使用请遵守 [Open-Meteo 使用条款](https://open-meteo.com/en/terms)。插件内置列表和详情模板已支持展示，自定义主题可参考[心情与天气适配说明](./dev/theme-api.md#心情与天气)。

## 后续

在 Console 或个人中心，自己的瞬间下方会显示「添加后续」。输入补充内容并点击「追加后续」，原文下方就会新增一条带时间的记录。支持追加多次，每条最多 1000 个字符，每条瞬间最多 100 条后续。

后续只追加纯文本，时间和编号由服务器生成，不修改原文、发布时间、心情、天气或位置。只有作者本人且拥有相应发布/管理权限时可以追加；没有免审核权限的个人中心用户追加后，整条瞬间会重新进入审核。后续与原瞬间沿用相同的可见性。普通编辑会保留已追加的后续。

Finder、列表和详情 API 会通过 `spec.followUps` 一起返回后续记录。插件内置模板已支持展示，自定义主题可参考[主题适配示例](./dev/theme-api.md#后续)。

地球主题适配后的展示效果：

![心情与天气、后续](./images/moments-emotion-follow-ups-preview.jpg)

## MCP Server 集成

安装并启用 [Halo MCP Server](https://github.com/halo-dev/plugin-mcp-server) 1.x 后，本插件会自动提供以下 MCP 工具：

| 工具 | 说明 |
| --- | --- |
| `PluginMoments__list_moments` | 分页查询瞬间，支持按作者、标签、可见性、审核状态和发布时间筛选 |
| `PluginMoments__get_moment` | 按资源名称获取瞬间详情、作者和统计信息 |
| `PluginMoments__create_moment` | 以当前 MCP 访问密钥所有者的身份发布图文瞬间 |
| `PluginMoments__delete_moment` | 按资源名称永久删除瞬间，调用前必须获得用户明确确认 |

列表结果的 `items[i]` 和详情结果的 `moment` 包含 `emotion`（心情、天气和位置）及 `followUps`（按追加顺序排列的后续）。未填写心情与天气时 `emotion` 为 `null`，未追加后续时 `followUps` 为空数组。MCP 沿用已有的扁平字段结构，无需从 `spec` 读取；这些信息均为已保存的记录，查询时不会重新定位或获取天气。

需要在 MCP Server 的访问密钥设置中选择需要开放的工具。未安装 MCP Server 时，不影响瞬间插件的其他功能。

## 主题适配

此插件为主题端提供了：

- **列表路由** `/moments`（模板 `moments.html`）和**详情路由** `/moments/{name}`（模板 `moment.html`）
- **Finder API**（`momentFinder`）：可在主题任意位置渲染瞬间列表，无需依赖路由页面
- **公共 REST API**：供前端框架构建客户端渲染瞬间列表使用

详细的主题适配文档请参考：

- [主题 API 文档](./dev/theme-api.md) — 模板路由、模板变量、Finder API、类型定义
- [REST API 文档](./dev/rest-api.md) — 公共 API 端点说明

## 开发文档

- [开发环境搭建](./dev/development.md) — 本地开发、构建、测试

## 许可证

[GPL-3.0](./LICENSE)，与上游保持一致。