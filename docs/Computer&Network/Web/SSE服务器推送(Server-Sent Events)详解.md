@[TOC]

SSE（Server-Sent Events，服务器发送事件）是一种让服务器可以持续向浏览器推送数据的 Web 技术。它基于普通的 HTTP 长连接，协议简单、浏览器原生支持，特别适合"服务器单向、源源不断地把数据推给客户端"的场景。本文从它解决的问题讲起，梳理传输协议与帧格式，给出服务端与客户端的实现方式，并记录几个实现时容易踩到的坑。

## 1. SSE 是什么

传统的 HTTP 请求是"一问一答"：客户端发一个请求，服务器回一个响应，连接随即结束。如果客户端想知道服务器端的最新变化，只能不停地再发请求去问。SSE 打破了这个节奏：客户端发起一次请求后，服务器**保持连接不关闭**，在同一条连接上陆续写入一个个事件，客户端按事件逐个接收。

它的核心特征是**单向**：数据只从服务器流向客户端。客户端一旦建立连接，就只负责接收，不能通过这条连接往回发数据（要发数据得另开普通请求）。

### 1.1 典型适用场景

SSE 擅长"服务器主动、持续、单向下发"的场景：

- **进度推送**：后台任务（导出、转码、批处理）执行时，把百分比进度实时推给前端进度条。
- **通知与状态更新**：站内消息、订单状态变化、监控告警，服务器一有新事件就推送。
- **大模型逐字输出**：这是近年最常见的 SSE 用例。大模型生成文本是逐 token 产出的，服务端边收到增量边通过 SSE 推给前端，前端就能实现"打字机"式的逐字显示，而不必等整段文本生成完。
- **实时数据流**：股价、赛事比分、日志尾随（tail）等持续变化的只读数据。

这些场景的共同点是：**客户端只需要听，不需要在同一通道里说**。只要满足这一点，SSE 往往是比 WebSocket 更轻的选择。

## 2. 与轮询 / 长轮询 / WebSocket 的对比

要理解该不该用 SSE，先看看它和其它几种"获取服务器最新数据"方案的区别。

### 2.1 几种方案的工作方式

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    Note over C,S: 短轮询：反复发请求问"有没有新数据"
    C->>S: GET /updates
    S-->>C: 200 （暂无新数据）
    C->>S: GET /updates（隔几秒再问）
    S-->>C: 200 （有新数据）
    Note over C,S: 长轮询：请求挂起直到有数据或超时
    C->>S: GET /updates
    S-->>C: 200 （一直等到有数据才返回）
    C->>S: GET /updates（马上再挂起）
    Note over C,S: SSE：一次连接，服务器持续推多条事件
    C->>S: GET /stream
    S-->>C: event 1
    S-->>C: event 2
    S-->>C: event 3 ...
```

### 2.2 对比表

| 方案 | 方向 | 连接 | 实时性 | 开销 | 适用 |
|---|---|---|---|---|---|
| 短轮询 | 客户端拉 | 每次新建 | 差（受轮询间隔限制） | 大量空请求 | 实现最简单、实时性要求低 |
| 长轮询 | 客户端拉（挂起） | 每条数据一次往返 | 中 | 比短轮询省，但仍频繁重连 | 不支持 SSE/WS 的老环境兜底 |
| SSE | 服务器→客户端单向 | 一条长连接 | 好 | 小（单连接持续推） | 服务器单向推送只读数据 |
| WebSocket | 双向 | 一条长连接（全双工） | 好 | 小，但协议更重 | 客户端与服务器需要双向实时通信 |

### 2.3 何时选 SSE

选 SSE 的判断标准很直接：**数据是不是只需要服务器单向推给客户端**。

- 如果客户端不需要通过同一条通道持续向服务器发消息（如聊天室里双方互发、协同编辑、在线游戏），那么 SSE 足够，且比 WebSocket 更省心：
  - 它就是普通 HTTP，天然穿透大多数代理、防火墙，不需要协议升级握手。
  - 浏览器内置 `EventSource`，自带**自动重连**和断点续传（`Last-Event-ID`），这些在 WebSocket 里要自己实现。
  - 服务端实现简单，返回一个持续写入的 HTTP 响应即可。
- 如果确实需要**双向**实时通信，选 WebSocket。
- 如果实时性要求很低、或运行环境太老不支持长连接，短轮询 / 长轮询作为兜底。

> 💡 **一句话**：单向只读推送用 SSE，双向交互用 WebSocket。

SSE 的主要限制：它只支持文本（UTF-8），不适合传二进制；另外在 HTTP/1.1 下，浏览器对**同一域名**的并发连接数有上限（通常 6 条），每个 SSE 连接都会占用一个，连接开得多容易把额度用光——在 HTTP/2 下这个问题因多路复用而大为缓解。

## 3. 传输与帧格式

SSE 的协议非常简单，本质上是一段**带特定格式的纯文本流**。

### 3.1 响应头

服务器的响应必须声明内容类型为 `text/event-stream`：

```
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

浏览器的 `EventSource` 看到 `text/event-stream`，就知道这是一条事件流，会持续读取而不是等整体响应结束。

### 3.2 帧（事件）格式

事件流由一行行文本组成，每行是 `字段: 值` 的形式。一个事件由若干字段行构成，**以一个空行（即连续两个换行 `\n\n`）表示该事件结束**。常用字段：

| 字段 | 作用 |
|---|---|
| `data:` | 事件的数据内容，这是唯一必需的字段；可以有多行 |
| `event:` | 事件名（类型）。客户端可按名字分别监听；不写则默认是 `message` 事件 |
| `id:` | 事件 ID。浏览器会记住最后一个 ID，用于断线重连时续传（见第 11 节） |
| `retry:` | 建议的重连等待时间，单位毫秒；影响客户端断线后多久重连 |

一个完整的事件示例：

```
event: progress
id: 42
data: {"percent": 60}

```

> 注意末尾那个空行——它是事件的结束标志，不能省略。

### 3.3 注释行

以冒号 `:` 开头的行是**注释**，客户端会忽略其内容。它常用来做**心跳保活**：当一段时间没有真实事件时，服务器定期发一行注释（如 `: keep-alive`），避免中间的代理或负载均衡因连接长时间空闲而把它断掉。

```
: 这是注释，客户端忽略它，用于保持连接活跃

```

## 4. data 的多行与 JSON 约定

`data:` 字段有一个关键约束：**值里不能包含裸换行符**。因为换行在 SSE 里是分隔符——单个 `\n` 分隔同一事件内的多行，`\n\n` 分隔不同事件。

### 4.1 多行文本

如果要发一段多行文本，需要拆成多个 `data:` 行，客户端会把它们用 `\n` 拼回去：

```
data: 第一行
data: 第二行

```

客户端收到的 `data` 就是 `第一行\n第二行`。

### 4.2 结构化数据用 JSON

实际开发中，推荐把结构化数据（对象、数组）**JSON 序列化成一行**再放进 `data`：

```
data: {"type":"delta","content":"你好"}

```

这样做有两个好处：

1. JSON 序列化会把字符串里的换行转义成 `\n`（两个字符），天然不会产生裸换行，不会破坏帧格式。
2. 客户端只要对 `data` 做一次 `JSON.parse` 就能拿到结构化对象，解析简单。

序列化时注意：若内容含非 ASCII 字符（如中文），根据所用语言库的默认行为决定是否关闭 ASCII 转义（例如保留中文原样而不是转成 `\uXXXX`），这只影响传输体积和可读性，不影响正确性。

## 5. 服务端实现（Python / FastAPI 示例）

SSE 服务端的核心就是：返回一个**不会立即结束的 HTTP 响应**，在其中逐段写出符合帧格式的文本。在 FastAPI 里，用 `StreamingResponse` 包裹一个异步生成器即可，媒体类型设为 `text/event-stream`。

先写一个把字段拼成 SSE 事件的小工具函数：

```python
import json

def sse_event(event: str, data: dict) -> str:
    """把一个事件拼成 SSE 文本：event 行 + 一行 JSON 的 data + 空行结束。"""
    payload = json.dumps(data, ensure_ascii=False)
    return f"event: {event}\ndata: {payload}\n\n"
```

然后用一个异步生成器逐段 `yield` 事件，交给 `StreamingResponse`：

```python
import asyncio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def event_stream():
    # 开始事件
    yield sse_event("meta", {"status": "start"})
    # 持续推送若干进度事件
    for percent in range(0, 101, 20):
        await asyncio.sleep(0.5)
        yield sse_event("progress", {"percent": percent})
    # 结束事件
    yield sse_event("done", {})

@app.get("/stream")
async def stream():
    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

要点：

- 生成器每 `yield` 一个字符串，框架就把它作为响应体的一部分立即发出，不等整个生成器跑完。
- 生成器自然结束，响应才结束，连接关闭。
- `media_type="text/event-stream"` 必须设置，否则浏览器不会按事件流处理。

## 6. 关键响应头

两个响应头对 SSE 能否"实时"下发至关重要：

- **`Cache-Control: no-cache`**：禁止浏览器或中间缓存缓存这条响应。事件流是实时内容，缓存毫无意义，还可能导致客户端拿到旧数据。
- **`X-Accel-Buffering: no`**：告诉反向代理（如 Nginx）**不要缓冲**这条响应。

第二个尤其容易被忽略，它对应一个典型的坑：

> ⚠️ **现象**：本地直连后端时 SSE 逐字下发正常，一旦走了 Nginx 等反向代理，前端却要等很久、甚至等整段生成完才一次性收到全部内容。
>
> **原因**：反向代理默认会缓冲后端响应，攒够一块或等响应结束才转发给客户端。对流式响应来说，这会把"逐段推送"变成"攒一大坨再发"，实时性尽失。
>
> **解决**：在 SSE 响应里加 `X-Accel-Buffering: no`，让支持该头的代理对这条响应关闭缓冲、来一段转发一段。某些环境还需在代理配置里显式关闭对应路径的 `proxy_buffering`。

## 7. 典型用例：转发上游大模型的流式输出

把大模型的流式回答通过 SSE 转发给前端，是现在最常见的 SSE 应用。它的数据流是一条"链"：

```mermaid
flowchart LR
    A[浏览器 EventSource] -->|1 发起请求| B[自己的后端]
    B -->|2 stream=True 调用| C[大模型端点]
    C -->|3 逐 chunk 返回增量| B
    B -->|4 逐段 SSE data 下发| A
```

后端作为"中间人"：一边用流式方式消费上游大模型的增量，一边把增量实时包装成 SSE 事件下发给前端。大模型服务通常提供 **OpenAI 兼容端点**，可以用 `AsyncOpenAI` 客户端连接，只要把 `base_url` 指向对应端点、带上 `api_key` 即可。

消费上游流式输出的客户端封装：

```python
from collections.abc import AsyncIterator
from openai import AsyncOpenAI

async def stream_llm(
    base_url: str, api_key: str, model: str, messages: list[dict]
) -> AsyncIterator[str]:
    """逐段产出大模型生成的文本增量。"""
    client = AsyncOpenAI(base_url=base_url, api_key=api_key)
    try:
        stream = await client.chat.completions.create(
            model=model, messages=messages, stream=True,
        )
        async for chunk in stream:
            if not chunk.choices:        # 有的 chunk（如仅带用量统计）没有 choices
                continue
            delta = chunk.choices[0].delta.content
            if delta:
                yield delta
    finally:
        await client.close()
```

关键点：`stream=True` 让接口返回一个可异步迭代的流；每个 `chunk` 的增量文本在 `chunk.choices[0].delta.content`，可能为空（比如首个 chunk 只带角色信息、或末尾 chunk 只带统计），需要判空跳过。

把它接到 SSE 生成器里，边收边发：

```python
async def chat_event_stream(base_url, api_key, model, messages):
    yield sse_event("meta", {"status": "start"})
    async for delta in stream_llm(base_url, api_key, model, messages):
        yield sse_event("delta", {"content": delta})   # 每个增量一个事件
    yield sse_event("done", {})
```

前端收到一连串 `delta` 事件，把 `content` 依次拼接并渲染，就是逐字出现的打字机效果。

## 8. 一个与请求生命周期相关的坑：流式响应里的数据库会话

在用 FastAPI 做"边推流、边把结果落库"时，有一个与依赖注入生命周期相关的坑。

> ⚠️ **现象**：在流式生成器里使用通过依赖注入拿到的数据库会话（session）去写库，报错提示会话已关闭 / 已被释放，或写库静默失效。
>
> **原因**：带 `yield` 的依赖（如 `yield` 出一个 session、在 `finally` 里关闭它）属于"请求级"资源。在较新版本的框架中，这类依赖的清理（`finally` 部分）会在**流式响应正式开始发送之前**就执行。也就是说，当生成器真正开始逐段推数据时，请求注入的那个 session 早已被关闭，再用它写库自然出错。
>
> **解决**：不要在流式生成器内部依赖"请求注入"的 session。改用**应用级的会话工厂**——在应用启动时创建一个 `sessionmaker` 并挂在应用状态（如 `app.state.session_factory`）上，在生成器内部用这个工厂**另开一个新 session** 来落库，用完即关。请求级 session 只用在进入流式响应之前的准备阶段（校验、读取历史等）。

对应的结构大致如下：

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker
from fastapi import Request
from fastapi.responses import StreamingResponse

@app.post("/chat")
async def chat(request: Request):
    # 准备阶段：此时请求级 session 仍可用，做校验/读历史
    prepared = await prepare(...)
    # 流式阶段：改用应用级工厂，另开 session
    session_factory: async_sessionmaker[AsyncSession] = request.app.state.session_factory
    return StreamingResponse(
        run_stream(prepared, session_factory),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )

async def run_stream(prepared, session_factory):
    answer_parts = []
    async for delta in stream_llm(...):
        answer_parts.append(delta)
        yield sse_event("delta", {"content": delta})
    # 流结束后，用新开的 session 落库
    async with session_factory() as session:
        session.add(build_record("".join(answer_parts)))
        await session.commit()
    yield sse_event("done", {})
```

> 💡 **通用规律**：流式响应的生成器执行时机**晚于**请求级依赖的清理时机。凡是生成器内还要用到的资源（数据库连接、文件句柄、外部客户端），都应在生成器自己的作用域里创建和释放，而不是依赖请求级注入的实例。

## 9. 客户端消费：浏览器 EventSource

浏览器原生提供 `EventSource` 来消费 SSE，用起来很简单：

```javascript
const es = new EventSource("/stream");

// 监听默认的 message 事件（服务端未写 event: 字段时）
es.onmessage = (e) => {
  console.log("收到:", e.data);
};

// 按事件名监听具体事件
es.addEventListener("delta", (e) => {
  const payload = JSON.parse(e.data);   // data 是一行 JSON
  appendText(payload.content);
});

es.addEventListener("done", () => {
  es.close();                            // 流结束，主动关闭
});

// 出错时触发（断线时浏览器会自动尝试重连）
es.onerror = (err) => {
  console.warn("连接出错或中断", err);
};
```

要点：

- 服务端写了 `event: xxx` 的事件，用 `addEventListener("xxx", ...)` 监听；没写 `event:` 的事件走 `onmessage`。
- `e.data` 是字符串，若约定用 JSON 传输，自己 `JSON.parse`。
- `EventSource` **自带自动重连**：连接意外断开时，它会在一段时间后自动重新发起请求，无需手动处理。
- 不再需要时调用 `es.close()`，否则它会一直保持（并在断线后不停重连）。

> 💡 `EventSource` 的原生 API 只支持 GET，且不能自定义请求头（比如带 `Authorization`）。需要自定义头或用 POST 发起 SSE 时，常改用 `fetch` + `ReadableStream` 自己解析事件流，或借助第三方库。下一节展开这种做法。

## 10. 客户端消费（进阶）：用 fetch + ReadableStream 消费 SSE

`EventSource` 虽然省事，但限制很硬：**只能发 GET、不能自定义请求头、不能带请求体**。于是两类常见需求它都满足不了：

- 流式接口需要**鉴权**，要在请求里带 `Authorization: Bearer <token>` 这样的头。
- 发起流式请求需要**提交数据**（比如一段较长的输入），得用 POST 带请求体。

这时就绕开 `EventSource`，用 `fetch` 拿到响应后，自己读取并解析事件流。

### 10.1 读取响应体：getReader + TextDecoder

`fetch` 的响应体 `response.body` 是一个 `ReadableStream`，通过 `getReader()` 拿到读取器，循环调用 `read()` 逐块读取二进制数据（`Uint8Array`）。再用 `TextDecoder` 把字节解码成文本：

```typescript
const reader = response.body.getReader()
const decoder = new TextDecoder()
while (true) {
  const { done, value } = await reader.read()
  if (done) break
  const text = decoder.decode(value, { stream: true })
  // ...累积并解析
}
```

关键是解码要传 **`{ stream: true }`**：网络分块（chunk）是按字节切的，一个多字节的 UTF-8 字符（如中文占 3 字节）可能正好被切在两个 chunk 的边界上。`stream: true` 让 `TextDecoder` 记住上一块末尾那半个字符，等下一块补齐后再输出，避免解出乱码。

### 10.2 按空行切出完整事件帧

最容易出错的一点：**网络分块的边界和 SSE 事件边界毫无关系**。一个 chunk 里可能有半个事件，也可能有好几个事件。所以不能拿到一块就当一个事件解析，必须用一个 **buffer 累积**已到达的文本，循环查找事件分隔符——空行 `\n\n`，每找到一个就切出一个完整帧交给解析函数，**剩下的半截留在 buffer 里等下次**：

```typescript
let buffer = ''
// 在 read() 循环内：
buffer += decoder.decode(value, { stream: true })
let sep = buffer.indexOf('\n\n')
while (sep !== -1) {
  const frame = buffer.slice(0, sep)   // 一个完整帧
  buffer = buffer.slice(sep + 2)       // 跳过 \n\n，保留剩余
  handleFrame(frame, handlers)
  sep = buffer.indexOf('\n\n')
}
```

解析单帧的逻辑和 SSE 帧格式一一对应：逐行分辨 `event:` 与 `data:` 前缀，`data` 可能多行、累积后拼起来做一次 `JSON.parse`，再按事件名分派到对应回调：

```typescript
interface StreamHandlers {
  onMeta?: (data: { id: string }) => void
  onDelta?: (content: string) => void
  onError?: (message: string) => void
}

function handleFrame(frame: string, handlers: StreamHandlers): void {
  let event = 'message'              // 未写 event: 时默认 message
  const dataLines: string[] = []
  for (const line of frame.split('\n')) {
    if (line.startsWith('event:')) {
      event = line.slice(6).trim()
    } else if (line.startsWith('data:')) {
      dataLines.push(line.slice(5).trim())
    }
  }
  if (dataLines.length === 0) return

  const data = JSON.parse(dataLines.join('\n'))
  switch (event) {
    case 'meta':  handlers.onMeta?.(data); break
    case 'delta': handlers.onDelta?.(data.content); break
    case 'error': handlers.onError?.(data.message); break
    // done：流自然结束即完成，无需处理
  }
}
```

### 10.3 取消：AbortController

手写的流没有 `EventSource.close()`，用 **`AbortController`** 来中断：把它的 `signal` 传给 `fetch`，需要停止时调用 `controller.abort()`：

```typescript
const controller = new AbortController()
consumeStream(body, handlers, controller.signal)
// 需要停止时（如用户点"停止"、组件卸载）：
controller.abort()
```

中断时正在挂起的 `read()` 会抛出一个 `name === 'AbortError'` 的错误。这是**用户主动停止**，不是故障，应当识别出来按正常流程结束，不要当成错误弹提示：

```typescript
try {
  // ...read() 循环
} catch (err) {
  if ((err as Error).name === 'AbortError') return   // 主动取消，正常退出
  throw err
}
```

### 10.4 鉴权与令牌过期

用 `fetch` 手写请求，**不会经过 axios 这类封装实例的拦截器**，所以拦截器里自动加 `Authorization`、自动刷新令牌的那套逻辑对它不生效，这两件事得自己做：

1. 发请求前自己从令牌存储里取出 access token，放进请求头。
2. 若开流时响应状态是 **401**（令牌过期），刷新一次令牌，再用新令牌**重发**这条流式请求。

刷新令牌本身应当复用项目里已有的"单飞刷新"（single-flight）逻辑——同一时刻只允许一个刷新请求在途，并发的 401 共享同一个刷新结果，避免重复刷新。这里只需调用它拿到新令牌，无需重复实现。

### 10.5 完整示例

把以上几点合到一起，一个通用的消费函数大致如下（假设已有 `getAccessToken()` 与单飞刷新 `runSingleFlightRefresh()`）：

```typescript
// 发起一次带鉴权头的 POST SSE 请求
function openStream(body: unknown, token: string | null, signal?: AbortSignal) {
  return fetch('/api/stream', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
    },
    body: JSON.stringify(body),
    signal,
  })
}

// 用 fetch 打开并消费一条 SSE 流
export async function consumeStream(
  body: unknown,
  handlers: StreamHandlers,
  signal?: AbortSignal,
): Promise<void> {
  let resp = await openStream(body, getAccessToken(), signal)

  // 开流即 401：刷新一次令牌，用新令牌重发（复用全局单飞刷新）
  if (resp.status === 401) {
    const newToken = await runSingleFlightRefresh()
    resp = await openStream(body, newToken, signal)
  }
  if (!resp.ok || !resp.body) {
    throw new Error('打开事件流失败')
  }

  const reader = resp.body.getReader()
  const decoder = new TextDecoder()
  let buffer = ''
  try {
    while (true) {
      const { done, value } = await reader.read()
      if (done) break
      buffer += decoder.decode(value, { stream: true })   // 增量解码，防截断
      let sep = buffer.indexOf('\n\n')                     // 按空行切出完整帧
      while (sep !== -1) {
        const frame = buffer.slice(0, sep)
        buffer = buffer.slice(sep + 2)
        handleFrame(frame, handlers)
        sep = buffer.indexOf('\n\n')
      }
    }
  } catch (err) {
    if ((err as Error).name === 'AbortError') return       // 主动取消，正常退出
    throw err
  }
}
```

### 10.6 取舍

`fetch` 方案用更多的手写代码，换来了 `EventSource` 给不了的自由：

| 能力 | EventSource | fetch + ReadableStream |
|---|---|---|
| 自定义请求头 / 鉴权 | 不支持 | 支持 |
| POST / 带请求体 | 不支持 | 支持 |
| 取消 | `close()` 现成 | 用 `AbortController` 手动 |
| 自动重连 | **内置** | 要自己实现 |
| `Last-Event-ID` 续传 | **内置** | 要自己实现 |

> 💡 **通用规律**：`EventSource` 把自动重连和断点续传（见下一节）包办了，代价是请求方式被锁死在无头的 GET；`fetch` 换来 POST、自定义头和可控的取消，代价是重连与续传都得自己写。按"要不要自定义请求"和"要不要自动重连"来选，而不是默认用哪一个。

## 11. 断线重连与 Last-Event-ID

SSE 内建了一套轻量的断点续传机制，由 `id:` 和 `retry:` 两个字段配合完成。

### 11.1 retry：控制重连间隔

服务端可以用 `retry:` 告诉客户端断线后等多久再重连（毫秒）：

```
retry: 3000
data: hello

```

客户端收到后，会把默认重连间隔改为 3 秒。

### 11.2 id 与 Last-Event-ID：断点续传

当服务端给事件带上 `id:` 时，浏览器会记住**最后一次成功收到的事件 ID**。一旦连接断开并自动重连，浏览器会在重连请求里带上一个请求头 `Last-Event-ID`，值就是那个记住的 ID：

```
Last-Event-ID: 42
```

服务端读到这个头，就知道客户端已经收到哪里了，可以**从该 ID 之后继续推送**，避免漏发或重发。整个过程如下：

```mermaid
sequenceDiagram
    participant C as 浏览器
    participant S as 服务器
    S-->>C: id: 41 \n data: ...
    S-->>C: id: 42 \n data: ...
    Note over C,S: 连接意外断开
    C->>S: 自动重连，携带 Last-Event-ID: 42
    S-->>C: id: 43 \n data: ...（从 42 之后续推）
```

要让续传真正生效，服务端需要满足两个条件：

1. 发送事件时带上单调递增、可定位的 `id:`。
2. 处理重连请求时读取 `Last-Event-ID` 请求头，据此决定从哪里接着发。

如果服务端不实现这套逻辑，`EventSource` 仍会自动重连，只是每次都从头开始推——重连能力有，续传能力无。是否需要续传取决于业务：进度条这类"只关心最新状态"的场景可以不续传，而不能丢事件的消息流则应当实现。

## 12. 排查：流式"一下子全出来"缓冲在哪一层

> ⚠️ **现象**：服务端明明是逐段推送的，前端却看不到"逐字出现"，而是等了一会儿、整段内容一次性冒出来。

这类问题的根源几乎都是**某一层把流攒起来了**：数据其实是一段段产生的，但在从服务端到浏览器的链路上被某个环节缓冲，直到攒满或流结束才一次性放行。排查的思路是**沿链路逐层测试，看分块到达的时机，定位缓冲发生在哪一层**。

### 12.1 用 curl -N 逐层测试

`curl -N`（`--no-buffer`）会关闭 curl 自身的输出缓冲，收到一段就打印一段，所以它能如实反映"分块到达的节奏"。把它依次指向链路上的每一层，就能二分出缓冲点：先直连后端，再经过开发代理，看哪一层开始"攒"：

```bash
# 1) 直连后端端口：如果这里就是整段一次到达，问题在后端本身
curl -N http://localhost:8000/api/stream

# 2) 经过前端开发服务器 / 反向代理：和上一步对比，如果这里才开始攒，问题在代理层
curl -N http://localhost:5173/api/stream
```

要更直观地看到达节奏，可以给每行输出打上时间戳，观察各段之间的时间间隔：

```bash
curl -N http://localhost:8000/api/stream | while IFS= read -r line; do
  printf '%s  %s\n' "$(date '+%H:%M:%S.%3N')" "$line"
done
```

如果时间戳是一段段错开的，说明流式正常；如果所有行的时间戳几乎相同，说明在这一层之前就被攒成了一坨。curl 看到的是正常分段、而浏览器里却是一次性出现，那问题就落在**前端渲染**，而非传输。

### 12.2 常见缓冲源

- **反向代理缓冲**：代理默认会缓冲后端响应再转发，这是最常见的一层（详见 §6）。`curl -N` 分别测"代理前"和"代理后"即可验证是不是它，解决办法是关闭该路径的代理缓冲、并在响应里带上禁用缓冲的头。
- **响应被压缩**：如果链路上有 GZip / Brotli 之类的压缩中间件对这条响应生效，流式会被**强制整条缓冲**——压缩需要先攒够数据才能压出一块，这与"来一段发一段"天然矛盾。所以**流式响应不应启用压缩**，应在压缩中间件里排除 `text/event-stream` 或对应路径。
- **前端渲染**：数据其实是增量到达的（`curl -N` 能证明），但界面没有在每次增量到来时重新渲染，于是看起来像一次性出现。这属于前端框架的响应式 / 渲染更新问题，与传输无关，按所用框架的响应式机制排查即可。

### 12.3 一个开发环境小坑：IPv4 vs IPv6

> ⚠️ **现象**：本地 dev server 已经启动，用 `curl http://127.0.0.1:<端口>` 却连不上或收到空响应。
>
> **原因**：有些开发服务器默认只监听 IPv6 回环地址 `[::1]`，而 `127.0.0.1` 是 IPv4，两者并不互通，于是 IPv4 请求打不到只听 IPv6 的进程上。
>
> **解决**：改用 IPv6 回环地址访问，即 `curl -N 'http://[::1]:<端口>/...'`（方括号是 URL 里写 IPv6 地址的语法）。排查本地网络问题时，先确认服务到底监听在 IPv4 还是 IPv6（查看启动日志或用 `lsof`/`netstat` 看监听地址），避免把"地址族不匹配"误判成服务没起来。

## 13. 小结

SSE 用最朴素的 HTTP 长连接，解决了"服务器单向持续推送"这一大类需求。它的协议只有几条字段规则，浏览器原生支持且自带重连，实现与运维成本都低于 WebSocket。使用时记住几个要点：

- 响应类型必须是 `text/event-stream`，事件以空行分隔，`data` 不能含裸换行，结构化数据序列化成一行 JSON。
- 加 `Cache-Control: no-cache` 和 `X-Accel-Buffering: no`，避免缓存和代理缓冲毁掉实时性。
- 服务端返回持续 `yield` 事件的流式响应；流式生成器内要用的资源（尤其数据库会话）在生成器自己的作用域里创建，别依赖请求级注入。
- 需要断点续传时，用 `id:` + `Last-Event-ID` 配合，并在服务端实现续推逻辑。
- 客户端优先用 `EventSource`（自带重连与续传）；要带鉴权头或用 POST，就用 `fetch` + `ReadableStream`：`getReader()` 逐块读、`TextDecoder({ stream: true })` 增量解码、用 buffer 按空行切帧，自行处理取消、刷新令牌与重连。
- 流式"整段才冒出来"时，用 `curl -N` 沿链路逐层测，定位是代理缓冲、响应被压缩，还是前端没按增量重渲染。

当需求是"客户端只听、服务器只说"时，SSE 通常是最省事、最合适的那一个。
