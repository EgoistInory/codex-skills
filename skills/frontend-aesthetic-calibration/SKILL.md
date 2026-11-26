---
name: frontend-aesthetic-calibration
description: >-
  Elevate mediocre or utilitarian frontend UIs to flagship, high-taste, domain-authentic web
  experiences through an adaptive aesthetic calibration workflow. Use when the user says a page
  looks generic/plain, wants "high-end / old-money / flagship platform" polish, shares a design
  template or showcase URL to reference, or needs holistic UI/UX direction (palette, typography,
  layout rhythm, micro-motion, DESIGN.md). Automatically decides whether to directly prescribe a
  high-confidence design system for speed or actively browse template aggregators and live sites
  to extract and critically adapt real visual DNA.
---

# Frontend Aesthetic Calibration（前端整体审美调教与高级感重构指南）

本技能用于解决“**功能数据齐全，但页面审美平庸、工程味重、像通用 AI 模板**”的问题，将前端界面系统性拉升至**高辨识度、契合业务气质的旗舰级大平台体感**。

---

## 一、 核心决策闸门：何时直接出方案，何时必须实地调研站点？

在动笔写 CSS / HTML 之前，先执行 **10 秒决策分流**，平衡“交付效率”与“审美上限”：

### 路径 A：高自信直出模式（优先效率）
满足以下**全部**条件时，无需耗费时间浏览外部网站，直接给出完整美学调教方向、落地 `DESIGN.md` 并重构代码：
1. 目标视觉风格属于**明确且已高度熟知的成熟体系**（例如：明确要求 Linear 极简暗黑、Swiss 网格、Apple Cupertino HIG、经典私行/档案馆风格、或用户已提供完整色板与参考规范）；
2. 当前需求属于**局部视觉打磨、常规后台美化或中等精细度迭代**，不要求从零发掘惊艳的跨界参考样本；
3. 模型对配色 Token、字体搭配、空间留白与交互容器具备**高把握度**，能够确保产出明显超越通用 SaaS 卡片模板。

### 路径 B：主动实地调研模式（突破平庸上限）
只要命中以下**任一**条件，**必须主动启动浏览器或联网检索**，实地打开具体参考站点或高质量设计模板聚合站截图观摩、提取真实视觉 DNA 后再动工：
1. **用户反馈审美平庸但未指明具体参考站点**：如“太普通了 / 像开发面板 / 想要高级感、老钱感、大平台体感”，模型应主动思考并打开优质模板聚合站调研适配风格的真实案例；
2. **用户指定了具体参考链接或模板**：必须实地打开其 Live Demo 查看真实渲染效果与动效，**并合理怀疑用户所选模板是否是当前业务场景的最优解**——主动在同一聚合站或同类站点中横向再看 2–3 个候选模板，比较后决定直接借鉴或跨模板融合；
3. **高质感/强领域辨识度场景**：如司法存证、私行理财、医疗仪器、高端消费、旗舰级控制台等，仅凭脑补容易滑向“圆角灰阴影卡片 + 亮蓝紫渐变”的 AI 塑料感。

#### 常用高质量参考聚合站（按需主动查阅，不局限于以下列表）
- **Vibe Coding / 现代应用模板库**：`vibefather.ai/templates`（按 Dashboard / Finance / Swiss / Internal Tools / Editorial 分类，含 Live Demo 与 `DESIGN.md`）
- **前沿 AI 模型网页竞技场与案例库**：`designarena.ai`、`arena.ai`（WebDev Arena）、`open-design.ai`
- **设计系统与 `DESIGN.md` 目录**：GitHub `awesome-design-md`、`designmd.ai`、`getdesign.md`
- **高审美真实站点灵感库**：`a1.gallery`、`curated.design`、`aiwebsitegallery.com`

---

## 二、 批判性选型原则（合理怀疑，拒绝盲目照搬）

找到参考模板后，必须先回答 3 个问题再动代码：
1. **气质是否匹配业务本质？**
   - 例：电商后台模板（冷灰 + 亮靛蓝）虽然清爽，但用于“司法存证/金融风控/长期监测”会显得轻飘；此时应果断提出异议，转向更契合的“私行档案/深森林绿+象牙白衬线”或“精密仪器”母版。
2. **能否“跨模板取长补短”？**
   - 视觉骨架取 A（如深色侧栏 + 象牙纸画布 + 衬线数字 + 统一标尺指标带），交互容器取 B（如点击表格行平滑滑出右侧 470px 检验抽屉 + `<=320ms` 动效纪律），状态可视化取 C（如高对比度健康度/时间分布图）。
3. **前后端是否真正协同？**
   - 高级感不是空壳皮肤：必须确保动效、图表、抽屉、筛选、寻址、导出都与后端真实接口深度联动（例如音频/视频波形点击寻址需后端支持 HTTP `206 Partial Content`）。

---

## 三、 高级感 5 维设计 DNA 提炼清单

无论走路径 A 还是路径 B，落地前必须明确以下 5 维参数并写入项目根目录 `DESIGN.md`：

1. **克制色彩系统（90/10 法则 + 双主题配对）**
   - 用温润中性底色 + `1px` 极细装订线取代廉价重阴影；
   - 严格收敛为 **1 个主品牌色 + 1 个关键聚焦底色 + 语义弱饱和状态胶囊**；
   - 配套低眩光深色模式，并声明 `color-scheme: light / dark` 让原生 `<audio>`、`<select>` 与滚动条自然融入暗色。
2. **拉开层级的排版（Editorial Typography）**
   - 善用**衬线体（Serif）展示标题与核心 KPI 大数字**搭配**干净无衬线 UI 正文**及 **`tabular-nums` 等宽数据/时间/哈希**，瞬间拉开与普通后台的档次差；
   - 所有徽章、按钮、表头强制 `white-space: nowrap`，长 ID 截断并保留 `title` 悬浮全称。
3. **呼吸感与结构节奏（Layout Rhythm）**
   - 采用 `8px` 基准网格、充足外边距（`28px–32px`）与卡片内边距（`20px–24px`）；
   - 用**统一 `1px` 分隔的水平指标带**（并对最核心指标施加柔色聚焦底）替代 4 张孤立漂浮的普通卡片；
   - 用 **SVG 环形图 / 平滑面积图 / 精密示波图** 替代单调的文本列表。
4. **大平台交互容器（Flagship Interaction）**
   - 固定窄侧边栏（`232–240px`）+ 清爽 `64px` 顶栏；
   - **滑出式右侧详情抽屉（Slide-Over Drawer）**：点击列表/表格行直接在当前上下文检验详情与操作，减少跳页打断；
   - 面向高频操作工具提供 `Ctrl+K` / `⌘K` 全局快捷命令面板。
5. **办公级克制动效（`<=320ms`）**
   - 视图切换 `240ms cubic-bezier(0.22, 0.61, 0.36, 1)` 轻浮淡入（`6px`）；
   - 抽屉滑出 `320ms cubic-bezier(0.65, 0, 0.35, 1)`；
   - 必须响应 `@media (prefers-reduced-motion: reduce)`；禁用无意义的全屏炫光或缓慢入场动画。

---

## 四、 交付与视觉验收闭环

1. **先写 `DESIGN.md`，再改代码**：将 5 维 Token 与布局契约沉淀在仓库根目录，便于人机长期维护。
2. **真机浏览器双分辨率、双主题验收**：
   - 至少在 `1440×900` 与 `1280×800` 下检查明暗双主题截图；
   - 逐项核查：零横向滚动条与列截断、零按钮/徽章异常折行、零 404（含 Favicon）、零控制台报错、抽屉/弹窗/表单与后端接口真实联动通过。
3. **视觉自审（Chanel 法则）**：验收截图时主动审视“哪里还像廉价开发面板”，删掉多余边框、多余文字标签与冗余装饰，把视觉焦点留给最核心的数据与操作。
