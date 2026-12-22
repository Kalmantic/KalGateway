# [KalGateway](https://www.kalmantic.com/kalgateway)

**KalGateway by [Kalmantic](https://www.kalmantic.com)**, an applied AI lab.

KalGateway is an open-source (MIT), self-run AI gateway for LLM, MCP and A2A traffic,
written in Rust with an embedded Turso database. Put your applications and agents
behind one endpoint for routing, fallback, rate limits, budgets, usage tracking and
access policies across model providers, MCP servers and A2A agents. Product page:
https://www.kalmantic.com/kalgateway

Run local models and cloud providers behind one self-hosted AI gateway. KalGateway
ships as a Rust binary with an embedded console. Run it on an edge device with a local
database or connect multiple gateways to a shared libSQL primary.

[Quickstart](docs/quickstart.md) · [Edge deployment](docs/edge.md) · [Use cases](Concepts/16-use-cases.md) · [Documentation](docs/README.md) · [Benchmarks](benchmarks_results.md)

## Run locally with Docker

On macOS or Linux with Docker running, Bash, curl and OpenSSL installed, run
the [launcher](scripts/start.sh) from any directory.

```bash
curl -fsSL https://raw.githubusercontent.com/Kalmantic/KalGateway/main/scripts/start.sh | bash
```

The first run builds from GitHub and can take several minutes. Open the
[console](http://127.0.0.1:8001/console/) and use the token retrieval command
printed in your terminal. The API listens at `http://127.0.0.1:8080/v1`.
See the [Docker quickstart](docs/quickstart.md#one-command-docker-start) to
connect a model, back up credentials or change ports.

## Choose a deployment

| Where you run it | Start here |
|---|---|
| Standalone binary | [Installation and rollback](docs/binaries.md) · [Release assets](https://github.com/Kalmantic/KalGateway/releases) |
| Developer workstation | [Build from source and send your first request](docs/quickstart.md) |
| Home server, factory or IoT site | [Start the single-node Docker stack](docs/edge.md#first-start) |
| Shared service | [Run two gateways behind TLS](docs/deployment-tests.md#the-compose-file-as-a-deployment) |

Use a separate caller key for each device, user or agent. Keep provider credentials
and the master key on the gateway. The [console](docs/console.md) runs on the private
control listener at `http://127.0.0.1:8001/console` by default.

## What you can control

- **Model access.** Connect [OpenAI, Anthropic, Gemini, Vertex AI, Bedrock, Azure OpenAI
  and Ollama](docs/provider-compatibility.md). Give clients stable model names and
  restrict [MCP tools and A2A agents](docs/gateways.md) per key.
- **Traffic.** Choose from [six routing strategies](docs/policies.md#routing-strategies),
  isolate [connection pools](docs/configuration.md#absorb-a-burst-of-connections)
  and [bound the queue](docs/configuration.md#protect-a-slow-upstream) for a slow provider.
  Enable [response caching](Concepts/07-response-caching.md) for repeatable calls.
- **Spending and data.** Combine request and token limits with
  [device, user, agent and team budgets](docs/budgets.md). Apply content rules and
  [guardrail plugins](docs/plugins.md) before sending data to a model.
- **Operations.** [AI Gateway Scope and Watch](docs/scope-and-watch.md) expose rolling
  trends through read-only MCP tools and flag sustained changes. Optionally supply
  a model key for incident explanations. Humans set policy and approve changes.
  [Agent-managed operations](Concepts/19-agent-managed-gateways.md) describes the roadmap.

## Performance

KalGateway is a self-run AI gateway. Measurement notes and how to reproduce them are in [benchmarks_results.md](benchmarks_results.md) and [benchmarks/README.md](benchmarks/README.md).

[Streaming time to first content](benchmarks_results.md#streaming-time-to-first-content) · [Detailed results and limitations](benchmarks_results.md) · [Synchronized bursts](benchmarks_results.md#burst-and-queue-follow-up) · [Reproduce the measurements](benchmarks/README.md)

## Contributing

[Contributor guide](CONTRIBUTING.md) · [Report a bug](.github/ISSUE_TEMPLATE/bug.md) ·
[Suggest a feature](.github/ISSUE_TEMPLATE/feature.md) · [Pull request checklist](.github/pull_request_template.md) ·
[Report a vulnerability privately](https://github.com/Kalmantic/KalGateway/security/advisories/new)

## License

[MIT](LICENSE)

---

Built by [Kalmantic](https://www.kalmantic.com): Kalmantic is an applied AI lab that studies the work AI can do, builds tools that do it reliably, and publishes open research; teams use our tools or engage us to solve their applied AI problems.
