# awam-tool-manager 扩展使用指南（`awam.tool-runtime`）

> 本指南讲「把本扩展装进 A File Manager（AFM）并使用」，面向最终用户与集成者。
> 本项目独立运行、二次开发与 MCP 客户端配置见 [README](../README.md)。
> 四个 AFM 官方扩展的使用指南统一放在各自项目的 `docs/usage.md`。

## 1. 扩展定位

本机工具管理网关：维护本机工具名单，提供统一的注册、搜索、启动与**能力路由调用**
（MCP 工具 / 普通应用 / 启动器三类 `kind` 共用同一套 `tool_id` 体系）。

作为 AFM 扩展时（`extensionKind: service`），AFM 只负责经共享 Python 运行时拉起本项目的
HTTP 服务（sidecar），业务代码全部在本项目内：

- 清单：`packs/tool-runtime/pack.json`（AFM 仓），`id = awam.tool-runtime`，`afm-extension.1`；
- 源码：本仓（`src/` + `data/tools/` 声明库随包分发）；
- 内置工具见 [README](../README.md#已登记工具) 的「已登记工具」表。

## 2. 安装与启用（AFM 内）

1. 打开 AFM「扩展」页，进入商店，安装 **工具管理运行时**（`awam.tool-runtime`）；
2. **安装即启用**：装完直接落 `Enabled`，无需再找开关；同一个 id 再装一次就是更新
   （停进程 → 就地替换 → 保留启用状态）；
3. 依赖：随包 `deps/` 优先，本机 `<pack>/.venv` 兜底，均无需手工干预。

## 3. 功能与入口

| 入口 | 说明 |
| --- | --- |
| 扩展页「工具管理」分区 | 扩展自带 Webview 页面：网关状态与启动、工具列表（按名称/id/kind/描述筛选）、能力调用表单（JSON Schema 渲染、破坏性操作需确认）、网关自身配置读写 |
| 搜索面板「工具」源 | 按工具名 / 能力名检索（描述不参与匹配）；选中后带 `?tool=…&capability=…` 预选进入上述页面 |
| 命令面板 `tool-runtime.open` | 跳转扩展页「工具管理」分区 |

## 4. 配置

本扩展**没有清单级配置项**（`contributions.config` 为空）。网关自身的运行配置
（HTTP 地址等）在「工具管理」页内读写（`tool_runtime_get_config` / `set_config`），
持久化在运行时目录 `%LOCALAPPDATA%\.awam-tool-manager\`（`AWAM_RUNTIME_DIR` 可覆盖）。

## 5. 后端服务与端口

| 项 | 值 |
| --- | --- |
| sidecar | `awam-tool-manager`：`src/server.py --transport http` |
| 默认监听 | `http://127.0.0.1:18778`（`AWAM_HTTP_PORT`，被占用时 AFM 侧按托管规则顺延） |
| 探活 | `GET /health`（免鉴权） |
| MCP | 同端口 `/mcp`（Streamable HTTP，Bearer token，托管模式由 AFM 注入）；stdio 模式独立可用，见 README |

## 6. 故障排查

- **页面离线 / 工具列表为空**：点页面上的启动按钮（`managed_dependency_ensure`）；
  仍失败看托管状态 `lastError`，或终端直跑 `python src/server.py --transport http` 复现。
- **端口冲突**：18778 被其它进程占用时托管启动会失败或换端口报告；自定义端口设
  `AWAM_HTTP_PORT`。
- **能力调用被拒**：破坏性操作（如 winget 安装）有显式门禁，需在确认对话框里放行。
- **MCP 客户端连不上**：stdio / HTTP 配置样例见 [README](../README.md#在-mcp-客户端中配置)。

## 7. 相关文档

- [README](../README.md)：独立运行、MCP 客户端配置、已登记工具
- [架构说明](architecture.md) · [数据格式规范](format.md) · [MCP 协议一致性对比](mcp-conformance.md)
- AFM 侧：`docs/feature-pack-format.md`（扩展清单与分发格式）
