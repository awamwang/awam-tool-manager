# awam-tool-manager

[![发布体检](https://github.com/awamwang/awam-tool-manager/actions/workflows/publish-check.yml/badge.svg)](https://github.com/awamwang/awam-tool-manager/actions/workflows/publish-check.yml)

> 语言：[中文](README.md) · [English](README_EN.md)

统一工具管理器 —— 维护本机工具名单，提供统一的注册、搜索、启动与能力路由调用能力。

## 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

> `requirements.txt` 锁定 `mcp>=1.29.0,<2.0.0`。
> mcp 2.x 移除了本项目使用的低层装饰器 API（`@app.list_tools()` 等），升级会导致无法启动。

### 运行 MCP Server

```bash
cd src
python server.py                  # 默认 stdio
python server.py --transport http # 单实例常驻 HTTP（127.0.0.1:18778/mcp）
```

HTTP 模式默认只监听回环地址，并要求 Bearer token：

```bash
# token 来源优先级：--print-token 读取的文件 > AWAM_HTTP_TOKEN 环境变量
python server.py --transport http --print-token
# 默认 token 文件：%LOCALAPPDATA%\.awam-tool-manager\http-token
```

- 单实例：同一端口上第二个实例会启动失败并给出明确错误（端口预绑定，不靠锁文件）。
- 非回环地址必须显式设 `AWAM_HTTP_ALLOW_REMOTE=1`；本服务能启动本机程序，不要随手暴露到局域网。
- 暴露模式仍是进程级：一个实例只服务一种 `EXPOSURE_MODE`。
- 其余配置：`AWAM_HTTP_HOST`、`AWAM_HTTP_PORT`、`AWAM_HTTP_TOKEN`；`/health` 免鉴权，供探活。

### 在 MCP 客户端中配置

stdio：

```json
{
  "mcpServers": {
    "awam-tool-manager": {
      "command": "python",
      "args": ["<项目根>/src/server.py"]
    }
  }
}
```
（`<项目根>` 换成你 clone 后的实际路径；`args` 里要写绝对路径。）

Streamable HTTP（字段名以客户端为准）：

```json
{
  "mcpServers": {
    "awam-tool-manager": {
      "url": "http://127.0.0.1:18778/mcp",
      "headers": {
        "Authorization": "Bearer <http-token>"
      }
    }
  }
}
```

## 已登记工具

| tool_id | kind | 说明 |
|---|---|---|
| `everything` | app | Everything 文件搜索（返回启动命令） |
| `everything-search-mcp` | mcp | Everything 的 MCP 接口，可路由调用 `search_files` 等 |
| `winget-mcp` | mcp | WinGet 官方 MCP：查询/安装升级包（安装受破坏性门禁） |
| `quicker` | launcher | Quicker 启动器：列出/搜索/执行动作 |
| `utools` | launcher | uTools 启动器：解析插件 asar 列出功能，`utools://` 协议唤起（fire-and-forget） |
| `steam` | launcher | Steam 游戏平台：以本机库清单为准列出/搜索已装游戏，按 appid 启动 |
| `powertoys` | app | Microsoft PowerToys 桌面增强套件（FancyZones、PowerToys Run 等，按本机 settings.json 的 enabled 段实测可见模块） |
| `system-powershell` | app | Windows 自带 PowerShell 命令行外壳（托管工具库的最小可见且可启动样例） |

后续可接入：npm、Scoop、WeGame 等，
按 [新增工具步骤](SKILL.md#新增工具步骤) 添加 JSON 即可。

## 目录结构

```
data/                  # 仓库内只有人工维护的真相源（A14 起）
└── tools/             # 工具条目，每个工具一个 JSON
src/
├── server.py          # MCP Server 入口
├── http_transport.py  # 可选 Streamable HTTP transport（stdio 仍是默认）
├── store.py           # JSON 存储层（tools 走仓库，缓存走运行时目录）
├── registry.py        # 工具注册中心
├── backend_client.py  # MCP 运行时客户端与连接池
├── capabilities.py    # Provider / Capability / Runtime 路由层
├── launcher_client.py # 启动器适配器（Quicker / uTools）
└── runtime_paths.py   # 运行时目录解析 + 旧路径迁移
```

> 运行时数据（MCP 能力缓存、启动器动作清单、运行时启动意图）不在仓库，
> 位于 `%LOCALAPPDATA%\.awam-tool-manager/`（`AWAM_RUNTIME_DIR` 可覆盖）。
>
> `data/launchers/` 与 `src/adapters/` 属于早期版本遗留，已在重构中移除，代码中不存在。

## 文档

- [扩展使用指南](docs/usage.md)（作为 A File Manager 扩展 `awam.tool-runtime` 的安装与使用）
- [数据格式规范](docs/format.md)
- [架构说明](docs/architecture.md)
- [MCP 协议一致性对比](docs/mcp-conformance.md)
- [代码审核报告](docs/code-review.md)
