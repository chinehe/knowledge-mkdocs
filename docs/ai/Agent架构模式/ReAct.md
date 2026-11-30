## 1. 开篇：为什么 ReAct 是 Agent 的基石

如果只能学一种 Agent 架构，应该是 ReAct。它不是最强的，却是**几乎所有现代 Agent 的共同底座**：Plan-and-Execute 的每个执行步、多 Agent 里的每个成员、带检索的 RAG Agent，拆到最里层往往都是一个 ReAct 循环在转。理解了它，再看别的架构就是"它在 ReAct 上加了什么"。

ReAct 是 **Reason（推理）+ Act（行动）** 的缩写，核心主张只有一句话：

> 让模型**交错地**产生"推理"和"行动"——想一步、做一步、看一眼结果、再想下一步——而不是把计划一次想完再执行，也不是闷头行动不作推理。

本文是一篇面向任何开发者的 ReAct 完全指南：从论文起源讲到核心机制，讲清"经典文本轨迹"到"原生工具调用"的两代实现演进，再解剖一个**生产级** ReAct 由哪些部件组成、每个部件的工程实践，最后给出可运行的最小实现、常见陷阱，以及主流框架的做法对照。

需要更基础的"调模型→执行工具→回灌"骨架，见《最简工具循环》；工具调用的协议细节（wire 格式、流式分片），见《工具调用(Function Calling)完全指南》；ReAct 在所有架构中的坐标，见《架构模式总览》。

## 2. 起源：一篇论文与一个核心洞察

ReAct 由 Yao 等人在 2022 年提出（论文《ReAct: Synergizing Reasoning and Acting in Language Models》，arXiv:2210.03629，ICLR 2023，来自普林斯顿大学与 Google Research）。在它之前，大模型的两种能力是**分开研究**的：

- **推理（Reasoning）**：以思维链（Chain-of-Thought, CoT）为代表，让模型在回答前先写出一步步的思考。但 CoT 是"闭门造车"——模型只凭内部知识推演，**接触不到外部世界**，一旦事实记错，就会顺着错误一路编下去（幻觉与错误传播）。
- **行动（Acting）**：让模型生成一串动作去操作环境/调用工具，但**缺乏推理**来归纳、追踪、调整计划，遇到意外无法灵活应对。

论文的洞察是让两者**协同（synergize）**：

- **推理帮助行动**：用自然语言的"思考"来归纳、追踪、更新行动计划，并处理异常（"上一步没查到，我换个关键词"）。
- **行动帮助推理**：通过调用外部接口（知识库、环境）获取新信息，让推理**落地在真实观察上**，而不是凭空想象。

论文给出的证据很有说服力：

- 在问答（HotpotQA）与事实核查（Fever）上，ReAct 借助一个简单的维基百科检索接口，**显著缓解了 CoT 的幻觉和错误传播**，而且因为留下了人类可读的推理轨迹，可解释性更好。
- 在两个交互式决策基准（ALFWorld、WebShop）上，ReAct 仅用一两个示例提示，就以**绝对成功率 +34% 和 +10%** 超过了专门训练的模仿学习 / 强化学习方法。

一句话总结论文贡献：**交错的"思考—行动—观察"轨迹，既比只推理更可靠（有外部信息兜底），又比只行动更会随机应变（有推理指挥）。**

## 3. 核心机制：Thought–Action–Observation 循环

ReAct 把 Agent 的每一步拆成三个显式环节，循环推进：

- **Thought（思考）**：一段自然语言推理——现在掌握了什么、还缺什么、下一步该做什么。
- **Action（行动）**：一个对外部世界的动作——调用某个工具、带上参数。
- **Observation（观察）**：动作的真实返回——工具结果、或一条错误。

```mermaid
graph LR
    T1[Thought 1<br/>要回答需要先查 X] --> A1[Action 1<br/>search X]
    A1 --> O1[Observation 1<br/>查到 Y]
    O1 --> T2[Thought 2<br/>Y 还不够，再算 Z] --> A2[Action 2<br/>calc Z]
    A2 --> O2[Observation 2<br/>得到 W]
    O2 --> T3[Thought 3<br/>信息已足够] --> F[Final Answer]
    style F fill:#d7f5d7
```

**为什么"交错"是灵魂？** 对比三种做法就清楚了：

| 做法 | 形态 | 问题 |
| --- | --- | --- |
| 只推理（CoT） | 想完 → 直接答 | 不接触外部，记错就一路错下去（幻觉） |
| 只行动（Act-only） | 调工具 → 调工具 → … | 没有推理统筹，遇到意外不会调整，容易乱点 |
| **先规划后执行** | 一次想完整个计划 → 照做 | 计划定死，中途的观察无法反哺计划 |
| **ReAct（交错）** | 想一步 → 做一步 → 看结果 → 再想 | 每一步推理都建立在**最新观察**上，能纠错、能应变 |

关键就在最后一行的"**建立在最新观察上**"：ReAct 的每次思考，都能看到上一次行动的真实结果。查错了能换关键词，算错了能重算，工具报错能换方案——这种"边做边校正"的能力，是它战胜纯推理和纯行动的根本原因。

## 4. 两代实现：从文本轨迹到原生工具调用

同样叫 ReAct，2022 年的原始实现和今天生产系统里的实现，在"Action 怎么表达、Observation 怎么回灌"上已经完全不同。理解这个演进，是避免走弯路的关键。

### 4.1 第一代：文本轨迹 + 解析（经典 ReAct）

原始论文时代，模型还没有"原生工具调用"能力。做法是**纯靠提示工程**：在 system prompt 里规定一套文本格式，让模型把思考、行动都写成**普通文本**，由框架用字符串解析把动作抠出来。

提示里大致是这样约定的：

```text
你可以使用以下工具：
  search[关键词] —— 检索百科
  calc[表达式]   —— 计算

请严格按以下格式作答，循环进行：
Thought: <你的推理>
Action: <工具名>[<参数>]
（然后停下，等待 Observation）

当你能回答时，输出：
Thought: <最后的推理>
Final Answer: <答案>
```

框架的循环逻辑是：

1. 把 prompt 发给模型，让它生成到 `Action: ...` 处**停下**；
2. **正则解析**那一行，抠出工具名和参数；
3. 执行工具，把结果拼成 `Observation: <结果>` 一行，**追加回文本**；
4. 再把拼好的长文本发给模型，继续生成下一个 `Thought/Action`……
5. 直到模型输出 `Final Answer:`。

这套方案的历史价值是**任何能输出文本的模型都能用**，不依赖特殊 API。但它有一组致命的工程缺陷：

- **解析脆弱**：模型只要偶尔不按格式（多一个空格、Action 写成两行、参数里带了 `]`），正则就崩，整个循环断掉。
- **格式漂移**：长对话里模型越写越自由，格式越来越不稳。
- **token 浪费**：每轮都要把 `Thought/Action/Observation` 的完整文本重发，且要靠 few-shot 示例"教"格式，上下文开销大。
- **与原生能力冲突**：要把思考写进正文，就难以利用模型自带的 reasoning/thinking 通道；要停在 `Action` 处，就得用脆弱的 stop sequence 控制。

### 4.2 第二代：原生工具调用（现代 ReAct）

当模型普遍具备**原生函数调用（function calling / tool calling）**后，ReAct 的实现发生了根本转变：不再用文本格式和正则，而是直接映射到协议原语。

| ReAct 要素 | 经典文本实现 | 现代原生实现 |
| --- | --- | --- |
| Thought | 正文里的 `Thought:` 文本 | 模型的 reasoning/thinking 通道，或正文里的自然推理 |
| Action | `Action: tool[args]` 文本，正则解析 | 结构化 `tool_calls`（协议原生，带 name/arguments） |
| Observation | 拼成 `Observation:` 文本追加 | `role=tool` 消息 + `tool_call_id` 回灌 |
| 停止信号 | 模型输出 `Final Answer:` | `finish_reason=stop`、不再有 `tool_calls` |
| 可靠性 | 靠格式约定，脆弱 | 靠协议契约，稳定 |

于是现代 ReAct 的控制流，和《最简工具循环》里的骨架**几乎一样**：调模型（附工具清单）→ 模型要工具就执行并回灌 → 再调，直到收尾。"Thought"是模型的推理过程，"Action"是 `tool_calls`，"Observation"是 `tool` 消息。

这带来一个常见困惑：**既然骨架和最简循环一样，"现代 ReAct"还算一种独立架构吗？** 答案是：ReAct 更像一种**设计理念**（显式交错推理与行动），在原生工具调用时代，它的"控制流骨架"确实退化成了通用的 tool-calling 循环；主流框架（如 LangGraph 的 `create_react_agent`）所称的 "ReAct agent"正是这个循环。真正把一个裸循环变成"生产级 ReAct"的，不是控制流本身，而是围绕它的一整套工程——这正是第 6、7 节的主题。

> 结论：**学 ReAct 的概念要回到论文的"交错"思想；写 ReAct 的代码要用原生工具调用，别再碰文本解析那条老路。**

## 5. ReAct 在架构光谱中的定位

把 ReAct 放进 Agent 架构的大图里，才能知道何时该用它、何时该换别的（完整全景见《架构模式总览》）。

```mermaid
graph LR
    CoT["CoT<br/>只推理不行动"] --> ACT["Act-only<br/>只行动不推理"]
    ACT --> REACT["ReAct<br/>交错·单路径·不回头"]
    REACT --> PLAN["Plan-and-Execute<br/>先规划后执行"]
    REACT --> REFLEX["Reflexion<br/>失败后反思重试"]
    REACT --> TOT["Tree-of-Thoughts<br/>多路径搜索"]
    style REACT fill:#d7f5d7
```

ReAct 的坐标可以用几个维度钉死：

- **控制流**：模型自主循环（不是预定义工作流）。
- **规划时机**：边做边想（不是先规划后执行）。
- **是否依赖观察**：是，每步都看结果再决定（这是它和 ReWOO 的分界——ReWOO 规划时不看观察）。
- **是否反思**：否，单路前进、不显式回头（加上"失败反思"就成了 Reflexion）。
- **搜索宽度**：单路径（展开成多路径打分就成了 Tree-of-Thoughts）。

因此 ReAct 的**短板**也很清晰，每个短板都对应一种"升级版"架构：

| ReAct 的短板 | 表现 | 升级方向 |
| --- | --- | --- |
| 容易迷路 | 任务一长、步数一多，忘了目标、重复劳动 | Plan-and-Execute / ReWOO |
| 不会回头 | 某步选错，将错就错往下走 | Reflexion / Self-Refine |
| 单路径 | 难题上一条道走到黑 | Tree-of-Thoughts / LATS |
| 每步一次调用 | 规划阶段 LLM 调用多、偏慢偏贵 | ReWOO（减少调用）/ LLMCompiler（并行） |

**经验法则**：通用助手类、路径不确定、需要随机应变的任务，默认从 ReAct 起步；遇到上面某个痛点，再针对性升级，不要一上来就堆复杂架构。

## 6. 生产级 ReAct 的解剖：可靠性住在模型外围

一句在工程圈流行的话点破了本质：**让 Agent 可靠的东西，住在模型外围的代码里，不在模型内部。** 模型负责"想和选"，你的代码负责"让它停得下来、错得起来、看得见过程"。有人把这套功夫专门称为 **loop engineering（循环工程）**，与 prompt engineering、context engineering 并列。

一个生产级 ReAct 由八个部件组成：

```mermaid
graph TD
    subgraph LOOP["循环控制器（the loop）"]
        CTX["② 状态/上下文<br/>不断增长的消息列表"]
        GUIDE["③ 推理引导<br/>system prompt"]
        ACT["④ Action<br/>工具调用·并行·tool_choice"]
        OBS["⑤ Observation<br/>结构化回灌·错误即观察"]
    end
    GUARD["⑥ 护栏<br/>预算闸·循环检测·超时·重试"]
    OBSV["⑦ 可观测<br/>结构化轨迹·trace"]
    END["⑧ 终止与产出<br/>finish_reason·优雅停止"]
    LOOP --> GUARD --> END
    LOOP -.旁路.-> OBSV
```

| 部件 | 职责 | 一句话要点 |
| --- | --- | --- |
| ① 循环控制器 | 驱动"调模型→执行→回灌"反复进行，持有终止判断 | ReAct 的发动机 |
| ② 状态 / 上下文 | 一条随观察增长的消息序列 | 状态就是消息列表，没有隐藏状态 |
| ③ 推理引导 | 用 system prompt 塑造循环纪律 | 让模型会用工具、知道何时停 |
| ④ Action | 发起工具调用，可并行，可控强制 | 原生 `tool_calls`，不走文本解析 |
| ⑤ Observation | 把结果（含错误）结构化回灌 | 错误是一条观察，不是崩溃理由 |
| ⑥ 护栏 | 预算闸、循环检测、超时、重试降级 | 防死循环、防烧钱、防卡死 |
| ⑦ 可观测 | 把每步轨迹组织成可审计结构 | 为调试与评测留证据 |
| ⑧ 终止与产出 | 区分正常收尾与被迫截断，优雅停止 | 停下来要给明确信号 |

下一节逐一展开其中最需要工程技巧的几块。

## 7. 关键工程实践

### 7.1 系统提示：塑造"循环纪律"

ReAct 的系统提示不是教模型"怎么推理"（现代模型，尤其带 reasoning 的，自己会想），而是塑造**循环纪律**：

- 需要外部信息或精确计算时，调用最合适的工具，一次解决一个子问题；
- 拿到工具结果后，把它当作新观察，基于它继续判断是否还要调用；
- 工具报错时，读错误信息、改参数重试或换方案，不要放弃；
- 信息足够了才停止调用、直接给出完整答案；
- 不要臆造工具结果。

对**自带 reasoning 的模型**（会输出思考过程的），提示重点是"何时停、怎么用工具、失败怎么办"这些循环纪律，而非"请先写 Thought 再写 Action"这类格式要求——格式由原生工具调用保证。对**不带 reasoning 的模型**，可以额外鼓励它"先简要说明思路再调用工具"，把推理显式化。

**把提示当配置管理**。系统提示是会反复迭代调优的"配置"，不该硬编码散落在逻辑里。成熟做法是：每条提示存为独立资源文件，由一个加载模块统一读取。在 Python 里读"包内资源文件"应使用 `importlib.resources`，而不是 `open("x.md")` 或基于 `__file__` 拼路径——前者不依赖当前工作目录，也不受"源码运行 / 安装为 wheel / 容器内运行"等方式的差异影响：

```python
from importlib.resources import files

def load_prompt(name: str) -> str:
    # 读取与本模块同包的 <name>.md 资源
    return (files(__package__) / f"{name}.md").read_text(encoding="utf-8").strip()

REACT_SYSTEM_PROMPT = load_prompt("react")  # 模块导入时加载 = 缺文件立即暴露（fail-fast）
```

两个配套注意：模块级常量在导入时就加载，好处是**缺文件会在启动时立刻报错**，而不是等第一次请求；若项目会打包成 wheel 分发，记得把 `.md` 作为 package data 纳入，否则运行时读不到。

### 7.2 并行执行 Action

模型一轮可能返回**多个工具调用**（parallel tool calls），比如"同时查北京和上海的天气"。《最简工具循环》里是串行逐个执行；生产级 ReAct 应对**彼此独立**的调用并发执行，把总耗时从"各工具之和"压到"最慢的一个"。

```python
import asyncio

# 1) 先把所有调用事件发出去（UI 可立刻显示 N 个调用）
for call in calls:
    emit_tool_call(call)

# 2) 并发执行；dispatch 内部已把异常转成结果字符串，故不抛、无需 return_exceptions
outcomes = await asyncio.gather(*(dispatch(c.name, c.arguments) for c in calls))

# 3) gather 按“传入顺序”返回结果（与完成先后无关）；按原序回灌，保证与 tool_calls 一一对应
for call, outcome in zip(calls, outcomes, strict=True):
    messages.append({"role": "tool", "tool_call_id": call.id, "content": outcome})
```

三个要点：

- **回灌必须按调用原序**：协议要求每个 `tool_call_id` 有对应的 `tool` 消息；`asyncio.gather` 保证返回列表顺序等于传入顺序（与谁先跑完无关），所以 `zip` 一定对齐。
- **错误兜底在执行器层**：若 `dispatch` 已保证"任何情况都返回字符串、绝不抛异常"（见《最简工具循环》"错误即观察"），`gather` 里就不会炸，也无需 `return_exceptions`。
- **前提是工具独立无副作用**：并行只适用于彼此不依赖、不写同一资源的调用。若多个工具会改同一份数据，必须串行或加锁。

这与《架构模式总览》里的 **LLMCompiler** 不是一回事：LLMCompiler 是"规划阶段先排出一张任务 DAG 再并行调度"；这里是"模型在一轮里自发给出多个调用，执行器把它们并发跑掉"，更轻量、无需额外规划器。

### 7.3 观察回灌与"错误即观察"

Observation 的工程原则（详见《最简工具循环》）在 ReAct 里同样适用，且更关键，因为 ReAct 的纠错能力正依赖它：

- **错误是一条观察，不是崩溃理由**：工具失败（参数非法、超时、不存在）要转成模型读得懂的错误文本回灌，让它自己改参数重试或换方案。
- **结果截断**：工具可能返回超长内容，直接回灌会吃爆上下文，必须限制大小。
- **安全边界**：只执行"本次请求允许的工具"；模型幻觉出一个没提供的工具名时，返回错误而非真去执行。

### 7.4 停止条件与预算：优雅地停下来

ReAct 必须有**三道停止闸**（见《最简工具循环》）：自然停止（模型不再要工具）、步数闸、预算闸（token / 墙钟时间）。其中步数闸最不能省——没有它，模型一旦陷入"反复调同一个工具"就会无限转圈烧光额度。

一个容易被忽视、却影响体验与数据正确性的点是**如何建模"被预算闸截断"这件事**。它**不是错误**——模型没出错、工具没崩，只是任务还没做完就到了预算上限。如果把它当成错误抛出，常常导致两个连带问题：

- 走"失败即丢弃"的路径，**把已经产生的中间过程数据一并丢掉**；
- 前端当成红色报错，用户看不到"为什么停了"。

更稳妥的做法是把终止建模成一个带**原因**的正常结束，例如给"完成"事件附一个 `stop_reason`（`completed` / `max_steps` / `max_tokens` / `deadline`）：正常收尾走同一条持久化与收尾路径，前端据 `stop_reason` 决定是温和提示（"已达最大步数，任务可能未完成"）还是直接呈现答案。**停下来要给明确信号，不要静默丢弃。**

### 7.5 上下文与状态管理

ReAct 的状态就是那条不断增长的消息列表，但有两条工程纪律值得单独强调：

- **每一轮都是无状态调用，上下文要全量重发**。模型不记得上一圈，每次 `ChatRequest` 都要把完整历史（含系统提示）重新发全。所以系统提示要"每轮置顶"。
- **"喂给模型的消息" ≠ "要持久化的会话"**。系统提示、临时的轨迹标记这类内容，应该发给模型、但**不写进要落库的会话记录**；反过来，要持久化的是 user / assistant / tool 这条真实对话。把这两者混在一起，轻则污染历史、重则算错"本轮新增了哪些消息"。实现上常用"临时拼接"的方式：发送时用 `[system_prompt, *history]`，而追加 assistant/tool 轮只往 `history`。

随着轮次增长，上下文迟早逼近窗口上限，需要截断旧观察或压缩成摘要——这属于**上下文工程**的范畴，是 ReAct 之上的独立主题，这里只需为它预留位置。

### 7.6 结构化轨迹与可观测性

ReAct 天然产出一条 Thought–Action–Observation 轨迹，把它**组织成结构化的"步"**（每圈循环 = 一步）有两重价值：

- **调试与展示**：多步任务不再是一长条平铺的文本，而是可按步查看的轨迹。
- **评测**：Agent 的评测基本单元是"每一步做了什么"，即**轨迹评测（trajectory evaluation）**，区别于只看最终答案的结果评测。要做轨迹评测，就得先有结构化的步。

工程上常用一对"步开始 / 步结束"事件给每圈循环打边界。一个重要取舍：这类**轨迹是旁路观测，通常不写进会话 transcript**——它只用于实时展示和 trace，不污染要落库的对话数据。代价是重载历史时看不到实时轨迹（除非专门持久化 trace，那是可观测性/持久化阶段的事）。关于"把轨迹持久化、采样、接入评测集"的系统做法，属于评估与可观测的专门主题。

## 8. 一个最小而完整的现代 ReAct 循环

把上面的要点收拢成一段可读的骨架（原生工具调用版，省略流式细节；函数命名沿用《最简工具循环》）：

```python
import asyncio

REACT_SYSTEM_PROMPT = load_prompt("react")  # 循环纪律型系统提示（见 7.1）

async def run_react(user_input, tools, max_steps=10):
    history = [{"role": "user", "content": user_input}]
    tool_specs = [t.to_spec() for t in tools] or None

    for step in range(1, max_steps + 1):          # 步数闸（护栏）
        emit_step_start(step)                       # 可观测：步边界（旁路，不入 history）

        # 推理（Thought）：每轮全量重发，系统提示置顶但不写进 history
        resp = await call_model(
            messages=[{"role": "system", "content": REACT_SYSTEM_PROMPT}, *history],
            tools=tool_specs,
        )
        calls = resp.tool_calls

        if not calls:                               # 不再要工具 → 最终答案，收尾
            history.append({"role": "assistant", "content": resp.content})
            emit_step_end(step)
            return done(stop_reason="completed", content=resp.content)

        # 行动（Action）：带 tool_calls 的 assistant 原样入历史（回灌必需）
        history.append({"role": "assistant", "content": resp.content, "tool_calls": calls})

        for call in calls:                          # 先发全部调用事件（支持并行展示）
            emit_tool_call(call)
        # 并发执行；dispatch 内部兜底异常，错误转成结果字符串
        outcomes = await asyncio.gather(*(dispatch(c.name, c.arguments) for c in calls))

        # 观察（Observation）：按原序回灌，保证与 tool_calls 一一对应
        for call, outcome in zip(calls, outcomes, strict=True):
            emit_tool_result(call.id, outcome)
            history.append({"role": "tool", "tool_call_id": call.id, "content": outcome})

        emit_step_end(step)
        # 带着观察进入下一圈

    return done(stop_reason="max_steps")            # 优雅截断：带原因，不当错误丢弃
```

这段代码里，ReAct 的三要素一一对应：`call_model` 产出推理与 `tool_calls`（Thought + Action），`dispatch` 的返回回灌成 `tool` 消息（Observation），`emit_*` 是旁路的可观测轨迹，`max_steps` 与 `stop_reason` 是护栏与优雅终止。

## 9. 常见陷阱与最佳实践

| 陷阱 | 现象 | 对策 |
| --- | --- | --- |
| 死循环 | 反复调同一个工具、同样参数 | 步数闸必须有；可加"连续重复调用"检测主动掐断 |
| 钻牛角尖 | 一条路走到黑、不换思路 | ReAct 本身不回头，严重时升级到 Reflexion |
| 上下文爆炸 | 工具返回超长，几轮就撑爆窗口 | 结果截断；旧观察压缩/摘要 |
| 幻觉工具名 | 模型调一个不存在的工具 | 执行器守安全边界，返回错误而非执行 |
| 把截断当错误 | 超预算直接报错、丢掉中间过程 | 用带原因的正常终止建模（见 7.4） |
| 文本解析 ReAct | 仍用正则抠 `Action:`，格式一乱就崩 | 改用原生工具调用（见第 4 节） |
| 工具描述含糊 | 模型选错工具 / 不会用 | 把工具 `description` 和参数 schema 写清楚 |

一条贯穿全局的最佳实践：**从大阶段很早就开始攒评测集**。ReAct 的每次改动（换提示、调工具、改并发）到底变好还是变坏，只有靠一组固定任务的轨迹/结果评测才能客观判断，这是工程与"调参玄学"的分界。

## 10. 主流框架里的 ReAct

读一眼框架怎么实现，能印证"现代 ReAct ≈ 原生工具调用循环"这个判断：

- **LangGraph** 提供预置的 `create_react_agent`，官方描述就是"在一个循环里调用工具，直到满足停止条件"——底层是 tool-calling 循环，并把状态、检查点、人类介入等能力挂在循环外围。官方同时建议：预置版适合快速起步，真正要掌控细节应学会自己搭循环（见 [LangGraph 文档](https://reference.langchain.com/python/langgraph.prebuilt/chat_agent_executor/create_react_agent)）。
- **OpenAI Agents SDK**、**Pydantic AI** 等框架的 agent loop 同样是"模型决定调工具 → 执行 → 回灌 → 再决定"，差别主要在类型安全、多 Agent 交接、可观测接入等外围工程，而非循环本身。

换言之，框架之间比拼的恰恰是第 6、7 节那些"模型外围的工程"，而非 ReAct 的核心循环——这再次说明可靠性住在循环工程里。

## 11. 小结：何时用、何时毕业

- **ReAct 的内核**是一个洞察：让模型**交错**地推理与行动，每步推理都建立在最新观察上。它比纯推理更可靠（有外部信息兜底）、比纯行动更会应变（有推理指挥）。
- **实现要用原生工具调用**（Thought=推理，Action=`tool_calls`，Observation=`tool` 消息），别再用脆弱的文本解析老路。
- **把裸循环变成生产级 ReAct** 的，是模型外围的八个部件与配套工程：推理引导、并行行动、错误即观察、三道预算闸与优雅终止、结构化可观测。
- **选型**：路径不确定、需随机应变的通用任务，默认 ReAct 起步；遇到"迷路 / 不回头 / 单路径 / 太慢太贵"中的某个痛点，再升级到 Plan-and-Execute、Reflexion、Tree-of-Thoughts、ReWOO / LLMCompiler——按需加复杂度，不要前置。

## 12. 参考

- Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models*, ICLR 2023. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)；[Google Research 博客](https://research.google/blog/react-synergizing-reasoning-and-acting-in-language-models/)
- [LangGraph `create_react_agent` 文档](https://reference.langchain.com/python/langgraph.prebuilt/chat_agent_executor/create_react_agent)
- 本系列：《最简工具循环》《架构模式总览》《工具调用(Function Calling)完全指南》

（本文引用的论文结论与框架说明均经改写归纳，以符合内容许可。）
