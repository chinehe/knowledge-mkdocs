## 1. 工具调用是什么

大语言模型（LLM）本质上只会做一件事：根据输入的文本，预测接着该输出什么文本。它没有权限也没有能力去查数据库、读文件、调 API、算一道精确的加法。**工具调用（Function Calling，也叫 Tool Use）就是给这个"只会说话的大脑"接上手脚的机制。**

但要先破除一个最常见的误解：

> **模型永远不会自己执行任何代码或函数。** 它做的只是输出一段结构化数据——"我想调用名为 `get_weather` 的工具，参数是 `{"city": "北京"}`"。真正去执行这个函数的，是你的程序。执行完，再把结果交回给模型。

所以"工具调用"是模型和你的程序之间的一次**协作**，不是模型单方面的动作。理解这一点，是理解后面所有细节、以及工具调用安全模型的基础：既然执行权始终在你手里，权限、校验、沙箱就都是你能把控的。

一次完整的工具调用是一个**回合循环**：

```mermaid
graph TD
    A[用户提问] --> B[把问题 + 工具清单发给模型]
    B --> C{模型怎么回复?}
    C -->|请求调用工具 X| D[你的程序执行工具 X]
    D --> E[把执行结果回灌给模型]
    E --> B
    C -->|不需要工具，直接回答| F[返回最终答案]
```

关键点：
- 调不调工具、调哪个、填什么参数，都是**模型自己判断**的，不是你用 `if-else` 写死的。
- 这是一个**循环**——模型可能基于上一次工具的结果，再请求调用下一个工具，直到它认为可以给出最终答案为止。

## 2. 一次完整回合的消息结构

和普通对话一样，工具调用也是围绕一个**消息列表**（`messages`）展开的。一个带工具的完整回合，消息列表会依次出现这几种角色：

| 顺序 | role | 内容 | 由谁产生 |
| --- | --- | --- | --- |
| 1 | `user` | 用户的问题 | 用户 |
| 2 | `assistant` | 空正文 + 一个"工具调用请求"（`tool_calls`） | 模型 |
| 3 | `tool` | 某次工具调用的执行结果，带 `tool_call_id` | 你的程序 |
| 4 | `assistant` | 基于工具结果的自然语言答复 | 模型 |

模型发出工具调用请求后会**停止生成**，等你把执行结果递回去，它才继续。这个"请求 → 执行 → 回灌"可能重复多次（多轮工具调用），直到模型不再需要工具、给出自然语言答复。

## 3. 工具定义：Schema 就是写给模型的 prompt

模型凭什么知道有哪些工具、每个工具要什么参数？全靠你在请求里塞进去的**工具定义**。一个工具定义包含三部分：名字、描述、参数的 JSON Schema。

```json
{
  "name": "get_weather",
  "description": "查询某个城市的实时天气",
  "parameters": {
    "type": "object",
    "properties": {
      "city": {"type": "string", "description": "城市名，使用中文，如 北京"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"], "description": "温度单位"}
    },
    "required": ["city"]
  }
}
```

这里最该记住的一句话：

> **工具的 `description` 和参数 Schema 不是文档注释，它们是 prompt 的一部分，直接参与模型的决策。**

几个直接影响模型行为的点：

- **`description` 的措辞决定选不选、怎么填**。描述含糊（比如只写 `"weather"`），模型可能选错工具，或把 `city` 填成英文 `"Beijing"`；描述写清"使用中文，如 北京"，它就会填 `"北京"`。
- **`enum` 是强约束**。给 `unit` 加了 `enum: ["celsius", "fahrenheit"]`，模型几乎不会冒出 `"F"`、`"华氏"` 这种自由值——比在描述里用文字叮嘱有效得多。
- **`required` 标明必填项**。没列进 `required` 的参数，模型可能省略。
- **每个参数都应该写 `description`**，告诉模型这个字段到底要什么。

一个经验法则：**能用 `enum` 约束的就别留自由文本，每个参数都认真写描述**。工具的可靠性，一大半取决于 Schema 写得好不好。

## 4. 结构化输出与工具调用的区别

工具调用常被和"结构化输出（Structured Output）"混为一谈，甚至当成同义词。它们底层相关，但用途不同，值得分清：

| | 工具调用（Function Calling） | 结构化输出（Structured Output / JSON Mode） |
| --- | --- | --- |
| 目的 | 让模型**决定去调用某个工具**并填好参数 | 让模型的**最终回答**符合某个 JSON 结构 |
| 产出 | 一个或多个 `tool_call`（工具名 + 参数） | 一段满足指定 Schema 的 JSON 文本 |
| 典型场景 | Agent 要"做事"（查天气、读文件） | 你要一个能直接 `parse` 的结果（抽取字段、分类打标） |

两者底层都可以依赖**约束解码（constrained decoding）**：在严格（strict）模式下，厂商在解码阶段用 Schema 当语法约束，保证输出一定合法。

一句话区分：**要模型"去干活"，用工具调用；要模型"吐一个我能直接读的结构化结果"，用结构化输出。**

## 5. 三大厂商的协议格式对照

工具调用是通用能力，但各家的"线格式（wire format）"并不统一。接多家模型时，这是必须心里有数的差异：

| 环节 | OpenAI Chat Completions | Anthropic Messages | Gemini |
| --- | --- | --- | --- |
| 传工具 | `tools: [{type:"function", function:{name, description, parameters}}]` | `tools: [{name, description, input_schema}]` | `tools: [{functionDeclarations:[...]}]` |
| 模型请求调用 | `message.tool_calls: [{id, function:{name, arguments}}]` | content 里一个 `{type:"tool_use", id, name, input}` 块 | 一个 `part` 里 `functionCall:{name, args}` |
| 回灌结果 | 一条 `role:"tool"` 消息，带 `tool_call_id` | `user` 消息里一个 `{type:"tool_result", tool_use_id, content}` 块 | 一个 `part` 里 `functionResponse:{name, response}` |
| 参数格式 | `arguments` 是 **JSON 字符串**（需再 parse） | `input` 是**对象** | `args` 是**对象** |
| 结束信号 | `finish_reason: "tool_calls"` | `stop_reason: "tool_use"` | 候选内含 `functionCall` |

最容易绊倒人的一条：**OpenAI 的 `arguments` 是被转义的 JSON 字符串**（例如 `"{\"city\": \"北京\"}"`），拿到后必须再 `json.loads` 一次；而 Anthropic / Gemini 直接给对象。这个差异在流式场景下还会放大（见第 7 节）。

> **为什么要做一个"协议适配层"？** 如果有 N 个客户端协议、M 个模型协议，两两直连是 N×M 种转换；如果中间立一个自有的规范化格式（Canonical），各协议只和它互转一次，就降成 N+M。接入的协议越多，这个收益越大。这是多协议网关的核心设计思想。

## 6. 调用变体：并行调用与 tool_choice

### 6.1 并行工具调用

当一个问题需要**多个互不依赖**的工具时，模型会在**一次响应里**返回多个工具调用。比如"北京和上海现在分别几度？"，模型可能一次性发出两个 `get_weather` 调用：

```json
"tool_calls": [
  {"id": "call_1", "index": 0, "function": {"name": "get_weather", "arguments": "{\"city\": \"北京\"}"}},
  {"id": "call_2", "index": 1, "function": {"name": "get_weather", "arguments": "{\"city\": \"上海\"}"}}
]
```

要点：
- `index` 用来区分这是第几个调用（流式拼接时尤其重要，见第 7 节）。
- 互不依赖的调用可以**并发执行**，省一个来回。
- 回灌时要为每个调用发**一条独立的 `tool` 消息**，各自用对应的 `tool_call_id` 对齐。

### 6.2 tool_choice：控制要不要调、调哪个

默认情况下模型自己决定调不调工具。但你可以显式控制：

| 取值（以 OpenAI 为例） | 含义 |
| --- | --- |
| `"auto"`（默认） | 模型自己决定调不调、调哪个 |
| `"none"` | 禁止调用工具，只许输出自然语言 |
| `"required"` | 必须调一个工具，但调哪个由模型选 |
| `{"type":"function","function":{"name":"get_weather"}}` | 强制调用指定的那个工具 |

Anthropic 用 `tool_choice: {type: "auto" | "any" | "tool"}`（`any` 相当于 `required`），Gemini 用 `function_calling_config.mode = AUTO | ANY | NONE`，语义一一对应。

典型用途：做"必须结构化抽取"的场景时，用 `required` 或指定工具，堵住模型"偷懒直接聊天"的路。

## 7. 流式工具调用：碎片累积状态机

非流式下，`arguments` 虽然是字符串，但至少是**完整**的一段。**流式（`stream: true`）下，这段字符串是被拆成很多小片逐块吐出来的**，你得自己拼。

以 OpenAI 为例，流式下工具调用的增量（delta）典型是这样到达的：

```
块1: tool_calls=[{index:0, id:"call_1", function:{name:"get_weather", arguments:""}}]
块2: tool_calls=[{index:0, function:{arguments:"{\"ci"}}]
块3: tool_calls=[{index:0, function:{arguments:"ty\": \""}}]
块4: tool_calls=[{index:0, function:{arguments:"北京\"}"}}]
...
末块: finish_reason="tool_calls"
```

规律（这就是你要写的状态机的全部逻辑）：

1. **`id` 和 `name` 通常只在某个 `index` 的第一个片里出现一次**，后续片只有 `arguments` 碎片，没有 `id`/`name`。
2. **`arguments` 要按 `index` 把碎片字符串拼接起来**，拼完整了才是合法 JSON，再 `json.loads`。
3. **`index` 是归并的唯一依据**——并行调用时，`index=0` 和 `index=1` 的碎片会交错到达，必须按 `index` 分别累积到不同的"桶"里。
4. 结束信号 `finish_reason: "tool_calls"` 出现在最后一块。

所以状态机的职责就是：**维护一个 `index → 正在累积的工具调用` 的字典，边收碎片边往对应桶里拼，收到结束信号时把每个桶的 `arguments` 定型。** 一个通用的累积器长这样：

```python
class ToolCallAccumulator:
    def __init__(self):
        self._calls = {}  # index -> {"id", "name", "arguments"}

    def add(self, index, call_id=None, name=None, arguments=""):
        slot = self._calls.setdefault(index, {"id": "", "name": "", "arguments": ""})
        if call_id:
            slot["id"] = call_id        # id 只在首片出现，赋值一次
        if name:
            slot["name"] = name         # name 同理
        if arguments:
            slot["arguments"] += arguments   # 碎片按 index 不断拼接

    def result(self):
        # 按 index 排序，保证并行调用顺序稳定
        return [self._calls[i] for i in sorted(self._calls)]
```

其它厂商的流式工具调用形态略有不同，但本质一样是"碎片累积"。例如 Anthropic 用 `content_block_start`（带 `id`/`name`）、`input_json_delta`（带 `partial_json` 碎片）、`content_block_stop` 三类事件来表达同一件事。

一个容易忽略的点：流式下，**推理内容（reasoning）、正文（content）、工具调用（tool_calls）三条线是混在一起、分阶段到达的**。处理时要能让三条累积线和谐共存，而不是互相覆盖。

## 8. 结果回灌的三段式与常见坑

模型发出工具调用后，你执行拿到结果，要把结果**作为消息加回历史**，再发一次请求，模型才能给出最终答复。回灌时消息列表必须按这个结构：

```json
[
  {"role": "user", "content": "北京现在天气怎么样？"},
  {"role": "assistant", "content": "", "tool_calls": [
    {"id": "call_1", "type": "function", "function": {"name": "get_weather", "arguments": "{\"city\":\"北京\"}"}}
  ]},
  {"role": "tool", "tool_call_id": "call_1", "content": "北京 12℃ 晴"}
]
```

必须记住的几条：

1. **带 `tool_calls` 的那条 assistant 消息，必须原样放回历史。** 这是最常见的翻车点——很多人只放了 `user` 和 `tool` 结果，漏了中间这条 assistant 消息，接口会直接报错。因为 `tool` 消息必须"有主"，它靠 `tool_call_id` 挂在某个 assistant 的工具调用上。
2. **`tool_call_id` 必须和当初那次调用的 `id` 完全一致。** 这是对齐"哪个结果对应哪次调用"的唯一钥匙。并行调用时，有几个 `tool_call` 就要有几条 `tool` 消息，各自对上各自的 `id`。
3. **`content` 是字符串。** 结构化结果就先 `json.dumps` 成字符串再放进去，模型自己会读。
4. **错误也是一种结果。** 工具抛异常时，不要让整个流程崩——把错误信息（如 `"错误：城市不存在"`）作为 `tool` 消息的内容回灌，模型能读懂并自我纠正（换参数重试，或换个说法）。

> **对 Agent 来说，工具报错不是"程序崩溃的理由"，而是"喂给模型的一条观察信息"。** 把错误转成结果回灌，模型往往能自己绕过障碍——这是玩具 Agent 和可用 Agent 的分水岭。

另外，工具结果可能很大（一个网页正文、一份长文档），直接回灌会迅速吃爆上下文窗口。生产中要对结果做**大小控制**（截断或摘要）。

## 9. 工程落地：定义与执行分层

把工具调用做成可维护的能力时，一个清晰的分层很有用：一个"工具"其实是两样东西粘在一起——

- **定义**（给模型看的）：`name` / `description` / 参数 Schema。这是协议无关的纯数据，用来序列化进请求。
- **执行器**（给你代码跑的）：真正干活的那个函数。

把这两副面孔分开，好处很明显：
- 模型调用层只认"定义"，不关心背后怎么执行；
- 工具的注册、执行、权限、沙箱集中在"执行器"这一侧管理；
- 加一个新工具，就是注册一个"定义 + 执行器"的配对，模型调用层一行都不用改。

再配合"工具注册表"（`name → 工具` 的映射）和"按签名自动生成 Schema"（从函数的类型注解推导参数 Schema），加工具的成本可以压到"写一个带类型注解的普通函数"这么低。这也是主流 Agent 框架（如工具装饰器 `@tool`）的通用做法。

## 10. 小结

| 主题 | 一句话要点 |
| --- | --- |
| 本质 | 模型只输出调用意图，执行权永远在你的程序 |
| 完整回合 | user → assistant(tool_calls) → tool(结果) → assistant(答复)，且是循环 |
| 工具定义 | `description` 和 `enum` 就是 prompt，直接左右模型行为 |
| 结构化输出 | 和工具调用不同：前者约束"最终回答"，后者是"去调工具" |
| 协议差异 | OpenAI 的 `arguments` 是字符串；Anthropic/Gemini 是对象 |
| 调用变体 | 并行调用靠 `index` 区分；`tool_choice` 控制调不调、调哪个 |
| 流式 | 碎片按 `index` 累积，`id`/`name` 只在首片，`arguments` 要拼接 |
| 回灌 | 带 `tool_calls` 的 assistant 消息必须原样放回；错误也作为结果回灌 |
| 工程 | 把"定义"与"执行器"分层，加工具的成本降到最低 |

工具调用是 Agent 的最底层地基。把这一层的协议细节吃透，再往上叠循环、记忆、规划、多 Agent，都只是在这个骨架上做加法。
