# 对重启后的 app-server 做真实推理验收

## 先确认传输协议

以目标版本的帮助、已安装客户端能力和官方 app-server 文档为准。版本间字段与传输可能变化，不把历史测试代码视为通用协议实现。

- stdio app-server 通常使用换行分隔的 JSON 消息。
- Unix socket 是传输地址，不保证其载荷为 JSON 行。它可能承载 HTTP Upgrade 后的 WebSocket。直接发送 JSON 行被断开，不能据此判断服务损坏。
- 若观察到 HTTP `101 Switching Protocols`，改用支持 Unix-domain socket 的 WebSocket 客户端。先检查已有库和版本；例如某些 Python `websockets` 版本提供 `unix_connect`。使用成熟实现处理握手、掩码、分片和 ping/pong，不临时拼一个只处理单帧的客户端。
- `codex app-server proxy` 的“转发 stdio 字节”不意味着它会把 JSON 行转换成 WebSocket 帧；检查该版本语义。
- 有鉴权的 socket 或 WebSocket 入口应复用受支持的本地客户端鉴权方式，不关闭服务鉴权。
- 若暂时只能通过相同配置的独立 stdio 实例验收，应明确区分“新实例推理成功”与“目标服务推理成功”。仍需补齐对实际重启服务的验证，不能用前者冒充后者。

参考官方协议说明：[Codex app-server](https://developers.openai.com/codex/app-server)。不依赖网页中的默认版本，必要时通过目标二进制生成的 schema 核对字段。

## 最小 RPC 序列

以下为消息结构示例，按实际版本调整字段。WebSocket 下每个 JSON 对象是一条文本消息；stdio 下每条对象后加换行。每次请求等待对应 `id` 的响应，期间继续读取并处理通知，不能假设下一条消息就是请求结果。

1. 初始化客户端。

```json
{"id":1,"method":"initialize","params":{"clientInfo":{"name":"codex_proxy_healthcheck","title":"Codex proxy healthcheck","version":"1.0.0"}}}
```

收到成功响应后，按版本要求发送通知：

```json
{"method":"initialized"}
```

2. 创建临时线程。`cwd` 使用服务可访问的临时目录；不要继承用户项目中的额外任务。仅在目标版本支持时传 `ephemeral`。

```json
{"id":2,"method":"thread/start","params":{"cwd":"/tmp","approvalPolicy":"never","sandbox":"read-only","ephemeral":true}}
```

记录返回的 `result.thread.id` 和实际模型。若用户指定了模型，保持该选择；否则使用服务原有默认模型。若本机禁用 user namespace 导致启动沙箱告警，先看实际 turn 是否受影响，不能自动提高执行权限。

3. 用返回的线程 ID 发起一轮推理。

```json
{"id":3,"method":"turn/start","params":{"threadId":"<returned-thread-id>","input":[{"type":"text","text":"Only reply with CODEX_PROXY_OK. Do not call tools."}]}}
```

4. 持续接收事件直到该线程该 turn 完成。

- `turn/start` 成功仅表示被接受。
- `item/agentMessage/delta` 是流式文本片段，不能把收到第一个片段当作整轮成功。
- 收集 `item/completed` 中 `type: agentMessage` 的最终 `text`，或按该版本等价的最终消息字段核对。
- 关联 `threadId` 与 `turn.id`，只验收自己发起的 turn，避免把其他客户端的成功通知算入结果。
- 必须收到 `turn/completed`，并检查 `params.turn.status == "completed"`、没有错误且文本符合测试要求。`failed`、`interrupted`、客户端断开或超时均不能判成功。

给连接和整轮请求设置有限超时，诊断用的整轮预算通常为 90–120 秒；按现场延迟调整。超时后若服务支持，定向中断自己创建的未完成 turn，关闭连接，并清理自己的子进程。重试前确认前一轮已结束，避免重复请求和孤儿客户端。不要自动执行工具或批准请求；若出现审批请求，终止该健康检查并查明原因。
