# Antigravity HTTP/2 Keep-Alive Proxy

本地零依赖 HTTP/2 心跳保活代理与协议检查工具，用于解决 Google Antigravity 在代理/中转环境下长思考或长流式生成触发 **30s / 60s 空闲 `EOF`** 或 **VLESS `xtls-rprx-vision` `tls: bad record MAC`** 断流的问题。

## 原理说明

- Antigravity 的 `language_server.exe`（`codeassistclient.newCloudCodeTransport`）对 CloudCode 接口强制降级为 **HTTP/1.1**，在模型深度思考（如 XHigh）或单向长时间流式输出期间缺乏应用层双向心跳，容易触发代理中转节点的 30s / 60s 空闲超时断流；若节点使用 `VLESS + REALITY + xtls-rprx-vision`，外层关闭帧还会泄入内层 TLS 1.3 流，表现为 `local error: tls: bad record MAC`。
- `Antigravity_H2_KeepAlive.cmd` 在本地 `127.0.0.1:18765` 启动轻量 Node.js 代理，通过 Antigravity 官方支持的代理与自定义 CA 环境变量（`AGY_LLM_GATEWAY_PROXY_URL`、`AGY_LLM_GATEWAY_CA_CERT`、`AGY_CA_CERT`）：
  - **仅拦截 3 个 Google AI 域名**（`daily-cloudcode-pa.googleapis.com`、`generativelanguage.googleapis.com`、`cloudcode-pa.googleapis.com`）并升级为 **HTTP/2**；
  - 每 **15 秒** 发送标准 **HTTP/2 `PING`** 心跳帧，持续重置中转/代理的空闲计时器；
  - 其余所有域名原样 TCP 透传，不修改系统全局代理、不安装系统根证书、不修改 `language_server.exe`、不影响第三方 MCP/插件。

## 文件说明

| 文件 | 用途 |
| :--- | :--- |
| `Antigravity_H2_KeepAlive.cmd` | 单文件零依赖 HTTP/2 心跳保活代理与 Antigravity 启动器（自动复用系统 Node.js 或 Antigravity 内置 Electron Node） |
| `check_antigravity_http2.py` | 静态分析 `language_server.exe` 是否仍强制 HTTP/1.1、检查流超时参数，并支持 `--network` 空闲断流探针（需 `pip install pefile capstone`） |

## 本版优化内容

1. **上行独立计时保活（`lastUplinkMs`）**：将心跳触发条件改为独立跟踪上行活跃时间，避免长篇流式输出期间被下行 `data` 事件不断重置计时器而漏发 `H2 PING`，确保**沉默思考**和**超长流式输出（>60s）**均可稳定保活。
2. **HTTP CONNECT 管道防竞态**：上游 HTTP 代理 `CONNECT` 握手完成后先 `sock.pause()` 再移交上层，避免首包竞争。
3. **自检兼容 Vision 短连接收尾**：`--test` 透传探测 `www.google.com/generate_204` 时在完整收到响应头后优雅完成，避免误报 `bad record mac`。

## 快速使用

1. **直接双击运行 `Antigravity_H2_KeepAlive.cmd`**：
   - 若 Antigravity 已在运行，按提示回车自动重启以注入保活代理环境变量；
   - 使用期间将终端窗口最小化保持在后台（关闭窗口即停止代理）；
   - 当终端输出 `[REQ] POST daily-cloudcode-pa.googleapis.com/... -> H2 200` 及 `[H2] ♥ PING ACK` 时即表示生效。
2. **常用命令行参数**：
   ```powershell
   # 运行 70 秒全链路自检（验证 H2 升级、直通透传与跨过 60s 断流阈值）
   .\Antigravity_H2_KeepAlive.cmd --test --test-wait 70

   # 若 Antigravity 已运行，直接静默重启并接管
   .\Antigravity_H2_KeepAlive.cmd --restart

   # 仅启动本地代理（不自动拉起 Antigravity）
   .\Antigravity_H2_KeepAlive.cmd --no-launch

   # 自定义心跳间隔（默认 15s）或指定上游代理
   .\Antigravity_H2_KeepAlive.cmd --ping 10 --upstream http://127.0.0.1:7897
   ```
3. **协议检查脚本**：
   ```powershell
   python check_antigravity_http2.py --exe "$env:LOCALAPPDATA\Programs\antigravity\resources\bin\language_server.exe"
   ```
