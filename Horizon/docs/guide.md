# Shopify 前端 / 全栈 学习攻略（2026 版）


## 一、岗位要求对标（2026 国内真实 JD 拆解）

国内 Shopify 岗位大致分两层，薪资和竞争密度差异明显：

### 1. Shopify 前端（主题开发岗）—— 保底线，岗位最多，门槛最低
| 必考项 | 具体内容 |
|---|---|
| 核心栈 | Liquid、Online Store 2.0、Sections / Blocks / Schema、Metafields |
| 前端硬功 | HTML5、CSS3、JavaScript（含 ES6+）、SCSS、响应式、Figma 还原 |
| 工具链 | Shopify CLI（主题开发）、Git、本地热更新、主题打包/发布 |
| 交互与性能 | 变体联动、购物车 AJAX、Core Web Vitals（LCP/CLS/FID）、图片优化 |
| 业务加分 | 埋点（GA4 / Meta Pixel）、CRO 转化优化、多币种多语言 |

> **真实 JD 佐证**：深圳南山 Shopify 前端 2.5-2.6 万/月（要求 2 年+ Shopify 经验 + Liquid）；猎聘 Shopify 前端 11-18k·13薪；绿联科技高级前端(shopify) 要求 Liquid/Theme/Storefront API/Section/Block；丝棠 BOSS 直聘要求 Shopify 2.0 模板 API + Schema + Liquid + SCSS。

### 2. Shopify 全栈（App / Plus / 无头岗）—— 溢价高，竞争更小，你的主攻加分项
| 方向 | 具体内容 |
|---|---|
| 基础（含前端全部） | 上方所有 + GraphQL（Admin + Storefront API） |
| App 开发 | Admin UI Extension、Checkout Extension、Webhook、OAuth 授权 |
| 逻辑拓展 | **Shopify Functions**（购物车校验/折扣/运费规则，重点，Scripts 已废弃） |
| 无头架构 | Hydrogen + Oxygen（Remix 底层）、Storefront GraphQL |
| 后端语言 | Node / Ruby on Rails / Rust（部分 JD 要求，Rails 偏后端） |
| 平台工程 | 每季度 API 版本管控、速率限制处理、多环境 |

> **真实 JD 佐证**：猎聘 Shopify 开发工程师要求精通 Liquid、HTML、CSS、JS、Ruby on Rails、Rust，含主题开发+插件开发+定制功能二次开发；丝棠科技要求 Plus 版搭建、多货币/多语言、PayPal/Stripe/物流 DHL/FedEx API 对接、Shopify API/GraphQL 集成 CRM/ERP；耀爱珠宝 Shopify 全栈要求 Liquid + OS2.0 组件化布局。

---

## 二、你的定位与策略

**你的核心优势（不用重学，直接变现）**：
- 7 年前端：HTML/CSS/JS/TS/React/Git、工程化、性能优化、调试能力全部现成
- 你缺的只是 **Shopify 平台专属规则 + 生态 API**，不是前端基础

**核心风险（避免踩坑）**：
- 很多老教程还在讲 OS 1.0、Shopify Scripts，2026 面试会直接扣分
- 全程只学 **Online Store 2.0 + Functions + Extension** 这套 2026 标准栈

**总体策略**：
> 以 **Shopify 前端主题开发作为保底就业线**，同步推进 **App / 无头能力**，面试可同时投两类岗位。简历主打「7 年前端 + Shopify 独立站定制开发」，明确与套模板选手区分开。

---

## 三、整体时间规划（现在 → 次年 3 月，约 4 个月）

```mermaid
gantt
    title Shopify 学习路线（4 个月）
    dateFormat  YYYY-MM-DD
    section 阶段1
    生态熟悉+Liquid重修+OS2.0主题体系      :a1, 2026-11-05, 30d
    section 阶段2
    API+交互+性能+业务工程化               :a2, after a1, 30d
    section 阶段3
    全栈进阶+3个作品集项目+简历            :a3, after a2, 30d
    section 阶段4
    面试冲刺+投递+复盘                    :a4, after a3, 30d
```

| 阶段 | 主题 | 核心产出 | 达标线 |
|---|---|---|---|
| 第 1 个月 | 生态 + Liquid + OS2.0 主题体系 | 保底核心 | 能独立写 Section + Block + Schema + Metafield 闭环 |
| 第 2 个月 | API / 交互 / 性能 / 埋点 / CRO | 拉开差距 | 会用 GraphQL，懂 Storefront vs Admin 边界 |
| 第 3 个月 | 全栈进阶 + 作品集 + 简历 | 冲刺高薪 | 3 个项目落地 + 简历定稿 |
| 第 4 个月 | 面试冲刺 + 投递 + 复盘 | 拿到 offer | 刷完高频题 + 完成投递 |

> **每日建议**：工作日 1.5～2.5h，周末整块 4～6h。**优先实操，拒绝纯看文档不写代码。**

---

## 四、阶段 1｜第 1 个月：Online Store 2.0 主题体系 + Liquid 重修

**目标**：看懂 Dawn 源码、独立新建 Section+Block+Schema、熟练 Metafield 读写、CLI 本地开发流，能交付商业主题需求。

> **注意**：Dawn 是官方默认 OS2.0 主题，所有面试必问。**不要看老 Debut 等旧模板。**

### 知识点清单（按岗位权重排序）
1. **Shopify Partner 账号、开发店铺创建、店铺权限、主题版本、API 版本概念**（每季度更新，面试必考版本意识）
2. **Liquid 核心**：对象、标签、过滤器、作用域、escape 安全、渲染生命周期
   - 高频对象：`product / variant / collection / cart / customer / page`
   - 重点：`{% schema %}`、`{% stylesheet %}`、`{% javascript %}` 内联资源（OS2.0 特性）
3. **OS2.0 架构（面试第一大题）**
   - JSON 模板（templates/*.json）、Sections、Blocks、Snippets、Layout、Assets、Locales、Config
   - Section 和 Block 的区别、Block 重复配置、预设 preset、settings 类型（text/select/image/metafield）
4. **Metafields**：定义（后台自定义数据）、namespace&key、Liquid 读取、Metafield picker 在 schema 里绑定
5. **Shopify CLI（theme）**：本地开发、热更、git 分支管理、主题打包、预览、发布（淘汰老 ThemeKit）
6. **主题内 JS**：theme.liquid 全局 JS、section 隔离 JS、变体切换、购物车 AJAX、表单提交、弹窗
7. **基础 CRO 与转化常识**：LCP、CLS、FID，图片响应式、CDN、懒加载、Shopify Image CDN 尺寸规范

### 实操任务（必须写进作品集）
1. 拉取 Dawn，跑通 CLI 本地开发环境，看懂目录结构
2. 自建【FAQ 可折叠模块 Section】，支持后台拖拽新增多条 Block（FAQ 条目）
3. 自建【产品附加信息模块】，读取产品 Metafield（材质、质保、报关参数），后台填值前端渲染
4. 做商品变体联动：颜色选择、库存提示、价格切换，纯主题 JS 实现，不依赖第三方 app

### 避坑重点（面试高频踩分点）
- ❌ 不要停留在后台可视化拖拽改设置 —— 面试官一眼区分套模板和开发
- ❌ 不要学 OS1.0 旧 section 写法 —— 现在所有公司要求 OS2.0 JSON 模板

---

## 五、阶段 2｜第 2 个月：API、交互、性能、业务工程化

**目标**：熟练 GraphQL，区分 Storefront / Admin API 使用边界；能做前端动态数据、埋点、页面速度优化，看懂商家业务诉求。

> 很多只会 Liquid 的人卡在这一关：只会渲染后台预先填好的数据，不会主动拉取、修改数据。

### 知识点清单
1. **GraphQL 基础**（不用精通复杂 Graph，但 schema、query/mutation、变量、分页、速率限制必须懂）
   - ✅ **Storefront API**：公开安全，前端/无头站拉商品、分类、购物车（客户侧）
   - ✅ **Admin API**：商家权限，读写订单、客户、库存、批量改 Metafield（后端/App 使用，**严禁前端直接暴露 Admin token，面试送命题**）
2. **Metafields 进阶**：通过 Admin GraphQL 批量写入、迁移、Bulk 操作
3. **购物车逻辑**：Cart AJAX、Storefront Cart mutation、购物车更新、优惠码、运费展示
4. **埋点体系**：GA4、Meta Pixel、TikTok Pixel，主题内埋点、事件触发（add_to_cart、view_item、purchase）、dataLayer
5. **性能优化实战**：LCP 优化、图片、字体、JS 拆分、减少第三方 App 阻塞、Lighthouse 审计（国内 DTC 品牌非常看重）
6. **多币种、多市场、国际化**：locales、价格格式化、GDPR Cookie 同意弹窗

### 实操任务
1. 写 Storefront GraphQL 查询：商品列表筛选、分页、变体查询，在自定义 section 里动态渲染
2. 做一个落地页 Landing Page（广告页）：Cookie 合规、Pixel 埋点、转化按钮、Lighthouse 90+
3. 脚本（Node）通过 Admin GraphQL 批量给商品写入 Metafield（演示时说明 token 放后端，前端不碰 Admin）

### 面试高频题
- Storefront API 和 Admin API 区别？什么时候用哪个？为什么前端不能直接用 Admin API？
- 店铺 LCP 慢怎么排查、怎么优化 Shopify 页面？
- Metafield 和普通产品属性区别？什么时候用 Metafield？

---

## 六、阶段 3｜第 3 个月：全栈进阶 + 作品集 + 简历

> **重点提醒**：**Shopify Scripts 彻底废弃**，2026 面试问结账自定义，标准答案是 **Shopify Functions**，说 Scripts 直接减分。

### 知识点清单
1. Shopify CLI App 脚手架，OAuth 授权流程，Ngrok 本地调试 webhook
2. **Admin UI Extension**：在商家后台（商品页/订单页）嵌入自定义面板（React + Polaris 组件库）
3. **Checkout Extensibility**：结账页 UI 扩展（Plus 商家可用，普通店铺结账高度锁定，不能随便改）
4. **Shopify Functions（重中之重）**：JS/Rust，购物车校验、折扣逻辑、运费规则、支付规则；在 Shopify 服务器运行，不是前端 JS
5. **Webhook**：订单创建、库存变更、产品更新，事件订阅、幂等处理、重试、防重复（对接 ERP、物流、邮件必备）
6. **Hydrogen + Oxygen**：官方无头框架（Remix 底层，React），无头独立站架构；何时选无头，何时原生主题
7. **Polaris**：Shopify 官方后台组件库，写 Admin 扩展必用
8. **平台边界认知（超级高频）**：普通店铺结账哪些不能改？Plus 才有哪些能力？B2B 套件能力？

### 作品集 3 个项目（简历核心）
> 原则：**每个项目写清楚业务价值、技术选型、解决了什么商家痛点，不要只放好看页面。**

1. **项目 A（主题 OS2.0，保底）**：定制 DTC 单品落地站，自定义 Section 组件库、Metafield 商品参数、Pixel 埋点、Lighthouse 性能优化（前端岗主打）
2. **项目 B（Admin 扩展 + Webhook，进阶）**：后台商品辅助面板，Admin UI Extension，批量录入报关元字段，订单 webhook 推送消息到飞书（全栈亮点）
3. **项目 C（Hydrogen 无头 Demo，加分）**：Hydrogen + Oxygen 极简商品站，Storefront API，自定义购物车，对比原生主题的优缺点（冲击高级岗）

> 可选小 Demo：一个极简 Shopify Function（如自定义运费规则），放 GitHub 面试可演示。

### 输出交付
- GitHub：每个项目有 README、截图、演示开发店铺链接
- 简历定稿：区分两段方向【Shopify 主题开发能力】【Shopify App/无头全栈能力】，把 7 年前端经验与 Shopify 做衔接

---

## 七、阶段 4｜第 4 个月：面试冲刺 + 投递 + 复盘

### 刷题方向（国内 agency / DTC 真实面试题，按优先级）
1. **OS2.0 架构**：Section / Block / JSON 模板 / Schema
2. **Liquid**：渲染规则、过滤器、安全转义、循环、条件
3. **Metafields**：使用场景、schema 绑定、读写方式
4. **API 区分**：Storefront vs Admin、权限、token 安全、速率限制
5. **性能**：Core Web Vitals，Shopify 页面慢的常见元凶（第三方插件、大图、字体、阻塞 JS）
6. **平台边界**：结账限制、Plus 能力、Scripts vs Shopify Functions
7. **Webhook**：幂等、重试、什么时候用
8. **业务题（非常多）**：商家要做 XX 功能，能否原生主题实现？要不要上 App/Function？成本怎么评估？（agency 最爱问，考察不是只会写代码，懂交付边界）
9. **工程**：CLI、Git、多环境、版本升级、API 弃用迁移风险

### 投递策略
1. 优先：深圳、广州、厦门、杭州跨境 agency Shopify 前端；DTC 品牌独立站团队
2. 岗位关键词：Shopify 开发、Shopify 主题开发、独立站前端、Shopify 全栈、Hydrogen 开发
3. 投递顺序：先投一批小公司/外包 agency 练面试，再冲品牌、高薪岗
4. 副业备选：同步接单（主题定制、Section 开发、小扩展），面试时作为加分

---

## 八、简历话术参考（适配 7 年前端转 Shopify）

> 有 7 年 Web 前端开发经验，熟练 HTML/CSS/JS/React/TS/工程化与性能优化；深耕 Shopify Online Store 2.0 生态，熟练 Liquid、Sections/Blocks、Metafields、Shopify CLI、GraphQL Storefront/Admin API；具备 Shopify Admin 扩展、Webhook、Shopify Functions、Hydrogen 无头站开发实战经验，熟悉跨境独立站 CRO、埋点、Core Web Vitals 优化，可独立承接主题定制、App 扩展、无头站项目，熟悉 Shopify 平台边界与 Plus 能力。

---

## 九、避坑清单（踩了直接面试翻车）

1. **不要把 Pagefly、Shogun 这种可视化页面构建器当成核心能力** —— 面试官要纯代码开发
2. **不要说「可以随便改结账页」** —— 普通店铺结账是封闭的，只有 Plus + Checkout Extension + Functions 才能扩展
3. **不要混淆 Admin 和 Storefront token 安全** —— 不要写前端直接请求 Admin API 的 demo
4. **不要停留在老 Scripts** —— 所有结账逻辑改造统一说 Shopify Functions
5. **英文文档是主力** —— Shopify 国内教程参差不齐，很多是过时 OS1.0 内容

---

## 十、配套资源清单

| 类别 | 资源 | 用途 |
|---|---|---|
| 主文档 | shopify.dev | 唯一权威，所有 API、CLI、Extension、Function |
| 模板源码 | Dawn | 官方默认主题，OS2.0 学习范本 |
| 工具 | Shopify CLI、GraphiQL | 本地开发 + GraphQL playground |
| 工具 | Lighthouse | Core Web Vitals 审计 |
| 工具 | Ngrok | webhook / App 本地调试 |
| 组件 | @shopify/polaris | 后台扩展 UI |
| 框架 | Hydrogen | 无头站 |

---

## 十一、每周任务表（可选精进版）

> 如需更细粒度，可在此追加 **每周精确到产出的任务清单**（阶段 1-4 各自拆 4 周）。
> 当前攻略已给出各阶段的「知识点 + 实操 + 达标线」，可直接作为执行依据。
