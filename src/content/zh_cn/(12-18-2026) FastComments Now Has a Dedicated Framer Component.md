[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments 现在拥有专用的 Framer 组件[/postlink]

{{#unless isPost}}
FastComments 现在是 Framer Marketplace 上的免费组件。将其拖放到页面或 CMS 模板上，在属性面板中设置您的 Tenant ID，然后发布。组件会根据评论线程自动调整大小，无需粘贴任何代码。
{{/unless}}

{{#isPost}}

### 新功能

FastComments 现在拥有原生的 Framer 代码组件，可在 Framer 网站上添加评论。它名为 `FastComments`，并在 Framer Marketplace 上以免费组件的形式列出。您只需将其添加到项目中，拖放到页面上，并在属性面板中进行配置。无需编写代码。

在此之前，在 Framer 网站上安装 FastComments 需要将 HTML 代码片段粘贴到 Embed 区块中。Framer 的 Embed 区块高度固定且不会自动调整大小，这也是我们之前的指南推荐使用 Streaming Chat 小部件的原因，因为它同样是固定高度。现在该组件会根据评论线程自动调整大小。

### 快速入门

1. 打开 <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments</a> 在 Framer Marketplace 上的页面并将其添加到您的项目中。您也可以复制其组件 URL 并粘贴到画布上。
2. 将组件拖放到页面上，或拖放到 CMS 集合页面模板上，这样每篇文章或 CMS 项目都会自动拥有自己的线程。
3. 在属性面板中设置 **Tenant ID**。您可以在 <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">此处</a> 找到您的 Tenant ID。
4. 将您站点的域名添加到您的账户中，<a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">此处</a>。
5. 发布。

Framer 编辑器中的画布会显示一个静态占位符。实时小部件会在预览和已发布站点中运行，因此请在这些环境中检查您的效果。

### 属性面板

所有设置均在属性面板中完成：

- **Tenant ID**：您的 FastComments 租户 ID。
- **Widget**：Comments（评论）或 Streaming Chat（流式聊天）。
- **Thread**：Per Page（每页），使用页面路径；或 Custom ID（自定义 ID），会添加 **Thread ID** 字段。
- **Region**：US（美国）或 EU（欧盟）。EU 会将您的数据存储在欧盟。
- **Dark BG**：切换小部件为浅色文字，适用于深色背景区域。
- **Locale**：例如 `de_de`。

### 您将获得的功能

评论实时更新，无需刷新页面。AI 首轮审核会将垃圾信息和滥用内容放入短暂的审查队列。没有广告，也不出售受众数据。套餐起价为每月 $0.99。

### 文档

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer 安装指南</a> 介绍了设置步骤。组件源码在 <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a> 上以 MIT 许可证开源。

### 试一试

在已发布的 Framer 站点上有一个 <a href="https://sociable-yucca-405238.framer.app/" target="_blank">实时示例</a>，如果您想在安装前先看到实际效果，可查看该示例。

### 结论

如果您的站点是使用 Framer 构建的，请从 Marketplace 添加组件，设置您的 Tenant ID 并发布。和往常一样，如有任何问题，请在下方告诉我们。

祝好!

{{/isPost}}

---