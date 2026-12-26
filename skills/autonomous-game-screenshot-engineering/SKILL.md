---
name: autonomous-game-screenshot-engineering
description: >-
  End-to-end autonomous engineering methodology for analyzing, triaging, visually
  calibrating, implementing, and verifying PC or Mobile game screenshot and asset-capture
  automation from real lossless frames, raw unannotated screenshot folders, cloud devices,
  or live desktop clients. Use when onboarding a new game automation project, translating a
  product screenshot spec into spec-ordered zero-omission automation code, performing
  autonomous fast-track vs. hybrid hub-and-spoke live repair, recording 9-verb cross-platform
  interaction provenance, running cross-frame template conflict audits, or building offline
  MockDevice replay verification suites.
---

# Autonomous Game Screenshot Engineering（全栈游戏截图自动化专家闭环方法论）

本技能沉淀顶级全栈游戏自动化与视觉算法研发专家的端到端实战方法论：在充分理解目标工程架构的前提下，结合**产品截图文档、本地实机无损帧（规范会话或无标注毛原图）、云手机设备或本地端游环境**，由 AI 全自主完成分诊、界面归一化、像素级视觉标定、跨领域最优方案选型、高复用工程落地与多层闭环验证，做到**契约严对齐、资产零漏截、坐标有实证、交互可溯源、上线可回溯**。

---

## 核心工程心智（Expert Mindset）

1. **先归一化，再采图（Normalize Before Calibrating）**：严禁在未统一的窗口大小、画质或 UI 缩放下硬编码坐标；必须先通过脚本把客户端归一化到标准规格（如 `16:9` 全屏窗口 `1920x1080` 或标准云机分辨率）再进入业务截图。
2. **职责边界清晰（Capture ≠ Recognition）**：自动化脚本的核心职责是**稳定导航、触发二级浮窗/翻页、保证资产零漏截**；严禁把下游 OCR 资产估值、属性解析、打码拼图等业务判断塞进采集脚本（除非是进入下一级截图所必需的导航/状态判定）。
3. **像素实证，拒绝盲猜（Empirical Pixels Over Guesswork）**：所有坐标、裁剪框、滚动步长和模板图必须来自真实 1:1 归一化帧的网格测量与跨帧匹配实证；跨代/同类游戏严禁未经核验直接照搬坐标（如 12 格与 13 格装备栏排布差异）。
4. **跨领域择优与降级链（Cross-Domain Best-Practice Cascade）**：结合 PC DirectX/Win32、Android 云机与 iOS WDA 经验，统一采用**多级定位降级链**与**双驱动输入兜底**，拒绝单一脆性依赖或向单款游戏（如仅悬停浮层）过拟合。
5. **非破坏与会话安全红线（Safety & Session Guards）**：严禁执行删除、分解、邮寄发送、交易等不可逆游戏内操作；测试期保留已登录启动器态；绝不绕过 OS 权限边界（如 Windows UIPI 提权拦截）或安装触发反作弊的全局钩子；严禁落盘明文账密与内网敏感配置。
6. **契约优先与双轨自主分诊（Spec-First & Zero-Human-Triage）**：**产品文档的场景序号永远是业务编排的唯一事实源**，绝不把采图文件名或录制时间顺序当成业务流程顺序。面对任意本地物料，AI 必须自主分诊为「快速通道」或「混合补边」，不依赖人工预先校验连贯性。
7. **交互因果溯源与编译蒸馏（Action Provenance & Explore-Once-Compile-Forever）**：每张无损原图应携带其触发交互溯源（`prev_frame_id` + `caused_by`）；实机 VLM/设备代理仅在**开发期探路补边一次**，走通后必须蒸馏编译为 0-Token 确定性代码，绝不留到生产主循环。

---

## 七阶段全自动闭环工作流（7-Phase Closed-Loop SOP）

### Phase 0：工程全景侦察与双轨自主分诊
动手前先完成代码库侦察与采集源分诊：
1. **代码库契约与耦合点扫描**：
   - 找到最相近的同类游戏目录，梳理继承链（`ViewSet` / `Mixin`）、装饰器挂载顺序（注意列表 `reversed()` 叠加导致的实参位置顺序！）与基类方法签名（如 `get_as_image(filename=...)`）。
   - 全局 `grep` 同类游戏的 `job_type`、游戏标识和特殊标志，列出全部框架耦合点（OCR 配置、告警路由、多目录对象存储上传白名单、动态版本号路径寻址、进程清理清单、环境路径配置）。
   - **技术债审计**：显式记录同类旧项目的已知缺陷（明文账密、已下线开关、拼写 Bug、失效单测），新项目严禁继承。
2. **双轨自主分诊（Fast Track vs. Hybrid Repair，详见 [references/cross-domain-patterns.md](references/cross-domain-patterns.md)）**：
   - **规范快速通道（Fast Track）**：本地会话标注完整（含 `key_asset` / `scene_code`）、事件时间线或帧级 `caused_by` 对齐且产品场景全覆盖 → 离线直接编译 + 单次实机验收。
   - **混合补边通道（Hybrid Repair）**：面对无标注毛原图、乱序采图、外部拷贝图或缺失事件流 → ① 用视觉聚类把大量毛图压缩为去重代表页，低成本对齐产品文档场景号；② 用已有无损帧离线算出全部静态视觉参数（0 Token）；③ 仅对缺失场景或断层跳转，拉起三端统一设备操控（ADB / WDA / Windows）从**大厅公共锚点（Hub-and-Spoke）**实证走通最短 1~3 步路径并拦截弹窗，走通即蒸馏回静态代码（不花实机 Token 给旧废图逐张分类）。
   - **权限红线分诊**：若端游以管理员权限运行而当前终端为普通用户，OS UIPI 会拦截键鼠输入（Error 5）——**严禁绕过提权边界**，应立即切换至已有无损帧完成标定与离线验证，并在交付时提供管理员终端一键试跑命令。

### Phase 1：产品截图文档拆解与 Hub-and-Spoke 编排
1. **三层解耦与纯截图任务表**：
   - **产品文档定顺序与命名契约**（如 `-1` → `-2` → `-4-1`），**单页无损原图定像素真值**，**事件流/实机补边定局部跳转边**。
   - 将产品文档逐页拆解为结构化表：`场景编号 | 适用角色(主/副) | 进入方式(快捷键/菜单/点击) | 二级交互(右键/滚轮/悬停/下滑/切Tab/翻页) | 输出目录与命名 | 防漏截条件`。
   - **Hub-and-Spoke 拓扑**：独立一级场景统一拆为原子方法（`enter_from_lobby()` → `capture_scene()` → `back_to_lobby()`），避免 `S1→S2→S3` 脆弱链式耦合，把跳转复杂度从 $O(N^2)$ 降至 $O(N)$。
2. **输出复用矩阵**：把同类旧项目划分为「直接继承 / 开关化覆写 / 独立新建 / 禁止照搬」四档。

### Phase 2：显示与运行环境归一化设计
在业务截图开始前（如 `home_tips` / `pre_capture_hook`）建立强制归一化流水线：
1. **幂等全屏检测**：先通过桌面/窗口化特征判定是否处于窗口模式；**已全屏则直接跳过**，防止发送 `Alt+Enter` 反而切回窗口。
2. **无按钮全屏的双驱动方案**：若客户端无顶部最大化按钮，先轻点窗口中性焦点位置，再执行 `Alt+Enter`（主路径硬件扫描码 `SendInput` + `try...finally` 释键；兜底 Win32 `keybd_event` / `WM_SYSKEYDOWN`）。
3. **游戏内统一设置归一化**：进默认角色（兼容频道选择页）→ `ESC` 打开设置 → 恢复默认设置 → 若退回窗口态再次触发全屏 → 设置目标画幅与模式（如 `16:9` + `全屏(窗口化)`）→ 保存确认 → 返回选角界面。

### Phase 3：接触表巡检、视觉编译与跨帧模板实证
详见 [references/calibration-and-qa-checklist.md](references/calibration-and-qa-checklist.md)：
1. **全量接触表与全局坐标网格**：在关键 UI 面板裁剪图上叠加 50px/100px 原图全局坐标系网格，读取面板边界、格子中心、滚动条轨道与中性停靠点。
2. **模板跨帧冲突体检（防误点）**：所有裁剪模板必须同时验证「灰度纹理方差 + 本帧排除真值邻域后的次峰得分 + 同会话跨场景负样本最大误匹配得分」，据此给出安全阈值。
3. **离线视觉自标定**：
   - **独占页面签名**：基于视觉聚类抽取 TF-IDF 独占 OCR 词（过滤“确认/取消/返回/关闭”等通用停用词）+ dHash 视觉指纹生成 `PAGE_SIGNATURES` 与 `wait_page()`；
   - **网格槽位与滚屏步距**：轮廓聚类 + Sobel 自相关提取规则槽位 `SLOTS`；两帧滚屏位移采用**上/中/下与左/中/右三段式条带匹配 + Sobel 相位相关**双验（覆盖高达 75% 视口大跨度滚动）。

### Phase 4：全端 9 动词高鲁棒交互与零漏截实现
跨端选型与无钩子安全采集规范详见 [references/cross-domain-patterns.md](references/cross-domain-patterns.md)：
1. **统一 9 类交互动词**：完整覆盖 `tap`、`double_tap`、`right_click`、`long_press`、`swipe`、`scroll`、`hover`、`key`、`text_input`；端游优先使用**游戏快捷键**（零坐标漂移）与右键/滚轮，手游完整区分双击/长按/防惯性拖拽。
2. **三级定位降级链**：`快捷键 / OCR 语义文本点击` → `跨帧体检合格的局部模板` → `归一化实测兜底坐标`。
3. **双驱动防吞键滚屏（`_scroll_panel_down`）**：先在内容区执行滚轮/定距滑动，用内容区局部相似度（`conf <= 0.96`）确认真实位移；若引擎吞键，自动回退滚动条箭头/轨道点击并设最大翻页上限。
4. **二级浮窗与多页容器防漏**：拍总览前指针移至中性停靠点；套装/装备二级浮窗采用候选部位轮询探测；背包/仓库/金库多页翻页遇密码锁保留现状截图后安全退出。
5. **特性开关解耦内测与公测**：通过声明式开关（`KEEP_LAUNCHER_LOGIN`、`SKIP_SERVER_SELECT`、`ENABLE_GAME_SETTINGS_NORMALIZE`、`ENABLE_SECONDARY_ROLES`）实现测试期与公测期一键平滑切换。

### Phase 5：声明式工程落地与最小扩散注册
1. **坐标与常量集中声明**：实测坐标、裁剪框、独占页面签名与关键词表集中维护在类顶部常量区，业务方法只写清晰流程编排，无散落魔法数字。
2. **多角色多目录输出契约**：按主角色固定目录 + 副角色索引目录输出，与对象存储多目录上传契约对齐。
3. **全局注册最小 Diff**：仅在必要配置与路由白名单做精准增量登记，严禁格式化或重构无关旧代码。

### Phase 6：四层闭环验证与交付
1. **静态与配置校验**：全量 `py_compile` + 所有修改/新增 JSON `json.load` 校验。
2. **模板跨帧回归验证**：在真实无损帧与负样本帧上验证置信度、召回率与零误检。
3. **无 GUI 离线单元测试 + MockDevice 数字孪生回放（必写）**：
   - 构造轻量测试桩覆盖开关、登录态保护、归一化顺序、变长角色排序去重、资产截图顺序与高危按钮零触碰；
   - 基于脱敏无损原图、真实弹窗样本（含 `close_point`）与状态转移图，运行离线确定性 `MockDevice` 冒烟回归（0.5s 验证主流程与弹窗注入自愈）。
4. **实机验收交付**：在具备权限的环境下端到端试跑并核查产物目录；受 UIPI 隔离限制时输出管理员终端一键执行命令与核对清单。

---

## 交付输出规范
每次完成游戏自动化开发后，回复必须包含：
1. **架构与决策留痕**：明确记录分诊路径（Fast Track / Hybrid Repair）、目录名、任务 ID、开关默认值及权限决策（`[决策记录]`）。
2. **场景对照矩阵**：产品文档场景序号 ↔ 独立方法 ↔ 触发交互动词 ↔ 输出路径 ↔ 实测坐标/模板与防漏策略。
3. **全局改动清单**：精确列出所有新增与修改的配置文件及钩子位置。
4. **验证报告**：静态编译、模板跨帧实测命中数据、离线单测/MockDevice 回放通过数与实机运行入口命令。
