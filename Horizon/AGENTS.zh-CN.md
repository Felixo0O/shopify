# 主题编写指南

编辑本主题时请使用本指南。它描述了布局、模板、分区（section）、区块（block）、代码片段（snippet）、设置、样式和组件的技术约定。请阅读变更涉及的每一个文件，并根据当前主题源码和平台行为核对示例与 API。本指南中的路径均相对于主题根目录。

## 设置驱动的样式

在开展样式工作之前，请先查看对应的主题源码，了解由设置支撑的设计 token、共享类和渲染辅助工具、样式归属以及组合模式。直接在该源码中核对名称与行为。尊重商家当前生效的设置，并保留商家可配置的选项。

## 主题架构

编辑主题时请保持这一架构。通过现有的布局、模板、分区、区块、代码片段、设置和组件进行修改。

- `layout/`：文档外壳，负责全局标记、共享样式与脚本、分区组，以及 `content_for_header` / `content_for_layout` 的放置位置。
- `templates/`：页面组合，通常是 JSON，少数特殊情况使用 Liquid。保持 ID 稳定，因为商家已保存的配置依赖这些 ID。
- `sections/`：商家可添加的页面区域以及页面必需的分区。它们可以组合静态和动态主题区块。
- `blocks/`：独立 Liquid 文件，用于可嵌套的主题组件，拥有自己的设置和选用规则。以下划线开头的区块是内部构建块。当已有区块承担所需职责时，请扩展它而不是新建。
- `snippets/`：通过 `render` 调用的可复用 Liquid 片段。由于 render 会隔离作用域，调用方局部变量必须显式传入。Shopify 全局对象仍然可用，现有代码片段约定可以直接使用它们。代码片段没有商家设置 schema。
- `assets/`：共享的 CSS、JavaScript 和图标。保持该目录为扁平结构。
- `config/`：全局主题设置定义和已保存的设置数据。
- `locales/`：运行时前台翻译和 schema 翻译。
- `schemas/`：当包中包含时，为 schema 的编写源文件。生成的 schema 输出仍嵌入在对应的 Liquid 文件中。

在新增分区、区块、代码片段、设置组、样式工具或组件之前，先搜索是否已有同类实现。扩展已经承担该行为的约定。

## 商家设置

把设置视为公开的可定制 API。仅在商家需要掌控某些选择时才添加设置。

- 店铺范围的选择使用主题设置；在该上下文中控制的内容或展示方式使用分区或区块设置。
- 将结构性实现细节保留在代码中，确保现有控件只能产生有效的组合。
- 商家选择商品、集合、页面、媒体、菜单和链接时，使用资源选择器。
- 优先采用聚焦的控件、有用的默认值以及带条件的 `visible_if` 设置。
- 保留设置的 ID、类型、选项值、区块 ID 及其含义，让已保存的数据继续生效。
- 新增 ID 时遵循邻近 schema 和平台的约束。现有的 kebab-case（短横线命名）逻辑间距 ID 是刻意设计的；其他设置通常使用 snake_case（下划线命名）。
- 当组件不提供任何设置时，省略 `settings`。

让预设成为有用的起始组合。保持预设的区块键、`block_order`、静态标记和嵌套设置与渲染树一致。

## Liquid 组合

使用 Liquid 完成初始渲染。对于超出语义化 HTML 和 CSS 能力的行为，再添加 JavaScript。

- 页面级的商家组合使用分区，可嵌套的可选部件使用区块，可复用代码使用代码片段。
- 使用 `{% render %}` 调用代码片段。传入代码片段使用的每一个调用方局部变量；当读取 Shopify 全局对象属于该片段约定时，直接读取。
- 多行逻辑使用 `{% liquid %}`，并在该标签内用 `#` 写注释。
- 使用对象点表示法，以及当前源码或平台文档中找到的受支持的 Shopify 对象、标签和过滤器。
- 仅当可选内容有值时才渲染，让输出保持有意义且可访问。
- 在 HTML 和属性中对商家的纯文本字符串进行转义。对于有意使用的富文本，保留其允许的标记。
- 在代表可选区块的包裹元素上包含 `{{ block.shopify_attributes }}`。
- 保持生成的 ID 唯一且稳定。当可能出现多个实例时，附加分区或区块标识。
- 编辑商品表单时，保留变体 ID、可用性、数量规则、加速结账行为和结账提交语义。

### 动态与静态主题区块

动态区块区域按商家保存的顺序渲染其子区块：

```liquid
{% content_for 'blocks' %}
```

在所属 schema 中列出接受的区块类型。`@theme` 接受主题区块，`@app` 接受应用区块。每个文件中只渲染一次动态区域。当条件分支使用同一输出时，只捕获一次。

静态区块将指定类型的区块放置在固定的结构位置：

```liquid
{% content_for 'block', type: 'group', id: 'static-header' %}
```

- Static 描述的是位置和标识。静态区块仍然可以有设置和嵌套区块。
- 保持其 `type` 和 `id` 稳定。存在时，让对应的预设条目和 `static: true` 元数据保持一致。
- 必需的结构组件使用静态区块；商家需要控制子区块的存在与顺序时使用动态区块。
- 当区块需要其周围的商品、集合、文章或其他资源时，使用既有的 `closest.*` 参数传递上下文对象。

### 文档约定

在代码片段和区块中使用 `{% doc %}` 描述它们渲染的内容、带类型的参数以及真实例子。记录显式的调用参数。直接从 `block.settings` 读取的设置属于区块约定，而不是片段参数。

对于分区，使用约定注释：

```liquid
{% comment %}
  分区约定。
  描述该区域及其职责。
  @example
  <!-- 描述该分区如何被配置或访问 -->
{% endcomment %}
```

保持注释简短，解释不直观的意图或耦合关系。

## Schema 归属

分区和主题区块在 `{% schema %}` 与 `{% endschema %}` 之间使用 JSON 定义设置、预设、接受的区块、名称和放置规则。当纯渲染文件没有需要声明的 schema 元数据时，保持其不含 schema。从包内包含的源文件中选择正确的编写文件。

- 当 Liquid 文件带有导入标记，且 `schemas/` 下存在对应源文件时，请编辑该 schema 源文件并运行文档化的 schema 生成流程。嵌入的 JSON 是生成产物。
- 在不含对应 schema 源文件的可运行主题包中，直接编辑嵌入的 JSON。
- 直接编辑 `config/settings_schema.json`。它是静态的全局设置 schema，不属于分区和区块 schema 生成流程。
- 对于源码检出，请遵循随附的贡献者说明中的生成流程。
- 保持 schema JSON 有效。对于 schema 名称、标签、选项、标题、说明信息、占位符和预设名称，使用字面的 `t:` 引用。
- 使用对应分区、区块、预设或设置类型所支持的字段。
- 保持 `visible_if` 表达式与其引用的 ID 和值一致。
- 每当设置、接受的区块类型或嵌套组合发生变化时，重新检查预设。

## 前台文案、翻译与商家内容

将界面语言与商家撰写的内容分开。

- 运行时界面文本放在 `locales/en.default.json` 中并使用 `t` 过滤器。这包括按钮状态、状态提示、校验、空状态和无障碍标签。
- schema 标签和帮助文本放在 `locales/en.default.schema.json` 中，并通过 schema 的 `t:` 键引用。
- 当文案、媒体和链接由商家所有时，将其放在设置、区块、资源或元字段中。
- 将用于填充可编辑设置的翻译默认值视为商家内容，并以设置为唯一事实来源。
- 将插值保留在翻译调用处，并维护共享约定。
- 对于有意保留标记的翻译内容使用富文本键，共享的纯文本键则保持纯文本。

## CSS 架构

使用主题现有的组件 CSS 和 token 系统。保留现有的样式表加载路径，并在渲染后的页面和分区响应中验证其传递情况；Liquid 的 stylesheet 标签支持与后端交付是两套不同的约定。当 Shopify 的 [样式表子集化](https://shopify.dev/docs/storefronts/themes/best-practices/performance/stylesheet-subsetting) 生效时，它会包含页面上实际渲染的 Liquid 文件中的 `{% stylesheet %}` 内容。选择以文件为粒度进行；选择器遵循正常的 CSS 层叠规则。因此，样式归属决定了该交付路径中 CSS 的可用性。

- 将静态的功能和组件规则放在所属分区、区块或代码片段的单个 `{% stylesheet %}` 标签中。
- 为共享组件 CSS 建立一个可复用的样式归属代码片段，并在每个需要使用的消费方中渲染它，或通过它们共享的渲染器渲染。
- 将真正全局的基础样式、重置样式和工具类保留在 `base.css` 和现有全局资源中。资源样式表是显式加载的，不受子集化影响。
- 通过内联自定义属性或 Liquid 感知的 `{% style %}` 块传递动态实例值，并将其作用域限定在所属的分区、区块或组件内。
- 遵循对应主题源码中设置驱动的样式模式。
- 采用通用的 BEM 原则，使用低特异性的类选择器和浅层嵌套。通过组件作用域和源码顺序解决层叠问题。
- 颜色、间距、排版、圆角和动效使用主题定义的自定义属性。
- 为组件变量设置命名空间，使用逻辑属性，并同时验证 LTR 和 RTL。
- 通过 `min-width: 0`、受约束的媒体和商家文本换行来保护布局。
- 使用能响应渲染上下文的容器感知布局和固有布局。
- 尽可能只对 `transform` 和 `opacity` 做动画。使用现有的动效 token，提供减少动效（reduced-motion）的行为，并保持布局稳定。
- 选择器意图和属性顺序与邻近源码保持一致。

### 颜色值与当前上下文

直接使用完整的颜色 token，例如 `color: var(--color-foreground)`，以保留所配置颜色的 alpha 通道。遵循当前生效的颜色上下文和继承值，让商家选择的颜色保持有效。

需要显式 alpha 时，使用 `rgb(var(--color-foreground-rgb) / var(--opacity-70))`；`--opacity-70` 定义在 `snippets/theme-styles-variables.liquid` 中。这会把选定的不透明度应用到 RGB 通道。覆盖时请确认配套变量存在，并保持完整颜色/RGB 成对一致；同时检查直接使用颜色和基于 alpha 的消费方。

由设置驱动的颜色请阅读 `snippets/color-palette.liquid`。对于作用域内的覆盖，复用 `snippets/contrast-override.liquid`，并使用唯一的 `section_id` 和匹配的 `color-custom-<id>` 类。保留其基于亮度感知的不透明度以及静音/禁用状态；遵循其 `content` 或 `ui` 预设约定，并验证实际对比度。

### 共享 CSS 归属方与渲染参与

将共享的功能规则保留在其 Liquid 归属方中。渲染这些归属方以包含其 CSS，并在复用标记时保留归属方的渲染。保持以下依赖关系：

- `snippets/product-card.liquid` 渲染 `product-card-styles`；网格布局属于 `snippets/product-grid.liquid`。其空状态分支渲染 `product-card-styles` 和 `product-card-gallery-zoom-details-styles`，供后续结果使用。
- `blocks/add-to-cart.liquid` 和 `snippets/quick-add.liquid` 渲染 `add-to-cart-button-styles`；`sections/product-information.liquid` 在启用吸顶加购按钮的路径中渲染它。复用按钮标记时请保留该归属方渲染。
- 在 Quick Add 的选项选择路径中保留 `variant-picker-styles`，在数量、卡片和推荐商品的消费方中保留 `quantity-selector-styles`。
- `snippets/quick-add-modal.liquid` 在内容到达前渲染 `product-media-container-styles` 和 `product-media-gallery-content-styles`。将 `deferred-media-video-styles` 和 `deferred-media-product-model-styles` 与渲染它们的视频、商品媒体和 Quick Add 消费方放在一起。

当片段提取或 hydration 绕过正常组合时，保留有意的提前归属方渲染。验证从空到填充的网格、首次打开 Quick Add 以及媒体内容。

## JavaScript 与 Component 框架

从原生链接、按钮、表单、`details` 和 `dialog` 开始。本主题中负责 refs、声明式事件或交互状态的功能组件，使用 `@theme/component` 中的 `Component`。当现有归属方式仍合适时，保留有意使用 `HTMLElement` 和 `DeclarativeShadowElement` 的场景。

使用本主题现有框架、Shopify 平台 API 和原生浏览器 API 实现行为。保持运行时依赖集合不变。

### 生命周期

覆盖框架生命周期方法时：

- 在使用 refs 或框架监听器之前调用 `super.connectedCallback()`。
- 在分区渲染导致 DOM 变化后，读取 refs 或重新初始化依赖 DOM 的状态之前，调用 `super.updatedCallback()`。基类回调会刷新 refs。相等的子树可以跳过该回调；渲染完成情况需单独检查。
- 断开连接时调用 `super.disconnectedCallback()`。
- 清理子类拥有的每一项资源：事件监听器、定时器、观察器、动画帧、媒体查询监听器和进行中的请求。基类会清理它自己的观察器。
- 使用 `AbortController` 可靠地取消监听器和请求。
- 让重新连接和分区重新渲染保持幂等，使监听器保持唯一、引用指向当前节点。

### Refs 与事件

- 用 JSDoc 声明 ref 类型。单个元素使用 `ref="name"`，数组使用 `ref="name[]"`。
- 将依赖商家设置和条件出现的 ref 视为可选，使用前先检查。当固定的内部标记对组件至关重要时，添加 `requiredRefs`。
- 框架路由的处理函数使用既有的 `on:event` 属性，例如 `on:click="/handleClick"`。保持处理函数为公开方法，并记录事件签名。
- 向子级通过文档化的公开方法通信；向父级通过冒泡事件通信。让组件不依赖父级标签名。
- 购物车和商品选择使用已安装的 `@shopify/events` 事件类和 `StandardEvents` 名称。当事件提供 `event.promise` 时，先等待其结算并处理拒绝情况，再使用结果。定义、生产方和消费方要一起阅读；其他功能事件保留其 `@theme/events` 约定。
- 使用类型专属 API 之前，先验证事件目标和查询到的元素。
- 使用 `async` / `await`、提前返回、`for...of` 以及 `URL` / `URLSearchParams`。

## 无障碍访问

对每一个组件和每一种设置组合都应用无障碍要求。

- 从语义化 HTML 和原生键盘行为开始。仅在原生语义之外需要补充名称、关系、状态或播报时才使用 ARIA。
- 为每个控件提供名称。保持标签、关系、状态和错误信息同步。
- 保留可见焦点、合理的 Tab 顺序、Escape 行为、模态框焦点约束，以及关闭或 DOM 替换后的焦点恢复。
- 让视觉顺序、DOM 阅读顺序和键盘顺序保持一致。
- 为每个独立更新的状态指定一个作用域内的 live region 归属方。所有更新都通过该归属方路由，确保播报唯一。
- 为传达信息的图片提供有用的替代文本，装饰性图片使用空替代文本。装饰性 SVG 图标标记为 `aria-hidden="true"`。
- 对商家可选的颜色保持文本、控件和焦点的对比度。
- 验证缩放、换行、减少动效、触摸目标和 RTL 布局。
- 在 JavaScript 加载期间以及增强功能不可用时，保持导航、表单、商品选择和购买路径可用。

## 性能

围绕标记何时出现、浏览器何时发现每项资源以及页面何时首次需要它来规划加载。

- 静态展示用 Liquid 渲染，让客户端工作专注于交互。
- 渲染图片时提供固有的 `width` 和 `height`，并给出与每张图片渲染布局匹配的响应式 `widths` 和 `sizes`。其他媒体使用固有尺寸或等效宽高比预留空间。
- 首屏以下和次要媒体采用懒加载。对于经确认的关键媒体，根据分区位置和可见布局使用立即加载、预加载和高获取优先级。组合发生变化时重新检查这些决策。
- 在对应标记或设置能够激活组件 CSS 和功能模块的地方加载它们。共享全局资源只加载一次。
- 对于空网格、Quick Add 和其他延迟出现的标记，确保显示内容前所需 CSS 已可用。保留现有的加载路径。
- 整段插入分区可以自然保留响应中嵌套的 CSS。对于片段或 hydration 更新，确保需要时响应中的样式表能进入实时 DOM。选择性注入默认为 `false`，使用响应中第一个 `style[data-section-stylesheet]`：更新实时分区的样式文本或将其前置；没有样式时不执行任何操作。使用 `morphSection(sectionId, html, { mode: 'hydration', injectStylesheet: true })` 或 `sectionRenderer.renderSection(sectionId, { mode: 'hydration', injectStylesheet: true })`。延迟的 `hydrate` 辅助函数不会开启该选项；当它需要响应中缺失的 CSS 时，请保留提前的样式归属方渲染，或使用带注入的显式更新。
- 取消过期请求，避免较旧的响应覆盖较新的用户意图。
- 保留分区渲染和 hydration 约定。只更新尽可能小的 DOM 区域。
- 测试真实的长文本、缺失媒体、大型集合、售罄商品和慢网络状态，因为它们会暴露布局和运行时开销。

### 分区渲染与 hydration

使用 `@theme/section-renderer` 中的 `sectionRenderer` 和 `morphSection`。传入不带前缀的分区 ID；实时 DOM 和响应 HTML 都需要匹配的 `shopify-section-<id>` 包裹元素。`renderSection` 返回 HTML 并传播获取失败。较旧的实现可能不会等待 morph；4.2.0 会等待选定的 morph 并传播其失败。请等待渲染调用和直接的 `morphSection` 调用，并处理拒绝情况，包括包裹元素缺失导致的失败。尤其跳过或被取代的渲染之后，要单独验证目标实时 DOM 和组件就绪状态。直接 morph 没有渲染器的过期更新保护，因此要先协调相互竞争的请求。取代某个渲染会中止其控制器；fetch 会收到 `AbortSignal`，被取代的调用可能通过较新渲染的 promise 得到解决。请检查当前的用户意图。

从 `@theme/section-hydration` 导入 `{ hydrate }`，对非关键工作调用 `hydrate(sectionId)`。它接受两种 ID 形式，等待 DOM 就绪，然后以 `setTimeout` 作为回退来调度空闲工作。它会跳过缺失或已 hydrated 的分区，并在禁用缓存渲染后设置 `data-hydrated="true"`。它的 promise 只覆盖调度，不覆盖完成或工作线程失败；依赖它的工作要显式协调。该辅助函数选择 `mode: 'hydration'`。为目标提供稳定、唯一、非空的 `data-hydration-key` 值，且初始标记和获取到的标记中必须完全一致。不匹配的目标不会被单独插入或删除，但匹配目标的属性和后代可以变化。选择能够保留预期状态、焦点和 refs 的边界；对于匹配目标之外的结构性变化，使用 full 模式。使用 `sectionRenderer.renderSection(sectionId, { cache: false, mode: 'hydration' })` 或 `await morphSection(sectionId, html, { mode: 'hydration' })`；默认模式是 `'full'`。

### 模块解析、获取与执行

把模块解析、提前获取和执行视为相互独立的加载决策：

- `snippets/scripts.liquid` 中的 import map 条目让稳定的 `@theme/*` 标识符解析为资源 URL。
- `modulepreload` 提前获取模块。
- `<script type="module">` 或执行中的模块图所到达的 import 会运行该模块并注册其自定义元素。

新增功能模块时：

1. 当已有映射模块承担所需行为时，直接复用。
2. 当其他模块通过 `@theme/*` 导入该资源时，添加 import map 条目。
3. 在每一个渲染该标记的页面上，将功能连接到一条正在执行的模块路径。
4. 用相应的标记或设置对该路径设置门槛，并确保只执行一次。
5. 让资源导入和脚本放置与 `snippets/scripts.liquid` 保持一致。

## 验证

运行该包可用的所有适用检查，解决有效的发现项，并如实报告无法执行的检查。

- 一起阅读变更过的 Liquid、schema、locale、CSS 和 JavaScript。验证 ID、设置、refs、选择器、事件和加载路径一致。
- 使用该包兼容的安装方式和配置运行 Theme Check。结合主题所用平台特性来解决有效的发现项。
- 当 schema 源文件是生成产物的来源时，运行其文档化的生成器，并验证源文件与嵌入 JSON 一致。
- 当有店铺访问权限和预览工具时，在开发主题上预览受影响的模板。检查桌面端、窄视口、设置和分区更新、空设置与已填充设置，以及相关的非默认语言或 RTL 模式。
- 对于交互，验证键盘和指针路径、焦点移动、实时反馈、减少动效、模块延迟加载、请求失败和重复分区渲染。
- 如生成、检查、预览、身份验证或代表性店铺数据不可用，请如实报告，并给出维护者下一步应执行的具体命令或检查操作。
