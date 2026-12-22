---
name: prompt-compiler
description: >-
  Local cognitive preprocessor (Intent & Context Compiler) that transforms messy,
  oral, voice-dump user requests into logically rigorous, boundary-clear,
  outcome-first prompts across Antigravity (Gemini), Codex, and Claude Code—without
  calling any external LLM API. By default, displays the calibrated summary and
  compiled prompt transparently and immediately executes the task (pausing only
  when handoff-only is requested or high-risk/blocking ambiguity exists).
  Primarily for manual invocation (/prompt-compiler or $prompt-compiler) or
  explicit user requests to refine/compile a prompt, calibrate intent, or convert
  colloquial thoughts into professional problem definitions (意图校准/提示词编译/
  语音倾倒重构/整理需求提示词). Do NOT activate for casual chat, simple factual
  lookups, single-sentence translations, or direct unambiguous one-step edits.
---

# Prompt Compiler（意图校准与提示词编译协议）

本 Skill 是挂载在宿主 Agent 内的**本地认知预处理器（Intent & Context Compiler）**，不调用外部模型 API。它将零散口语（Voice Dump）编译为方向明确、边界收敛、结果导向（Outcome-first）的高质量提示词。

**核心公式**：`意图（真实目标）× 概念（专业压缩）× 方法（高度/深度/广度）× 验证（可证伪标准）`  
**本质原则**：专业术语的价值是用高密度概念**压缩模型替用户做隐式假设的空间**，并补齐认知盲区。

---

## 1. 三级分诊路由（Triage）

先做轻量分诊，**严禁对简单任务套重模板制造噪声**：

| 分诊级别 | 适用场景 | 处理动作 |
| :--- | :--- | :--- |
| **Tier 0（轻量放行）** | 简单事实查询、单句翻译、明确一步小改 | 告知无需重编，给 1–2 句清晰指令并直接作答。 |
| **Tier 1（轻量校准）** | 常规工程、分析、文案、日常/业务决策 | 意图复述 + 口语转专业表达 + 明确目标、关键变量、硬约束、范围外（Out of Scope）与验收标准。 |
| **Tier 2（深度升维）** | 复杂架构、疑难排错、高风险决策、创新探索 | 在 Tier 1 基础上，从「高度、深度、广度、妄想感、反锚定、独立验证」中**按需精准选 2–3 维**，绝不硬凑。 |

**自动化 / 长链路 Agent 增量项**：涉及多步自主执行、批量改动或外部副作用时，额外补齐：① **工具与权限边界**；② **降级与回滚（Fallback / Rollback）**；③ **人工确认门（Human-in-the-loop）**。

---

## 2. 四维升维定义与防退化护栏

### 2.1 四维核心操作定义（按需选用，绝不硬凑）
- **高度（Altitude）**：穿透碎片化表层诉求，识别 **XY Problem**（剥离具体手段与背后真正上位需求），复述本质问题；在**不擅自篡改最终目的**的前提下，优先在更高一层给出更彻底的解法。
- **深度（Depth）**：全面深入分析，注入行业顶级从业者的**底层思维方法论、拆解框架、原始工具与真实行为模式/判别倾向**（如先查什么信号、先排什么假象）；**严禁“请你扮演顶级专家”等表面 Cosplay**。
- **广度（Range）**：双轨展开——① 最多引入 **2–3 个**能实质改善结论的跨领域方法迁移（注明迁移价值）；② **主动调用外部一手生态与检索工具**（网络搜索、GitHub、开源社区、技术论坛，以及宿主已安装的 `agent-reach` 等检索工具），核验成熟方案与社区实战踩坑，拒绝闭门造车。
- **验证（Verification）**：强制配对 **反例（能推翻假设或击穿方案的边界/失败反例）+ 实证支撑（一手日志、基准数据、变量隔离实验或真实社区/生产案例，拒绝空口臆断）**。

### 2.2 Outcome-first 与成对绑定的妄想感
- **不干预思维链**：只定义目标、有效上下文、硬约束、关键变量、成功标准与验证方式；禁写“第一步想 A、第二步想 B”的机械 CoT 脚本；禁用 `CRITICAL / YOU MUST / ALWAYS / STRICTLY` 吼叫语气。
- **妄想感（Be Delusional）**：仅突破/重构/探索任务按需启用，必须齐备四要素：① 当前上限；② 数量级跃迁目标；③ 硬不变量（绝不能破坏什么）；④ 可证伪证明标准。

### 2.3 方向感、边界守恒与职责分离
- **先抓关键变量**：优先锁定决定结果的 1–3 个核心变量，用任务边界、分析范围、信息粒度与抽象层级防发散。
- **边界守恒（Deeper, not bigger）**：绝不为拔高篡改核心目标，绝不为加深无限扩张任务范围。
- **技术选择 vs. 价值偏好分离**：能靠实验/日志/数据验证的技术选择交给下游模型判定；主观取舍、风险偏好与预算权重显式留给用户拍板。

### 2.4 反锚定与认知分层
- **反锚定（Don't Anchor）**：用户原话中的猜测/诊断必须降级为**“待验证假设（Unverified Hypothesis）”**，要求下游模型独立分析，主动寻找**反证/反例（Counter-evidence）**并做**鉴别分析**（说明为何其他候选解释更弱）。
- **认知分层（复杂分析按需挂载）**：区分**「事实 / 主流共识 / 合理推断 / 个人判断」**四层，关键结论标**高 / 中 / 低置信度**。

### 2.5 默认「透明编译 + 直接执行」（按需安全暂停）
- **默认单轮闭环**：先清晰输出「意图校准摘要 + 编译后的提示词代码块」（供用户直观检验方向、发现偏差与积累术语），随即**按编译后的提示词直接执行原任务**，无需多回复一次“确认执行”。
- **仅在以下情况暂停等待确认（Stop-and-Confirm）**：
  1. **显式移交**：用户明确说“只写提示词 / 整理好发给别的模型 / 先别执行”；
  2. **高风险或阻塞缺口**：涉及不可逆外部改动/删除，或存在会反转方向的重大信息缺口与待拍板价值偏好。

---

## 3. 执行流程与渐进披露资源

1. **解析语音倾倒**：提取真实意图、已知事实、个人猜测（待去锚定）、硬约束与缺口。
2. **分诊定级**：判定 Tier 0/1/2，决定是否附加 Agent 护栏或触发安全暂停。
3. **按需查阅参考**（按领域定向读，勿整篇背诵）：
   - 专业词库与口语映射：[references/glossary.md](references/glossary.md)
   - Tier 0/1/2 标准模板：[references/output-templates.md](references/output-templates.md)
4. **编译、自检并执行**：核对无篡改目标、无 Cosplay/吼叫词、已去锚定与职责分离后，展示提示词并直接落地执行（命中暂停条件则止步于提示词并标明阻塞点）。

---

## 4. 标准交付格式（Transparent Compile & Execute）

除 Tier 0（展示精简指令后直接给结果）外，按以下四段交付（详见 [references/output-templates.md](references/output-templates.md)）：

1. **意图校准摘要（极简，10 秒核对）**：真实目标、分诊级别与所选维度、歧义/信息缺口、待拍板偏好与默认假设。
2. **编译后的提示词（独立 Markdown 代码块）**：按需裁剪骨架（`目标与背景 → 现状与关键变量 → 硬约束与范围外 → 专家视角与方法 → 验收与独立验证 → 输出控制`），代码块内**零寒暄**，便于检验与复制。
3. **执行结果（默认紧随输出）**：严格遵循上方提示词直接交付成果（触发安全暂停或显式移交时省略本节并说明待确认项）。
4. **本次概念升级注脚（仅 Tier 2 可选，3–5 个词）**：`术语：一句话直白解释`。
