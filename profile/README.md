[LogBrew](https://logbrew.co) is error tracking, logs, distributed traces,
metrics, and product analytics for developers and AI agents. Send telemetry
from your apps with a LogBrew SDK or over OpenTelemetry (OTLP/HTTP), then read
it from the web app, the `logbrew` CLI, the REST API, or the hosted MCP server
at `https://logbrew.co/mcp`.

Every account starts with a [generous free tier, no card needed](https://logbrew.co/en/pricing):
100,000 errors, 50 GB of logs and actions, 50 GB of app metrics, and 50 million
trace spans a month, with 30-day retention and unlimited team members and
projects.

## Repositories

| Repository | What it holds |
| --- | --- |
| [sdk](https://github.com/LogBrewCo/sdk) | 49 open-source SDK packages for JavaScript, TypeScript, Python, Go, Java, Kotlin, Swift, Objective-C, .NET, Ruby, PHP, Rust, C, C++, and Unity, including web, server, queue (BullMQ, KafkaJS, RabbitMQ, Amazon SQS), and AI agent (LangChain, LlamaIndex, OpenAI Agents SDK) frameworks |
| [cli](https://github.com/LogBrewCo/cli) | The `logbrew` CLI (`npx logbrew-cli@latest setup`), JSON output for scripts and agents, local collector, stdio MCP server, and GitHub Action |
| [mcp](https://github.com/LogBrewCo/mcp) | The [hosted MCP server](https://logbrew.co/en/mcp-server) at `https://logbrew.co/mcp` for any AI agent or MCP client |
| [observability](https://github.com/LogBrewCo/observability) | Agent skills (`npx skills add LogBrewCo/observability`) and plugins for Claude Code, Codex, Grok Build (formerly Cursor), OpenCode, Google Antigravity, Gemini CLI, Kiro, and other agents, also on the [Tessl registry](https://tessl.io/registry/logbrew/logbrew) and [skills.sh](https://www.skills.sh/logbrewco/observability) |
| [docs](https://github.com/LogBrewCo/docs) | The source of [docs.logbrew.co](https://docs.logbrew.co/introduction) |
| [homebrew-tap](https://github.com/LogBrewCo/homebrew-tap) | Homebrew formula for the `logbrew` CLI |
| [scoop-bucket](https://github.com/LogBrewCo/scoop-bucket) | Windows Scoop bucket for the `logbrew` CLI |
| [logbrew-buildkite-plugin](https://github.com/LogBrewCo/logbrew-buildkite-plugin) | Buildkite plugin that sends step logs and failure issues to LogBrew |

## Guides and agent discovery

Start with the [quickstart](https://docs.logbrew.co/quickstart), choose an SDK
in the [SDK guide](https://docs.logbrew.co/guides/sdk-ingestion), or send
telemetry over [OpenTelemetry (OTLP)](https://docs.logbrew.co/guides/opentelemetry).
Core guides cover [LLM observability](https://docs.logbrew.co/guides/llm-observability),
[Prometheus metrics](https://docs.logbrew.co/guides/prometheus-metrics), and
[product analytics](https://docs.logbrew.co/guides/product-events). Platform
guides cover [Docker](https://docs.logbrew.co/guides/docker),
[Kubernetes](https://docs.logbrew.co/guides/kubernetes),
[Cloudflare Workers](https://docs.logbrew.co/guides/cloudflare-workers), and
[AWS Lambda](https://docs.logbrew.co/guides/aws-lambda). Connect any AI agent
with the [AI agents guide](https://docs.logbrew.co/guides/ai-agents), the
[MCP guide](https://docs.logbrew.co/guides/mcp), or the
[CLI guide](https://docs.logbrew.co/guides/cli).

| Resource | URL |
| --- | --- |
| Product index for agents | [logbrew.co/llms.txt](https://logbrew.co/llms.txt) |
| Documentation index for agents | [docs.logbrew.co/llms.txt](https://docs.logbrew.co/llms.txt) |
| Agent skill for LogBrew | [docs.logbrew.co/skill.md](https://docs.logbrew.co/skill.md) |
| Hosted MCP server | [logbrew.co/en/mcp-server](https://logbrew.co/en/mcp-server) ([server card](https://logbrew.co/.well-known/mcp/server-card.json)) |
| Agent skills index | [logbrew.co/.well-known/agent-skills/index.json](https://logbrew.co/.well-known/agent-skills/index.json) |
| Agent card | [logbrew.co/.well-known/agent-card.json](https://logbrew.co/.well-known/agent-card.json) |
| OpenAPI 3.1 specification | [logbrew.co/openapi.json](https://logbrew.co/openapi.json) ([APIs.io](https://apis.io/providers/logbrew/)) |

Report a security problem to security@logbrew.co. Anything else goes to
support@logbrew.co or an issue in the repository it concerns.
