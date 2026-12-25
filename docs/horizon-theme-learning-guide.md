# Horizon 主题项目学习与实战教程

这份教程面向熟悉 Vue、正在学习 Shopify 主题开发的读者。你会先把主题当成一个可视化搭页系统来理解，再学习 Liquid、追踪商品页源码，最后为指定商品做一张独立落地页。

本项目在 `config/settings_schema.json` 中标记为 Horizon 4.4.0。它是 Shopify 主题，不需要先构建 Vue 或 React 应用。`assets/package.json` 只声明 JavaScript 模块类型；主题页面主要由 Liquid、JSON 模板、CSS 和浏览器模块组成。修改代码前，先读根目录的 `AGENTS.md`，尤其是设置、嵌套 block、样式归属、模块加载和验证要求。

## 一、先把主题想成一个低代码搭页系统

想象你在编辑器里做商品页：从左侧挑一个“主视觉”模块，拖到页面顶部；在右侧填标题和图片；再拖入“商品信息”和“图文介绍”。Shopify 主题就是让开发者**定义这些模块如何工作**，让商家**摆放模块并填写内容**。

| 你在编辑器里看到的东西 | Horizon 中的文件或数据 | 最通俗的理解 |
| --- | --- | --- |
| 整张商品页的模块清单 | `templates/product.json` | 一张已经保存的“页面装修方案”：用了哪些模块、先后顺序和每个模块填了什么。 |
| 可以放到页面上的主视觉模块 | `sections/hero.liquid` | 模块的“模具”或 Vue 组件定义：规定它能画出什么。 |
| 页面上实际放好的某个主视觉 | `templates/index.json` 中一个 `type` 为 `hero` 的 section 记录 | 模块实例：同一个模具可以放多次，每次有不同内容。 |
| 主视觉里的标题、按钮 | `blocks/text.liquid`、`blocks/button.liquid` 等 | 大模块内部的“小零件”；动态 block 可以由商家增删、排序。 |
| 右侧可编辑的标题、图片、布局选项 | section/block 文件中的 `{% schema %}` | 这个模块的“属性面板说明书”：告诉编辑器要提供哪些控件。 |
| 商家在右侧实际填入的值 | 模板 JSON 或 `config/settings_data.json` 中的 `settings` | 已保存的配置值；下次打开页面仍在。 |
| 店铺里的商品标题、价格、库存 | Shopify 提供的 `product` 及变体对象 | 后台商品数据；它不是营销模块里随便填写的一段文案。 |
| 切换变体、点加购后的即时变化 | `assets/*.js` | 浏览器里的交互逻辑。 |

你的两个类比中，**“section 像低代码平台的拖拉项”很接近**，再准确一点：`sections/hero.liquid` 是可供挑选的模块定义；模板 JSON 中的 `hero` 记录是已经摆到页面上的那一个实例。主题编辑器中的 section 可以拖动，前提是它属于可编辑的 JSON 模板或 section group，并按 schema 允许的方式提供；部分结构性 section 受限制。section 内的动态 block 也能拖动，静态 block 只能在固定位置配置。

**“templates 像 Pinia state”则容易把两种时间尺度混起来。** `templates/product.json` 更像低代码编辑器保存到数据库的**页面布局 JSON**：例如模块 A 在上、模块 B 在下、A 的标题是什么。Pinia state 通常是页面运行时的内存状态，例如当前选择的商品变体、购物车抽屉是否打开。这个主题的即时状态更接近 `assets/variant-picker.js`、`assets/product-form.js` 等浏览器组件管理的状态；它并没有用 Pinia。

把三个时刻分开看，就更容易理解：

1. **商家编辑时：**拖动 section、填写标题，编辑器把顺序和设置保存到模板 JSON。
2. **顾客打开页面时：**Shopify 读取商品数据和模板配置，执行 section/block 的 Liquid，返回初始 HTML。
3. **顾客操作页面时：**浏览器 JavaScript 响应变体选择和加购；这里才有类似 Vue/Pinia 的运行时状态概念。

看本项目首页就能验证这个模型：`templates/index.json` 中有 `hero_jVaWmY`（类型 `hero`）和 `product_list_fa6P9H`（类型 `product-list`），`order` 把主视觉排在商品列表前面。`sections/hero.liquid` 定义主视觉怎么显示；模板里那条 `hero_jVaWmY` 记录保存这一次主视觉的文字、按钮等配置。换一个模板可以继续使用同一个 `hero.liquid`，但填写另一套内容。Shopify 的 [JSON 模板文档](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)也把模板描述为 section 列表、顺序和设置的保存位置。

一句话记忆：**section 文件是积木的模具；模板 JSON 是积木搭好的页面；schema 是积木的设置面板；商品对象是店铺里的真实货品数据。**

## 二、Liquid 由什么组成

Shopify 的 [Liquid 参考](https://shopify.dev/docs/api/liquid)把 **Objects（对象）、Tags（标签）、Filters（过滤器）** 作为读懂模板的三个核心部分。它们分别回答三个问题：**数据是什么、模板要做什么、输出怎样处理**。这里的“三类”是语言构件，并不是三种 JavaScript 数据结构。

### 1. Objects：模板能读取的数据

对象有属性，可以用点号读取。例如本项目 `sections/product-information.liquid` 中的 `product.title`：`product` 是商品对象，`title` 是它的标题属性。你可以把它想成 Vue 模板里的 `product.title`，但 Liquid 的对象通常由 Shopify 在服务端提供，不是你在浏览器中随意修改的响应式对象。

对象从哪里可用，决定了你能在哪个文件中使用它：

| 对象或变量 | 本项目的例子 | 可以借用的 Vue 理解 | 使用范围 |
| --- | --- | --- | --- |
| Shopify 全局对象 | `request`、`settings`、`cart` | 全站渲染上下文 | 多种 Liquid 文件可直接读取；例如 `layout/theme.liquid` 读 `request.design_mode`。 |
| 页面对象 | `product` | 当前路由页面拿到的商品数据 | 在商品页相关上下文中可用；别假设普通页面也有当前 `product`。 |
| section/block 上下文 | `section.settings`、`block.settings` | 当前组件实例的可配置内容 | 属于当前 section 或 block；不同实例可以保存不同值。 |
| 向嵌套块提供的资源 | `closest.product` | 向深层子组件传入商品上下文 | 本项目通过 `content_for` 传给媒体图库和详情块。 |
| 自己定义的局部变量 | `current_variant`、`media_gallery` | 组件内计算值 | 由 `assign`、`capture` 等标签建立；`render` 调用 snippet 时应显式传递调用者的局部值。 |

**在项目里试读一行：**`{{ product.title | escape }}`。先只看 `product.title`，它是取值；`escape` 稍后作为过滤器处理这个值。再看你上一轮问过的 `request.design_mode`：`request` 是全局对象，`design_mode` 是布尔属性，编辑器预览中为真时，`layout/theme.liquid` 给 `<html>` 加 `shopify-design-mode` 类。

### 2. Tags：决定模板如何运行

Tag 写在 `{% ... %}` 里，负责流程和结构，本身通常不直接输出那段指令文字。Vue 中条件渲染、循环和调用子组件的需求，在 Liquid 中会由不同 tag 完成。

| Liquid tag | 作用 | Vue 中可类比的动作 | 本项目入口 |
| --- | --- | --- | --- |
| `if` / `unless` | 按条件决定是否输出 HTML | `v-if` | `layout/theme.liquid` 判断 `request.design_mode`；商品区判断是否显示粘性加购栏。 |
| `for` | 遍历列表 | `v-for` | `sections/product-list.liquid` 遍历所选集合的商品。 |
| `assign` | 给局部变量赋值 | `const` 或计算出的局部值 | `sections/product-information.liquid` 取得当前变体。 |
| `capture` | 把一段渲染结果保存为字符串 | 先准备一段将传给下层的内容 | 商品 section 捕获 `media_gallery` 和 `product_details`。 |
| `render` | 调用 snippet，并传参数 | 调用展示子组件并传 props | 商品 section 调用 `product-information-content`。 |
| `content_for` | 渲染主题 block | 按配置填充子组件/slot | 商品 section 的固定媒体块和动态子块。 |
| `schema` | 声明商家可编辑的设置和预设 | 给可视化编辑器定义配置面板 | 多数 section 和 block 文件末尾。 |

最直观的例子就是 `layout/theme.liquid` 开头的 `{% if request.design_mode %}`：它读取对象属性，再决定是否输出一个 HTML class。Vue 的 `v-if` 往往参与浏览器中的响应式更新；Liquid 的 `if` 是当前这次服务端渲染的判断。浏览器里改变状态不会让这条 Liquid 判断自动重新执行。

`render` 与 `content_for` 也不要混淆：前者调用 `snippets/` 中的复用片段，后者渲染商家配置的 theme block。`render` 的局部作用域是隔离的；在 Vue 里你会检查子组件的 props，在这里要检查 snippet 的显式参数和它直接读取的 Shopify 全局对象。

### 3. Filters：把取到的值变成可用输出

Filter 接在值后面的 `|` 上，可以连续使用，按从左到右的顺序处理。Vue 3 没有 Liquid 这种模板过滤器语法；可以把它理解成在模板里连续调用格式化函数。

| 本项目中的用法 | 处理过程 | Vue 中类似的思路 |
| --- | --- | --- |
| 商品标题接 `escape` | 取标题，再把普通文本安全转义后输出到 HTML。 | 对外部文本做安全输出。 |
| 加购翻译键接 `t` | 把翻译键转换为当前语言的“加入购物车”文案。 | `vue-i18n` 的 `t(...)`。 |
| 最小购买数量接 `default: 1` | 缺少可用值时使用默认值。 | 计算展示值时提供后备值；具体真值规则以 Liquid 为准。 |
| `image_url` 接 `image_tag` | 从 Shopify 图片对象生成合适的 URL，再生成带属性的图片标签。 | 图片 URL 构建函数加展示组件。 |

注意上下文：普通商家文本输出到 HTML 时要转义；有意保存的富文本则按该组件的富文本契约渲染。价格应使用主题现有的价格 snippet 和货币过滤器，不能直接把原始数值当金额文本拼出来。

### 把三者放到同一段真实代码里

下面摘自 `sections/product-information.liquid` 的粘性加购按钮文案：

```liquid
{%- if current_variant.available -%}
  {{- 'products.product.add_to_cart' | t -}}
{%- elsif current_variant == blank -%}
  {{- 'products.product.unavailable' | t -}}
{%- else -%}
  {{- 'products.product.sold_out' | t -}}
{%- endif -%}
```

逐层读：`current_variant` 是当前变体对象；`.available` 读取它的可售状态；`if / elsif / else` 是控制分支的 tags；`t` 是把翻译键变为店面文案的 filter；`{{ ... }}` 才把处理后的文字输出。分隔符里的 `-` 用于修剪输出周围的空白。换成 Vue 的思考方式，这是“根据当前变体状态选择一条 i18n 文案”，但这段 Liquid 决定的是此次服务端渲染的初始按钮文字，之后的变体切换还要由 JavaScript 组件处理。

### 4. “三大组成”之外：Liquid 的值有哪些类型

对象的属性最终会得到值。Shopify 的 [Liquid basics](https://shopify.dev/docs/api/liquid/basics)列出六种基础类型：`string`、`number`、`boolean`、`nil`、`array`、`empty`。其中 `nil` 表示未定义，`empty` 用于表示已定义但没有值的对象；`blank` 是判断空内容时常用的比较对象，不是第七种基础类型。

| 值 | 示例或场景 | 学 Vue 时容易误判的地方 |
| --- | --- | --- |
| `string` | 商品标题、设置里的短文案 | 空字符串在 Liquid 的 `if` 中仍为真；检查输入是否有内容时要考虑 `blank`。 |
| `number` | 价格原始值、数量、间距 | `0` 在 Liquid 中仍为真。 |
| `boolean` | `request.design_mode`、开关设置 | `false` 为假。 |
| `nil` | 不存在的属性或未定义值 | `nil` 为假；它与字符串 `'nil'` 不同。 |
| `array` | 商品图片或变体列表 | 可以用 `for` 遍历；空数组本身仍为真。 |
| `empty` | 已定义但没有值的资源 | 不要只靠 `if resource` 判断它是否有内容。 |

**最关键的差异：Liquid 只有 `false` 和 `nil` 是假值。** JavaScript 里的 `0`、`''` 等“假值”直觉不能直接搬来。读到设置、图片或资源的可选内容时，优先观察本项目已有的 `== blank`、`!= blank` 等写法，再决定空状态如何处理。

## 三、用 Vue 项目的目录理解 Horizon

如果把一个 Vue 商品页拆成 `App.vue → ProductView.vue → ProductInfo.vue → VariantPicker.vue → BuyButtons.vue`，Horizon 也有相似的职责层次，但文件名和数据来源不同。先看对应关系，再按真实代码追踪。

| Horizon 目录及真实文件 | 在这页具体负责什么 | Vue 项目里通常去哪找 |
| --- | --- | --- |
| `layout/theme.liquid` | 输出 `<html>`、`<head>`、页头页脚，并在 `content_for_layout` 插入页面正文。 | `index.html` 与 `App.vue`：全站外壳、公共导航和页面出口。 |
| `templates/product.json` | 声明商品页有 `main` 商品信息和相关推荐，记录它们的顺序及实例设置。 | `ProductView.vue` 的页面组件树，加上路由级配置；它本身不是 Vue Router。 |
| `sections/product-information.liquid` | 组装当前商品的图库、详情和可选内容。 | 页面中的 `ProductInfo.vue`。section 还带可视化编辑器的设置定义。 |
| `blocks/_product-details.liquid`、`blocks/buy-buttons.liquid` | 组成详情列和购买表单；block 可以嵌套、排序或占据固定位置。 | `ProductDetails.vue`、`BuyButtons.vue` 及它们的插槽。 |
| `snippets/price.liquid` | 接收商品等参数并输出可复用的价格 HTML。 | 展示组件或格式化函数；但 snippet 在服务端运行，`render` 有隔离的局部作用域。 |
| `assets/base.css`、`assets/product-form.js` | 提供全局基础样式和加购交互；`assets/component.js` 是本主题的 Custom Element 基类。 | `src/styles/`、组件脚本；这里没有 Vue 单文件组件运行时。 |
| `config/settings_schema.json`、`config/settings_data.json` | 定义和保存全站主题设置，例如品牌颜色与字体。 | 可持久化的应用外观配置；不是 Pinia 的浏览器状态。 |
| `locales/en.default.json`、`locales/en.default.schema.json` | 分别存店面界面文案和编辑器设置文案。 | `vue-i18n` 语言包；这里通过 Liquid `t` 过滤器读取。 |

### `layout/`：整个网站的外壳

如果 Vue 项目的 `App.vue` 放公共页头、页脚和 `<RouterView>`，这里对应的入口就是 `layout/theme.liquid`。它写出完整 HTML 文档、加载全站样式与脚本，通过 `{{ content_for_layout }}` 放入当前页面正文。`{% sections 'header-group' %}` 和 `{% sections 'footer-group' %}` 放入可编辑的页头页脚组合；组合清单分别保存在 `sections/header-group.json` 和 `sections/footer-group.json`。需要改“所有页面共同的外框、资源入口或页头位置”时先看这里；只改一个商品的营销内容则去模板或 section。

### `templates/`：页面类型和已保存的搭建方案

Vue Router 的路由表会说“访问某个 URL 时显示哪个页面组件”；Shopify 负责把首页、商品页、集合页等请求关联到相应模板。例如本项目的 `templates/index.json` 对应首页，`templates/product.json` 对应商品页，`templates/collection.json` 对应集合页。`product.json` 里的 `sections` 好比页面上已经放好的组件实例，`order` 好比它们在页面中的排列顺序。模板保存的是**页面配置**，不是 Pinia 中随点击实时变化的 state。

做指定商品落地页时，可以建立 `templates/product.campaign.json` 这样的备用商品模板，再把它分配给目标商品；其他商品仍可用默认模板。同一个商品模板会读取当前访问的商品对象，因此不必为每个商品复制一份商品详情组件。与 Vue Router 的区别是：这里没有一个由你维护的 `router/index.ts` 来匹配 URL 并挂载 Vue 组件，路由与模板选择由 Shopify 平台处理。可对照 [Vue Router 的路由视图](https://router.vuejs.org/guide/) 和 Shopify 的 [JSON 模板](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)。

### `sections/`：编辑器里的大模块

这是你提出的“低代码拖拉项”最贴切的目录。`sections/hero.liquid` 定义主视觉如何输出图片、文字和按钮，文件末尾的 `{% schema %}` 决定商家能配置哪些内容。`templates/index.json` 里的 `hero_jVaWmY` 是这个模块在首页的一次使用。Vue 类比：section 文件像 `Hero.vue` 的组件定义，模板里的记录像 `<Hero ... />` 这个实例；但这里的内容由主题编辑器保存，Liquid 在服务端生成初始 HTML。

不是所有 section 都能随手拖入任意页面。它需要适合该模板的 schema 和可添加的预设；例如本项目 `sections/product-information.liquid` 的 `presets` 为空，它作为商品页的必要主区出现在模板中。`sections/header-group.json`、`sections/footer-group.json` 也是这个目录里的 JSON **section group**，是供布局调用的页头页脚组合清单，不是 Liquid section 组件文件。

### `blocks/`：大模块内部的零件

一个 section 可以包含标题、按钮、图片或购买区等更小的可配置部分。比如 `blocks/text.liquid` 是文字块，`blocks/buy-buttons.liquid` 是购买区，`blocks/_product-details.liquid` 组织更深一层商品详情。Vue 类比：它们像子组件和 slot 中的内容；主题编辑器允许商家管理动态 block 的存在和顺序。以下划线开头的 block 是这个主题的内部构件，不意味着它不能有设置。

要区分两种放法：动态 block 由 `{% content_for 'blocks' %}` 输出，商家可以在允许范围内增删和排序；静态 block 由父级指定 `type` 和 `id`，位置固定，但仍可配置。商品图库、详情、数量和加购等结构性部分使用静态 block。改商品购买路径前，先追踪整个嵌套关系，避免只改一层而漏掉变体或表单。

### `snippets/`：可复用的 HTML 片段

Vue 中，你可能把反复使用的展示代码抽成小组件或函数；Liquid 里常用 snippet。`blocks/price.liquid` 调用 `snippets/price.liquid` 输出价格，两个商品信息 section 都调用 `snippets/product-information-content.liquid` 布局。使用 `{% render %}` 时，调用者的局部变量不会自动跑进 snippet，通常需要像传 props 一样显式传入。snippet 没有自己的商家设置面板；它复用现有数据和参数。有些 snippet 专门拥有共享组件样式，渲染它也关系到样式能否随页面送达。

### `assets/`：浏览器拿到的静态资源和交互代码

这里相当于 Vue 项目的 `src/styles/`、图标和浏览器端逻辑，但本主题没有 `.vue` 单文件组件，也没有常见的 Vue 构建入口。`assets/base.css` 是全局基础样式；`assets/component.js` 定义本主题的 Custom Element 基类；`assets/variant-picker.js`、`assets/product-form.js` 处理变体和购买交互。`snippets/scripts.liquid` 决定模块路径如何解析、何时预加载、哪些脚本真正执行。看到 `@theme/component` 时，可以联想到项目里的模块别名，但要检查 import map 和执行入口。

### `config/`：全店主题设置的说明书和已保存值

`config/settings_schema.json` 定义全店设置面板能选什么，例如页面宽度、颜色、字体；`config/settings_data.json` 保存商家当前选了什么。它更像一个可视化系统的全局配置表。Vue 项目可以把设计令牌放在配置文件里读取，但不要把这两个文件类比成 Pinia：商家保存后，Liquid 在下一次渲染时读到配置；它们不是浏览器中的响应式 store。某个主视觉自己的标题则应放在该 section 实例设置中，而不是放入全店配置。

### `locales/`：界面文案和编辑器文案

这与 Vue 项目使用 `vue-i18n` 的语言包最相似。`locales/en.default.json` 提供“加入购物车”“已售罄”等给顾客看的界面文字，Liquid 用 `t` 过滤器读取。`locales/en.default.schema.json` 提供主题编辑器里“图片”“间距”等设置标签。商家给某个商品写的营销标题属于商品或 section 设置，不应写成全店共用的翻译键。

### `docs/` 与缺席的 `schemas/`

`docs/` 是这个仓库的学习文档目录，不参与店面渲染，相当于 Vue 仓库里的项目说明。根目录 `AGENTS.md` 是改主题时要遵守的工程约定。本次仓库中没有 `schemas/` 源目录；遇到 section/block 的 `{% schema %}`，按根目录指南核对该文件是否有外部生成源，在当前这份可运行主题包中通常直接维护 Liquid 文件内的 schema JSON。

### Vue Router 和 KeepAlive 该怎样类比

**Vue Router：**可以帮助你理解“URL 最后显示哪类页面”，但 Shopify 的 URL 与商品资源、模板选择由平台处理。`templates/product.json` 负责商品页内部怎样搭，不负责实现 `/products/:handle` 的路由匹配。`layout/theme.liquid` 的 `content_for_layout` 可以帮助你联想 `<RouterView>` 的页面出口；它插入的是 Shopify 已选模板渲染出的内容。

**KeepAlive：**Vue 的 `<KeepAlive>` 会缓存组件实例，切走再回来时保留组件状态。这个主题没有等价的 KeepAlive 目录或组件。`assets/section-renderer.js` 确实缓存过 **section HTML** 并更新局部 DOM，`assets/section-hydration.js` 也只更新带特定标记的目标以尽量保留已有状态；它们并不保证“离开商品页再返回，原来的商品页组件实例还活着”。因此，开发变体选择或弹窗时，不要把 Vue 的 `onActivated`、`onDeactivated` 经验直接套过来；应按本主题组件的连接、断开与 section 更新生命周期处理。参见 [Vue KeepAlive](https://vuejs.org/guide/built-ins/keep-alive) 和本项目两个资产文件的实现。

再用一句话串起页面：Shopify 根据商品 URL 提供当前 `product` 并选中商品模板；`layout/theme.liquid` 包住模板正文；`templates/product.json` 决定有哪些 section；section 和 block 生成初始 HTML；`assets/*.js` 在浏览器中接管变体选择、加购等后续交互。若 Vue 项目的 `ProductView.vue` 固定写着一套组件树，这里的 JSON 模板还允许商家在主题编辑器里保存每个实例的内容和顺序。

### 页面的内容来自哪里

| 数据 | 例子 | 你通常在哪里修改 | 对应的 Vue 思路 |
| --- | --- | --- | --- |
| 商品资源 | 标题、价格、图片、变体、库存 | Shopify 商品后台 | 路由进入页面后取得的业务数据 |
| 商家配置 | hero 文案、section 间距、block 顺序 | 主题编辑器；结果保存在模板或主题设置数据中 | 页面组件的持久化配置 |
| 浏览器交互状态 | 当前选中的变体、加购反馈、弹窗状态 | Horizon 的 JavaScript 组件 | 客户端组件状态 |

这三类数据不要混用。例如，“旅行咖啡杯”的价格应来自商品及当前变体；落地页主视觉标题可以是该模板实例的可编辑内容；“已加入购物车”的即时反馈应由交互组件处理。

## 四、沿一张商品页读源码

### 第 1 步：找到页面外壳

读 `layout/theme.liquid` 的开头和 `content_for_layout` 附近。`<html>` 上的语言和方向来自 `request.locale`；`request.design_mode` 为真时，会加上 `shopify-design-mode` 类并加载编辑器相关代码。`<head>` 中的 `content_for_header` 由 Shopify 注入；`<main>` 内的 `content_for_layout` 是当前模板内容的落点。页头、页脚则由 `sections 'header-group'` 和 `sections 'footer-group'` 渲染。

读完后，应该能回答：商品页正文从哪一行进入布局？为什么编辑器中的页面可能与普通访问页面有不同样式？

### 第 2 步：读 JSON 模板的结构，而不是把它当 HTML

`templates/product.json` 的顶层 `sections` 定义实例，`order` 决定它们在页面上的顺序。当前商品模板有 `main`（类型为 `product-information`）和一个 `product-recommendations` 实例。`main` 内含媒体图库、商品详情、披露信息等 block；商品详情内又有标题、价格、变体选择、购买按钮和描述。

这里的实例键及 `block_order` 是商家已保存配置的一部分。学习时可以复制出一个备用模板做实验；修改现有模板时，不要随意重命名或删除已有实例 ID、静态 block ID 和设置 ID。文件顶部也提示：主题编辑器可能重新生成模板内容。

**阅读任务：**手写一棵不超过四层的树，标出 `main → product-details → buy-buttons → add-to-cart`，并说明哪个节点负责选择商品变体、哪个节点负责提交购买表单。

### 第 3 步：把 JSON 中的类型映射到 Liquid 文件

`main` 的类型 `product-information` 对应 `sections/product-information.liquid`。这个 section 固定渲染 `_product-media-gallery` 和 `_product-details`，还渲染商家管理的动态 block；然后把捕获的内容交给 `snippets/product-information-content.liquid` 组合布局。后者根据设置决定左右顺序和宽度，并处理商品缺少媒体的情况。

继续读 `blocks/_product-details.liquid`：它渲染自己的动态子 block。再读 `blocks/buy-buttons.liquid`：购买表单保留变体 ID、数量规则、可用状态和提交语义。对商品落地页而言，优先复用这一整套购买路径；不要另写一个只展示价格和按钮的假购买区。

这里可以用 Vue 的“父组件、子组件、slot”理解结构，但要分清两种 block：`{% content_for 'blocks' %}` 读取商家保存的子 block 列表和顺序，类似一个由配置决定内容的 slot；`{% content_for 'block', type: ..., id: ... %}` 把指定类型放在固定结构位置，类似父组件始终渲染的必需子组件。`templates/product.json` 中的 `block_order` 对应商家可排列的部分。`media-gallery`、`product-details`、`quantity`、`add-to-cart` 等静态标记和 ID 则要与 Liquid 中的固定渲染点对应。

商品信息的传递也值得跟一遍。`sections/product-information.liquid` 把当前 `closest.product` 传给媒体图库与详情 block；详情里的标题、价格、变体选择和购买按钮继续读取这个商品上下文。另一个 section `sections/featured-product-information.liquid` 有 `product` 资源选择器，适合在其他页面指定要展示的商品。为某个商品制作其自身的落地页时，通常保留前者的主购买区，避免把商品写死在全站共享组件里。

### 第 4 步：追踪样式和 JavaScript

`snippets/stylesheets.liquid` 显式加载 `assets/base.css`。许多 section、block 和 snippet 还在自身的 `{% stylesheet %}` 中放组件规则；它们的样式能否出现在页面上，与该 Liquid 文件是否参与渲染有关。动态颜色、间距等通常由设置生成 CSS 自定义属性。调整商品区颜色时，先读 `snippets/color-palette.liquid` 和现有 `contrast-override` 用法，再改样式。

`snippets/scripts.liquid` 同时承担模块映射、预加载和执行入口。三者不同：`importmap` 让 `@theme/component` 等路径可解析；`modulepreload` 提前获取模块；真正执行模块仍需要模块脚本或被已执行模块导入。`assets/component.js` 提供组件基类；`assets/product-form.js` 管理购买表单和加购交互。把新模块只写进 importmap，并不会自动运行。

如果你习惯 Vue 的 `ref` 和 `@click`，看到 Horizon 的 `ref="variantId"`、`on:submit="/handleSubmit"` 时会觉得熟悉。这里它们由 `assets/component.js` 的声明式事件与 refs 机制处理，不是 Vue 指令。`<product-form-component>` 是自定义元素；它在 `assets/product-form.js` 中注册，读取表单里的变体 ID，并处理提交结果。读交互代码时，按“Liquid 生成的元素与属性 → 模块是否执行并注册元素 → 组件如何取 refs 和处理事件”三步追踪。

Vue 单页应用往往通过响应式更新来改变局部 DOM。Horizon 中，主题编辑器或商品选择有时会请求新的 section HTML，并由 `assets/section-renderer.js` 更新页面；组件需要在更新后刷新 refs。初次 Liquid 渲染、客户端事件处理、section 重新渲染是三个阶段。调试“首屏正常、切换变体后异常”时，先判断问题发生在哪个阶段。

### 第 5 步：理解商家内容与界面文案

商品标题、描述和图片属于商品资源；营销文案、图片、链接等可由 section 或 block 设置持有；“加入购物车”“已售罄”这类界面文案应从 `locales/en.default.json` 通过 `t` 过滤器读取。设置面板中的标签和说明放在 `locales/en.default.schema.json`，schema 里使用 `t:` 键。商家内容与界面文案分开，才能让落地页既可编辑又可翻译。

### 用标题、价格和按钮做一次完整追踪

假设你要弄清商品页购买区的一行内容从何而来，可以按下面顺序读，不必先通读整个仓库：

1. 在 `templates/product.json` 找到 `main`、`product-details`、标题与价格 block、`variant-picker` 和 `buy-buttons`。先记录这些实例的 `type` 与顺序。
2. 打开 `sections/product-information.liquid`，确认它怎样渲染静态媒体图库与详情，再打开 `blocks/_product-details.liquid`，确认动态子 block 在哪里输出。
3. 标题来自当前商品；价格由 `blocks/price.liquid` 取得当前变体，再交给 `snippets/price.liquid` 格式化。这个分工类似 Vue 中“父组件拿业务数据，展示子组件负责格式”。
4. `blocks/variant-picker.liquid` 渲染选择界面；`blocks/buy-buttons.liquid` 输出真正的商品表单及隐藏的变体 ID。`assets/variant-picker.js` 和 `assets/product-form.js` 分别参与选择与提交交互。
5. 如果只想改视觉排列，先调整模板或 block 设置。如果要改价格格式，先追到 `snippets/price.liquid` 及货币设置；如果要改提交行为，必须检查购买表单、事件与购物车消费者。

这条追踪方法也适用于首页：从 `templates/index.json` 的 `hero` 实例开始，进入 `sections/hero.liquid`，再检查它接受的 block、设置与媒体样式。它能帮你区分“换文案和顺序”与“改共享组件逻辑”两种任务。

### 需求来了，先判断该改哪一层

| 想实现的变化 | 优先查看 | Vue 项目里的近似思路 |
| --- | --- | --- |
| 只给某个商品换页面布局 | 备用商品模板及其 section 实例 | 为特定路由提供不同的页面组合 |
| 让商家能编辑一段营销文案 | 当前 section/block 的 schema 与模板配置 | 给页面组件增加可配置内容 |
| 多个页面重复使用同一种展示 | 现有 snippet、block 或 section | 抽取可复用组件 |
| 改所有商品的全局品牌颜色 | `config/settings_schema.json` 和颜色令牌相关 snippet | 修改全局设计配置 |
| 改“已售罄”等系统提示 | `locales/` 和使用该翻译键的 Liquid | 调整 i18n 文案 |
| 用户选择变体后要即时更新 | 已有变体事件、Custom Element、section 更新路径 | 修改客户端交互状态 |

选择文件时先缩小影响范围：一件商品的营销布局放进备用模板实例；所有商品共享的购买逻辑留在原有组件；商家应能改的内容通过设置暴露。这样能避免为了一个落地页改动全部商品页。

## 五、推荐的学习顺序

| 阶段 | 学习内容 | 完成标志 |
| --- | --- | --- |
| 1 | `layout/theme.liquid`、首页与商品 JSON 模板、Liquid 基础语法 | 能说清 URL 如何对应模板，模板如何进入布局 |
| 2 | 商品详情 section、静态与动态 block、`render` 参数 | 能画出商品详情的组件树，找到价格与购买按钮的所有者 |
| 3 | schema 设置、预设、翻译和商家内容 | 能加一个可编辑设置，并在空值时合理隐藏内容 |
| 4 | CSS 归属、颜色令牌、组件脚本与模块入口 | 能判断某条样式或脚本为什么出现在商品页 |
| 5 | 备用商品模板与落地页组合 | 只让指定商品使用新页面，且正常购买和预览 |

每阶段用同一个方法学习：从页面上选一个可见元素，定位模板中的实例，找到渲染它的 Liquid 文件，再追踪设置、样式和交互；最后在开发主题里改变一个设置，观察渲染结果。

常用定位命令（在主题根目录运行）：

```sh
rg -n "content_for_layout|sections 'header-group'" layout/theme.liquid
rg -n '"type": "product-information"|"type": "buy-buttons"' templates/product.json
rg -n "content_for 'block'|content_for 'blocks'" sections/product-information.liquid blocks/_product-details.liquid
rg -n 'product-form-component|variantId' blocks/buy-buttons.liquid assets/product-form.js
```

## 六、实战练习

练习按难度排列。每题先保存原文件副本或在版本控制中建立提交，再开始编辑。创建新文件前先搜索是否已有承担相同职责的 section、block、snippet 或设置。

### 练习 1：调整首页首屏，熟悉模板与编辑器

**目标：**把首页首屏改成一张明确推广某个商品的横幅，包含标题、简短说明、图片和商品链接。

**入口：**`templates/index.json`、`sections/hero.liquid`，以及其嵌套 text/button block。优先在主题编辑器中配置，观察 `templates/index.json` 的变化。

**验收：**标题和按钮在桌面及窄屏都可读；按钮进入正确商品；没有直接把商品 URL 写死在 `sections/hero.liquid` 中；首页以外的页面不受影响。

### 练习 2：重排商品详情，理解嵌套 block

**目标：**在实验用的备用商品模板里，让价格和购买按钮更靠近商品标题，把较长的商品描述放到购买区之后，并添加一条可由商家编辑的短卖点。

**入口：**先检查 `templates/product.json` 的 `product-details` 子树，再看 `blocks/_product-details.liquid`、`blocks/text.liquid` 和 `blocks/buy-buttons.liquid`。在主题编辑器中创建实验模板或复制模板进行练习，保留已有静态 block 的类型和 ID。

**验收：**调整只作用于实验模板；变体、数量、已售罄状态和加购都正常；短卖点留空时没有空白占位；键盘顺序与视觉顺序一致。

### 练习 3：制作可复用的商品卖点区

**目标：**在商品详情下方展示 2～4 条卖点，每条包含简短标题和说明。商家能够修改内容、调整顺序和删除条目。

**入口：**先评估现有 `sections/section.liquid`、`blocks/group.liquid`、`blocks/text.liquid` 能否完成需求。如果现有组合无法满足，再增加专门的 section 和 theme block；把内容放在 block 设置中，把重复布局的 CSS 放在渲染它的 Liquid 文件中。

**验收：**空内容不生成无意义标签；多条卖点可重排；长标题不撑破布局；桌面、手机和 RTL 方向都可读；设置面板文案使用 schema 翻译键；没有硬编码仅对某个商品有效的文字。

### 练习 4：为指定商品制作完整落地页

**场景：**选择店铺中的一个商品，例如“旅行咖啡杯”。目标页面按“主视觉 → 核心卖点 → 购买区 → 场景介绍 → 常见问题 → 相关推荐”组织。其他商品继续使用默认商品页。

**建议路径：**创建备用商品模板 `templates/product.campaign.json`，保留商品页 `main` 的 `product-information` 购买结构；通过模板配置加入现有 `hero`、`media-with-content`、商品卖点区和相关推荐。营销文字和图片放入该模板所用的 section/block 设置，不要写入全站共用的 Liquid 文件。最后在 Shopify 商品后台把备用模板分配给目标商品。Shopify 的[备用模板文档](https://shopify.dev/docs/storefronts/themes/architecture/templates/alternate-templates)说明了 `product.<名称>.json` 的命名、分配和预览方式。

**实施顺序：**

1. 先选一个测试商品，记录它是否有多个变体、是否存在售罄变体、有哪些图片。准备真实的卖点、场景图片与常见问题；不要用不符合商品事实的占位宣传语验收。
2. 通过主题编辑器创建商品备用模板，或以 `templates/product.json` 为基础创建 `templates/product.campaign.json`。保留 `main` 中的必要购买组件及静态 block 身份；让新增营销区域拥有各自独立的 section 实例键。
3. 按页面草案放置各 section。Vue 视角下，这是调整某个页面的组件树；Horizon 视角下，实际修改的是 JSON 模板的 `sections`、`order` 和各层设置。先使用现有 section 的预设，再决定是否需要练习 3 的新组件。
4. 把每段营销内容填写在对应实例的设置中。主视觉可以由商家选择图片和链接；商品标题、变体、价格仍读取当前商品。检查空内容时的页面表现。
5. 在主题编辑器预览目标商品，再按店铺可用的模板分配流程把备用模板应用到该商品；另开一个普通商品对照默认模板。不要只凭 `?view=campaign` 的临时预览判断实际分配是否完成。
6. 用有货和售罄变体完成购买路径测试，然后检查窄屏、长文案、键盘与 RTL。记录发现的问题及对应源文件，逐一修正。

**页面内容草案：**

| 区域 | 内容任务 | 现有实现线索 |
| --- | --- | --- |
| 主视觉 | 一句价值主张、使用场景图片、通往购买区的明确入口 | `sections/hero.liquid` |
| 卖点 | 2～4 个可验证的产品优势 | 练习 3 的卖点区或现有通用组件 |
| 购买区 | 当前商品图片、标题、价格、变体、数量、加购 | `sections/product-information.liquid` |
| 场景介绍 | 图片和短文，说明商品怎样使用 | `sections/media-with-content.liquid` |
| 常见问题 | 材质、保养、配送等商品实际信息 | 商品详情中的 disclosures block |
| 相关推荐 | 引导到其他合适商品 | `sections/product-recommendations.liquid` |

**验收：**只有指定商品使用新模板；页面里只有一套主要购买表单；变体选择后价格、库存状态和提交结果正确；无图片和已售罄状态有合理呈现；桌面与手机端布局清晰；编辑器内修改内容后页面更新；链接、焦点、翻译和 RTL 不回退。

### 练习 5：加一个随变体变化的提示（进阶）

**目标：**如果目标商品的不同变体有不同库存或售卖说明，让购买区附近的提示随变体切换，并在切换后由一个局部状态区域向屏幕阅读器播报。

**入口：**先读 `blocks/variant-picker.liquid`、`assets/variant-picker.js`、`blocks/buy-buttons.liquid`、`assets/product-form.js` 和现有商品选择事件的定义及监听者。复用主题的 `Component`、refs 和事件契约；不要另起一套变体 ID 或加购表单。

**验收：**首次渲染、连续快速切换、售罄变体、键盘选择、局部 section 更新后状态一致；播报不重复；脚本加载较慢时，原有商品购买路径仍可用。

## 七、如何验证练习成果

本地主题根目录可以运行：

```sh
shopify theme check
shopify theme dev --store your-store.myshopify.com
```

第二个命令需要可访问的 Shopify 店铺及相应权限；它会创建用于预览的开发主题。先在开发主题中检查桌面和窄屏，再在主题编辑器里调整设置。对商品页至少测试：有货、售罄、多变体、无媒体、长标题、空卖点、加购失败或慢网络。对于交互题，再测试键盘、焦点、屏幕阅读器反馈和重复 section 渲染。相关命令和开发主题行为见 Shopify 的 [主题 CLI 文档](https://shopify.dev/docs/storefronts/themes/tools/cli) 与 [Theme Check 文档](https://shopify.dev/docs/storefronts/themes/tools/theme-check)。

交付落地页时，建议保留三样证据：目标商品与普通商品的预览链接、手机与桌面的截图、Theme Check 结果。这样可以证明页面既达到了营销目标，也没有破坏共享商品购买流程。

## 八、遇到问题时从哪里查

- 不知道元素由谁渲染：先在 `templates/*.json` 搜索 section/block 的 `type`，再找同名 Liquid 文件。
- 设置在编辑器中不出现：核对 `{% schema %}` 中的设置 ID、`visible_if`、预设和对应的 `t:` 翻译键。
- CSS 写了却不生效：确认规则所在的 Liquid 文件在当前页面实际渲染，或检查 `assets/base.css` 是否通过 `snippets/stylesheets.liquid` 加载。
- 模块映射存在却没有交互：检查 `snippets/scripts.liquid` 中是否有执行路径，并确认自定义元素注册。
- 加购异常：沿 `blocks/buy-buttons.liquid → assets/product-form.js` 检查变体 ID、数量规则和事件；先恢复共享购买路径，再定位新增代码。
- 不确定 Shopify 平台语法：对照官方 [Liquid 参考](https://shopify.dev/docs/api/liquid)、[主题 block 文档](https://shopify.dev/docs/storefronts/themes/architecture/blocks) 和本项目的 `AGENTS.md`。
