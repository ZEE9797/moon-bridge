# Moon Bridge — Multi-Protocol LLM Proxy & Translation Engine

> Production-grade Go backend — 163 .go files, 1.5 MB of code, 296 commits, 4-layer architecture.
> Built by ZEE9797.

<<<<<<< Updated upstream
> 🍳 **新手先看这里** → [CookBook.md](CookBook.md)：一份按目标找做法的菜谱，5 分钟跑通第一个对话。
> 官方qq群：1103798316
=======
## What It Does
>>>>>>> Stashed changes

Moon Bridge is an HTTP proxy server that exposes a unified OpenAI Responses API
(/v1/responses) while internally translating requests to four upstream protocols:

- Anthropic Messages — Claude
- OpenAI Chat Completions — GPT-4, DeepSeek, etc.
- Google Gemini (GenAI) — Gemini
- OpenAI Responses — pass-through

Clients speak one protocol. Moon Bridge handles the rest.

## Architecture

Client (OpenAI Responses API) -> Server (route dispatch, auth, tracing)
-> Protocol Translation (OpenAI <-> Unified Core <-> Upstream API)
-> Plugin System (hooks, web search injection) -> Upstream Provider

## Tech Highlights

- 4 protocol adapters with real-time streaming translation
- Tool call translation across incompatible protocols
- Plugin system with request pre/post hooks and stream interception
- Auto web search injection (Tavily / Firecrawl)
- Prompt caching with explicit/automatic/hybrid modes
- Hot config reload at runtime via management API + SQLite
- Full request tracing organized by session/model/category
- Cloudflare Workers deployment support
- Docker-ready

## Quick Start
```bash
cp config.example.yml config.yml
# edit config.yml with your API keys
go run ./cmd/moonbridge -config config.yml
```

Requires Go 1.25+.

## Command Line

| Flag | Description |
|---|---|
| -config | Config file path |
| -addr | Override listen address |
| -mode | Transform / CaptureAnthropic / CaptureResponse |
| -print-codex-config <model> | Generate Codex CLI config |

## HTTP Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| /v1/responses | POST | Main entry (OpenAI Responses API) |
| /v1/models | GET | List available models |
| /health | GET | Health check |
| /api/v1/config | GET/PUT | Runtime config management |
| /api/v1/models | GET/POST/PUT/DELETE | Model CRUD |
| /api/v1/providers | GET/POST/DELETE | Provider management |

## Key Technical Decisions

**Unified Core Types** — All adapters translate to/from a shared CoreRequest/CoreResponse model,
eliminating NxM conversion matrices for cross-protocol tool calls.

**Plugin Architecture** — MutateCoreRequest / OnStreamEvent / RememberContent hooks allow
extensions to inject behavior (web search, visual processing) without touching adapter code.

**Provider Protocol Field** — Each provider declares its native protocol via a config field.
The dispatch layer routes to the correct adapter automatically.

## What This Demonstrates

This project showcases:
- Go stdlib-first production HTTP server design
- Multi-protocol real-time streaming in Go
- Clean architecture with dependency inversion (adapters implement shared interfaces)
- Comprehensive test coverage (e2e tests for each protocol pair)
- Configuration system with hot-reload and schema generation
- Plugin-based extensibility without core modification
- CI/CD with GitHub Actions

## License

<<<<<<< Updated upstream
```bash
claude --model your-alias --api-url http://127.0.0.1:38440 --api-key any-value
```

## Docker 部署

```bash
docker build -t moonbridge .
docker run -p 38440:38440 -v $(pwd)/config.yml:/config/config.yml moonbridge
```

## 命令行选项

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `-config` | `${XDG_CONFIG_HOME}/moonbridge/config.yml` | 配置文件路径 |
| `-addr` | 来自配置文件 | 覆盖监听地址 |
| `-mode` | 来自配置文件 | 覆盖运行模式（Transform/CaptureAnthropic/CaptureResponse） |
| `-print-addr` | — | 打印配置的监听地址后退出 |
| `-print-mode` | — | 打印配置的运行模式后退出 |
| `-print-default-model` | — | 打印默认模型别名后退出 |
| `-print-codex-model` | — | 打印 Codex 模型后退出 |
| `-print-codex-config <model>` | — | 为指定模型生成 Codex config.toml 后退出 |
| `-dump-config-schema` | — | 生成 config.schema.json 后退出 |

## HTTP API 端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/v1/responses` | POST | OpenAI Responses API 主入口 |
| `/responses` | POST | 同上（无 `/v1` 前缀） |
| `/v1/models` | GET | 列出可用模型 |
| `/models` | GET | 同上 |
| `/api/v1/` | — | 管理 API（需启用持久化） |

详细 API 文档见 [API.md](docs/api.md)。

## 请求跟踪

通过配置中的 `trace.enabled` 或特定工作模式启用请求跟踪，将完整请求/响应链路记录到文件。跟踪文件按 `session/模型名/类别/序号.json` 组织，支持 Chat、Response、Anthropic 三种分类。

## 许可证

[GPL v3](LICENSE)
=======
GPL v3
>>>>>>> Stashed changes
