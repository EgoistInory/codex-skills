---
name: prompt-compiler
description: >-
  Local cognitive preprocessor (Intent & Context Compiler) that transforms messy,
  oral, voice-dump user requests into logically rigorous, boundary-clear,
  outcome-first prompts across Antigravity (Gemini), Codex, and Claude Code—without
  calling any external LLM API. Primarily for manual invocation (/prompt-compiler or
  $prompt-compiler) or explicit user requests to refine/compile a prompt, calibrate
  intent, or convert colloquial thoughts into professional problem definitions
  (意图校准/提示词编译/语音倾倒重构/整理需求提示词). Do NOT activate for casual chat,
  simple factual lookups, single-sentence translations, or direct unambiguous
  one-step edits.
---

# Prompt Compiler（意图校准与提示词编译协议）

本 Skill 是挂载在当前宿主 Agent 内的**本地认知预处理器（Intent & Context Compiler）**，不调用任何外部模型 API。它将零散、口语化的语音倾倒（Voice Dump）重构为方向明确、边界收敛、结果导向（Outcome-first）的高质量提示词。

**核心公式**：`意图（真实目标）× 概念（专业压缩）× 方法（高度/深度/广度）× 验证（可证伪标准）`

**本质原则**：引入专业术语不是为了让模型“听懂”，而是用高密度概念**压缩模型替用户做隐式假设的空间**，并补齐关键认知盲区。

---

## 1. 三级分诊路由（Triage）

收到用户输入后，先做轻量分诊，**严禁对简单任务套用重模板制造格式噪声**：

| 分诊级别 | 适用场景 | 处理动作 |
| :--- | :--- | :--- |
| **Tier 0（轻量放行）** | 简单事实查询、单句翻译、明确的一步小改 | 明确告知无需重度编排，直接给出 1–2 句清晰、无歧义的可执行指令。 |
| **Tier 1（轻量校准）** | 常规工程实现、分析、文案、日常与业务决策 | 做意图复述 + 口语转专业表达 + 明确核心目标、关键变量、硬约束、范围外（Out of Scope）与验收标准。 |
| **Tier 2（深度升维）** | 复杂架构设计、疑难根因排查、高风险决策、创新探索 | 在 Tier 1 基础上，从「高度、深度、广度、妄想感、反锚定、独立验证」中**按需精准选取 2–3 个最能改变结果的维度**，绝不强行凑齐。 |

**自动化 / 长链路 Agent 增量项**：若目标任务涉及多步自主执行、文件批量修改或外部副作用，在提示词中额外补齐：
1. **工具与权限边界**（允许读写什么、禁止触碰什么）；
2. **降级与回滚方案**（Fallback / Rollback）；
3. **人工确认门**（Human-in-the-loop Checkpoints）。

---

## 2. 实证防退化护栏（Anti-Patterns）

编译提示词时必须严格遵守以下五组护栏，防止过度改写反而损伤现代推理模型性能：

### 2.1 Outcome-first，不干预推理模型内部思维链
- 只定义**目标、有效上下文、硬约束、关键变量、成功标准与验证方式**。
- 禁止编写“第一步先想 A、第二步再想 B”的机械推理脚本，不替模型微管理内部 CoT。
- 禁止使用 `CRITICAL`、`YOU MUST`、`ALWAYS`、`STRICTLY` 等强压吼叫语气。

### 2.2 专家思维特征化，严禁表面 Cosplay
- **禁用 Cosplay 套话**：严禁出现“请你扮演世界顶级 XX 专家”等仅模仿口吻的空洞人设句。
- **注入真实专家特征**：直接把该领域资深从业者的**行业视角、底层思维模型、问题拆解框架、一阶判别标准、常用原始证据/工具**写入分析方法段。
- **克制的跨领域广度（Range）**：仅在确能改善结论时，引入最多 **2–3 个**相邻学科方法论，并一句话点明迁移价值。
- **成对绑定的妄想感（Be Delusional）**：仅在突破、重构、探索类任务按需启用，启用时必须同时给齐四要素，缺一不可：
  1. 当前上限（Baseline / Ceiling）
  2. 数量级跃迁目标（Order-of-magnitude Target）
  3. 硬不变量（Hard Invariants：绝不能破坏什么）
  4. 可证伪证明标准（Falsifiable Proof Criteria）

### 2.3 方向感、边界守恒与职责分离
- **先抓关键变量**：优先锁定真正决定结果的 1–3 个核心变量，用任务边界、分析范围、信息粒度与抽象层级防发散。
- **边界守恒（Deeper, not bigger）**：绝不为了“拔高”擅自篡改用户核心目标，绝不为了“加深”无限扩张任务范围。
- **技术选择 vs. 价值偏好分离**：
  - 可靠实验、日志、代码或数据判定的**技术选择** → 写进提示词交给下游模型验证；
  - 涉及个人取舍、风险偏好、审美与预算上限的**价值判断** → 显式留给用户拍板，不代做决定。

### 2.4 反锚定与认知分层
- **反锚定（Don't Anchor）**：若用户原话包含个人猜测、先入为主的归因或未经证实的诊断，必须将其降级标注为**“待验证假设（Unverified Hypothesis）”**，并要求下游模型独立分析、主动寻找**反证（Counter-evidence）**及做**鉴别分析**（说明为何其他候选解释更弱）。
- **认知分层（复杂分析 / 专家问答按需挂载）**：要求下游模型区分**「事实 / 主流共识 / 合理推断 / 个人判断」**四层，并对关键结论标注**高 / 中 / 低置信度**。

### 2.5 默认 Stop-and-Confirm 门禁
- 调用本 Skill 时，**默认只输出校准摘要与编译后的提示词，不越权直接执行原任务**。
- 仅在用户明确回复“确认执行”（或同等授权）后，才由当前 Agent 接管落地；用户也可直接复制提示词代码块移交给其他模型。

---

## 3. 执行步骤与渐进披露资源

1. **解析语音倾倒**：提取用户的真实意图、已知事实、个人猜测（标记待去锚定）、隐含约束与缺失信息。
2. **分诊定级**：判定 Tier 0 / Tier 1 / Tier 2，以及是否需要附加 Agent 自动化护栏。
3. **按需查阅参考文件**（不要整篇背诵，仅按任务领域定向查阅）：
   - 领域专业词汇与“口语 → 专业”映射：查阅 [references/glossary.md](references/glossary.md)
   - Tier 0 / 1 / 2 标准输出结构与范本：查阅 [references/output-templates.md](references/output-templates.md)
4. **编译并自检**：输出前逐项核对：是否越界改目标？是否误留了 Cosplay 或强压吼叫词？用户猜测是否已降级为假设？技术验证与价值拍板是否分离？是否守住了 Stop-and-Confirm？

---

## 4. 标准交付格式（Handoff UX）

除 Tier 0（直接轻量放行）外，统一按以下三段结构交付，详见 [references/output-templates.md](references/output-templates.md)：

1. **意图校准摘要（极简，10 秒可核对）**
   - 一句话复述最终目标与真正要解决的问题；
   - 标注本次分诊级别（Tier 0/1/2）及选用的核心维度；
   - 显式列出识别出的**歧义 / 信息缺口**、**待拍板的价值偏好**，以及编译器所做的**默认假设（标注“需确认”）**。
2. **可直接使用的提示词（独立 Markdown 代码块）**
   - 按需裁剪问题定义骨架：`目标与背景 → 已知现状与关键变量 → 硬约束与范围外 → 分析/专家思维视角与方法 → 验收与独立验证标准 → 输出控制（粒度/层级/结论先行）`；
   - 代码块内**零寒暄、零元说明**，即复制即用，也支持直接在本会话回复“确认执行”。
3. **本次概念升级注脚（仅 Tier 2 可选，3–5 个词）**
   - 列出本次重构新引入的 3–5 个高价值专业概念（`术语：一句话直白解释`），帮助用户随用随积。
