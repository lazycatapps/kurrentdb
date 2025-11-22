# KurrentDB 快速开始

本指南面向在懒猫平台上部署了 KurrentDB 的用户，介绍入口页面、离线调试助手的使用方式，以及如何快速验证写入/读取能力。

## 1. 环境信息

- **访问域名**：部署成功后可在 Lazycat 控制台看到实际域名，例如 `https://kurrentdb.{box-name}.heiyu.space`。
- **HTTP/AtomPub**：API 基础地址为 `http://<域名>:2113/`，默认凭据 `admin / changeit`。
- **gRPC/EventStore 协议**：监听 `1113` 端口，可用于 SDK 或投影程序。
- 建议先在浏览器访问 `https://kurrentdb.{box-name}.heiyu.space/index.html` 确认页面可用。

## 2. 浏览介绍页（index.html）

介绍页会自动检测当前域名并展示：

1. **访问入口**：HTTP / AtomPub 链接、gRPC 终端、实例域名等，点击即可复制或跳转。
2. **快速命令**：提供追加/读取事件的 `curl` 模板，自动替换成实际域名，方便终端验证。
3. **调试助手**：在 “HTTP API 调试助手” 区域点击“下载调试助手”，可以获得离线 HTML，用于在 HTTPS 环境下绕过 Mixed Content 限制。
4. **运维信息**：持久化路径、常见 API、排障提示等，便于将 KurrentDB 纳入备份/监控体系。

## 3. 下载并配置调试助手（test.html）

1. 在介绍页点击“下载调试助手”，浏览器会保存 `kurrentdb-helper-<域名>.html`，文件已内嵌当前实例地址。
2. 双击打开文件（file:// 协议即可），若需要在其他环境访问，可通过命令行复制到目标机器再打开。
3. 页面顶部的 `Base URL`、`hostHint` 会显示 `http://<域名>:2113/`；若需连接不同实例，可在输入框中手动修改。
4. 用户名/密码默认为 `admin / changeit`，如在 Lazycat 控制台中自定义了凭据，请同步更新。

## 4. 使用调试助手验证功能

### 4.1 基础连通性
1. 在 “Connection” 区域点击 `Check Status`，确认服务可访问。
2. 点击 `Fetch Root Document`（Accept: application/vnd.eventstore.atom+json），可查看 EventStore 根文档，确保 AtomPub 正常响应。

### 4.2 读取事件
1. 在 “Browse Stream” 区域输入流名称（默认 `demo-stream`）。
2. 选择方向（Backward/Forward）和事件条数（1-1000）。
3. 点击 `Load Stream Events`，结果 JSON 将显示在底部 Response 面板，用于检查事件头/体、链接、ETag 等。

### 4.3 追加事件
1. “Append Event” 区域填写流名、事件类型，可选事件 ID（为空则自动生成 UUID）。
2. 在 JSON Payload 中粘贴业务数据，点击 `Append Event`。
3. 操作成功后，返回读取面板或在介绍页提供的 curl 命令中验证新事件是否存在。

### 4.4 CLI 快速验证

介绍页内置的 `curl` 示例同样使用自动域名：

```bash
curl 'http://<域名>:2113/streams/demo-stream' \
  -u admin:changeit \
  -H 'accept: application/json' \
  -H 'content-type: application/json' \
  -H 'es-eventtype: order-created' \
  -H 'es-eventid: <UUID>' \
  --data-raw '{"orderId":"demo-001"}'
```

可搭配第二个 `curl` 读取命令，验证 REST API 行为与调试助手一致。

## 5. 常见问题

- **Mixed Content**：HTTPS 页面访问 HTTP API 会被浏览器拦截。解决方式是使用下载的离线助手，或直接在本地用 `file://test.html` 打开。
- **凭据失效**：若修改了 admin 密码，需要同步更新调试助手和 curl 示例中的用户名/密码。
- **事件不可见**：确保读取和写入使用相同的流名称；必要时将 Max Events 调整为更大值，并检查方向设置是否正确。
- **下载文件提示语法错误**：旧版浏览器可能缓存了早期的助手，清空浏览器缓存或重新下载最新页面。

## 6. 参考与下一步

- 懒猫控制台 “文件” 标签可查看 `/var/lib/kurrentdb`、`/var/log/kurrentdb` 的持久化数据，方便备份或导出。
- 可在介绍页新增自定义脚本/提示，帮助团队成员入门。
- 若需在 CI 或自动化脚本中使用，可将调试助手中的请求逻辑迁移到 shell/Go/Node 客户端，并引用相同的 Base URL 与认证方式。
