---
title: AI
---

This page is a starting point for working with AI in Go. It covers two main
areas:

- Building AI applications, agents, and infrastructure in Go.
- Using AI coding agents on Go repositories.

Production AI systems often mix languages across layers, connected over HTTP,
gRPC, or open agent protocols. Go works well for agent orchestration,
infrastructure, protocol servers (such as Model Context Protocol and API
serving), and readable CLIs and agent harnesses. Goroutines, `context.Context`
cancellation, static types, and single-binary builds fit workloads dominated by
network I/O, streaming responses, and concurrent tool calls.

Most Go projects start simple. Call a model API with `net/http` or an official
SDK, add a short tool loop, and adopt a framework only when you outgrow that
loop.

The package, project, and resource lists below aren't exhaustive. Entries
within each curated group are alphabetical, except where an official SDK is
listed first. To find more packages, search [pkg.go.dev](https://pkg.go.dev/)
or browse [Awesome Go](https://github.com/avelino/awesome-go).

## Call models from Go

Choose your model interface based on where the model runs and how much control
you want:

| Approach          | When to use it                                         |
| ----------------- | ------------------------------------------------------ |
| Raw `net/http`    | Minimal deps, custom proxies, or thin API gateways     |
| Provider SDK      | Typed requests, streaming, tools, and managed sessions |
| Local server      | Open-weight models over local HTTP without `cgo`       |
| In-process ML lib | Local embeddings or inference in a single binary       |

### Official provider SDKs

If you target a specific provider, start with its official Go SDK and its
examples on `pkg.go.dev`:

- **Anthropic:**
  [github.com/anthropics/anthropic-sdk-go/v2](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)
  (built-in tool runner, Model Context Protocol bridge, and Bedrock and Vertex
  adapters).
- **AWS Bedrock:**
  [github.com/aws/aws-sdk-go-v2/service/bedrockruntime](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/service/bedrockruntime)
  (Converse API for model calls) and
  [bedrockagentcore](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/service/bedrockagentcore)
  (managed agent runtime).
- **Azure OpenAI:**
  [github.com/openai/openai-go/v4/azure](https://pkg.go.dev/github.com/openai/openai-go/v4/azure)
  (Entra ID and Managed Identity on the OpenAI client).
- **Google GenAI (Gemini and Vertex AI):**
  [google.golang.org/genai](https://pkg.go.dev/google.golang.org/genai)
  (Interactions API and context caching).
- **Ollama:**
  [github.com/ollama/ollama/api](https://pkg.go.dev/github.com/ollama/ollama/api)
  (typed client for local or self-hosted Ollama servers).
- **OpenAI:**
  [github.com/openai/openai-go/v4](https://pkg.go.dev/github.com/openai/openai-go/v4)
  (Responses API and managed agents).

Many model hosts, including DeepSeek, Mistral, vLLM, and xAI, expose
OpenAI-compatible HTTP endpoints. Point `openai-go` at a custom base URL to
call them.

### Local inference and in-process machine learning

To run open-weight models locally, talking to a local HTTP server is usually
simpler than linking C++ inference code into your Go binary with `cgo`:

- **[llama.cpp](https://github.com/ggml-org/llama.cpp):** Local inference
  engine exposing an OpenAI-compatible HTTP API via `llama-server`.
- **[LocalAI](https://github.com/mudler/LocalAI):** Go-based self-hosted server
  supporting local LLMs, audio, and image models.
- **[Ollama](https://github.com/ollama/ollama):** Local model manager and HTTP
  server with a Go client (`github.com/ollama/ollama/api`) and an
  OpenAI-compatible endpoint.

In-process Go libraries for inference and embeddings:

- **GoMLX:**
  [github.com/gomlx/gomlx](https://pkg.go.dev/github.com/gomlx/gomlx) (machine
  learning training and inference in Go with XLA and pure-Go backends).
- **Hugot:**
  [github.com/knights-analytics/hugot](https://pkg.go.dev/github.com/knights-analytics/hugot)
  (Hugging Face embedding and classification pipelines over ONNX, XLA, or pure
  Go).
- **onnxruntime_go:**
  [github.com/yalue/onnxruntime_go](https://pkg.go.dev/github.com/yalue/onnxruntime_go)
  (`cgo` bindings to ONNX Runtime for `.onnx` models).
- **yzma:**
  [github.com/hybridgroup/yzma](https://pkg.go.dev/github.com/hybridgroup/yzma)
  (loads prebuilt `llama.cpp` shared libraries without `cgo`).

For pure-Go vector math and model kernels without `cgo`, see Go's
[`simd`](https://pkg.go.dev/simd) and
[`simd/archsimd`](https://pkg.go.dev/simd/archsimd) packages (enabled by
default in Go 1.28; behind `GOEXPERIMENT=simd` in earlier releases).

## Agent protocols (MCP, A2A, and ACP)

Open protocols let Go services connect to tools, editors, and agents written in
any language:

- **Model Context Protocol (MCP):** Connects models and agents to external
  tools, data, and prompts over stdio or Streamable HTTP.
- **Agent2Agent (A2A):** Connects remote agents to each other over JSON-RPC,
  REST, or gRPC.
- **Agent Client Protocol (ACP):** Connects code editors and IDEs to local
  coding agents over JSON-RPC.

Before building an MCP server, check whether a simple CLI fits better. Loading
dozens of MCP tool schemas into every prompt adds token overhead on every turn:

| Option                       | When to use it                               |
| ---------------------------- | -------------------------------------------- |
| MCP server                   | Remote auth, shared tool schemas, IDE tools  |
| CLI and [`SKILL.md`][skills] | Local shell workflows with on-demand skills  |

[skills]: #agent-skills-skillmd

### Go protocol SDKs

Use these Go SDKs to build protocol clients and servers:

- **MCP (official):**
  [github.com/modelcontextprotocol/go-sdk/mcp](https://pkg.go.dev/github.com/modelcontextprotocol/go-sdk/mcp)
  (co-maintained with the Go team, supporting stdio and Streamable HTTP).
- **MCP (community):**
  [github.com/mark3labs/mcp-go/v2](https://pkg.go.dev/github.com/mark3labs/mcp-go/v2)
  (widely used community SDK).
- **A2A (official):**
  [github.com/a2aproject/a2a-go/v2](https://pkg.go.dev/github.com/a2aproject/a2a-go/v2)
  (maintained under the Linux Foundation).
- **ACP (community):**
  [github.com/coder/acp-go-sdk](https://pkg.go.dev/github.com/coder/acp-go-sdk)
  (client and agent SDK for the
  [ACP specification](https://agentclientprotocol.com/)).

### Reference Go MCP servers and infrastructure

These production MCP projects show common Go deployment patterns as a single
local binary or a cloud container:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server):**
  Official MCP server for GitHub repositories, issues, and pull requests.
- **[Kubernetes MCP Server](https://github.com/containers/kubernetes-mcp-server):**
  Cluster inspection and management built on `client-go`, with a read-only
  mode.
- **[MCP Registry](https://github.com/modelcontextprotocol/registry):**
  Official registry for discovering MCP servers.
- **[MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox):**
  Database MCP server (formerly `genai-toolbox`) with connection pooling and
  authentication.

## Agent frameworks and SDKs

Calling an official provider SDK directly works well for simple single-provider
tasks. When you need telemetry, trajectory logging, retries and recovery, pause
and resume, or multi-provider routing, a dedicated agent SDK or framework
handles that plumbing for you:

| Approach              | When to use it                                      |
| --------------------- | --------------------------------------------------- |
| Official provider SDK | Single-provider apps, cache control, minimal deps   |
| Thin multi-provider   | Multi-provider calls with your own control flow     |
| Full agent framework  | Graphs, telemetry, trajectory logs, recovery, state |

### Popular Go SDKs and frameworks (as of 2026)

Notable open-source Go SDKs and agent frameworks:

- **Charm Fantasy:**
  [charm.land/fantasy](https://pkg.go.dev/charm.land/fantasy) (lightweight
  multi-provider Go agent SDK).
- **CloudWeGo Eino:**
  [github.com/cloudwego/eino](https://pkg.go.dev/github.com/cloudwego/eino)
  (typed graph and stream workflows for Go microservices).
- **Genkit Go:**
  [github.com/firebase/genkit/go/genkit](https://pkg.go.dev/github.com/firebase/genkit/go/genkit)
  (typed AI flows, tools, retrieval-augmented generation, and a local dev UI).
- **Google Agent Development Kit (ADK):**
  [google.golang.org/adk/v2](https://pkg.go.dev/google.golang.org/adk/v2)
  (multi-agent workflows with built-in MCP and A2A support).
- **LangChainGo:**
  [github.com/tmc/langchaingo](https://pkg.go.dev/github.com/tmc/langchaingo)
  (Go port of LangChain abstractions).
- **Microsoft Agent Framework:**
  [github.com/microsoft/agent-framework-go](https://pkg.go.dev/github.com/microsoft/agent-framework-go)
  (multi-agent workflows with Azure AI Foundry integration).

## Production patterns

These patterns help keep Go AI services predictable, testable, and safe in
production:

- **Structured outputs and schemas:**
  - Generate JSON Schemas from Go structs with
    [`google/jsonschema-go`](https://pkg.go.dev/github.com/google/jsonschema-go/jsonschema)
    or [`invopop/jsonschema`](https://pkg.go.dev/github.com/invopop/jsonschema)
    instead of parsing free-form text.
  - Use [`encoding/json/v2`](https://pkg.go.dev/encoding/json/v2) (Go 1.27+)
    for strict decoding of tool arguments.
- **Prompts and caching:**
  - Use [`text/template`](https://pkg.go.dev/text/template) and
    [`embed`](https://pkg.go.dev/embed) only for static, trusted instructions.
  - Keep untrusted user and tool data in separate message roles, not
    interpolated into a system prompt, to reduce prompt-injection risk and
    preserve prompt caching.
  - Keep system prompts and tool definitions byte-identical across turns (for
    example, sort slices built from Go maps) so provider caches stay warm.
- **Streaming responses:** Flush Server-Sent Events (SSE) and Streamable HTTP
  chunks with [`net/http`](https://pkg.go.dev/net/http)
  `ResponseController.Flush`, and stop early when `ctx.Done()` closes. Many Go
  SDKs return response streams as [`iter.Seq2`](https://pkg.go.dev/iter)
  iterators.
- **Testing and evals:**
  - Stub model servers with
    [`net/http/httptest`](https://pkg.go.dev/net/http/httptest), or record and
    replay LLM HTTP traffic with
    [`go-vcr`](https://pkg.go.dev/gopkg.in/dnaeon/go-vcr.v4), so unit tests run
    offline and deterministically in CI.
  - Grade agent workflows and MCP tools with an evaluation runner such as
    [microsoft/waza](https://github.com/microsoft/waza).
- **Budgets and rate limits:** Enforce a step limit, a token budget, and
  request timeouts on every agent run. Many agent SDKs and frameworks support
  these limits built in, or you can enforce them directly with
  `context.WithTimeout` and
  [`golang.org/x/time/rate`](https://pkg.go.dev/golang.org/x/time/rate).
- **Observability:** Trace model calls and tool runs, for example using the
  [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)
  via [`otel/semconv`](https://pkg.go.dev/go.opentelemetry.io/otel/semconv).
  Keep raw prompt and response logging opt-in to avoid leaking personal data or
  secrets.
- **Security, guardrails, and credentials:**
  - Treat model outputs and tool responses as untrusted input.
  - Keep API keys and cloud credentials outside the agent sandbox, inject them
    from an external proxy, and restrict network and filesystem access.
  - Screen prompts and outputs with managed guardrail APIs, such as
    [AWS Bedrock Guardrails](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/service/bedrockruntime#Client.ApplyGuardrail)
    (`ApplyGuardrail`),
    [Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview),
    or
    [Google Cloud Model Armor](https://pkg.go.dev/cloud.google.com/go/modelarmor/apiv1),
    or with open-source guardrail and egress-proxy tools.

## Infrastructure, gateways, and storage

Many agent gateways, sandboxes, and vector databases are built in Go.

### LLM and MCP gateways

These Go-based gateways centralize model routing, rate limits, and MCP access:

- **[Agent Router](https://github.com/theagentrouter/agent-router):** Linux
  Foundation gateway on Envoy (formerly Envoy AI Gateway) for LLM routing, MCP
  routing, and token rate limits.
- **[Higress](https://github.com/higress-group/higress):** Cloud Native
  Computing Foundation (CNCF) AI and MCP gateway supporting Go WebAssembly
  plugins.

### Agent orchestration and sandboxing

These Go runtimes and Kubernetes controllers isolate and run agent workloads:

- **[Agent Substrate (`ate.dev`)](https://ate.dev):** CNCF Go runtime
  ([go.ate.dev/substrate](https://pkg.go.dev/go.ate.dev/substrate)) for
  stateful sandboxed agents over gVisor or Kata Containers, with snapshot,
  resume, and external credential injection.
- **[Go Landlock](https://pkg.go.dev/github.com/landlock-lsm/go-landlock):**
  Pure-Go API for local Linux filesystem and network confinement.
- **[Google Agent Executor (`google/ax`)](https://github.com/google/ax):**
  Declarative Kubernetes runner for agent tasks, workspaces, and gateways built
  on Agent Substrate.
- **[gVisor](https://github.com/gvisor/gvisor):** User-space Linux kernel
  written in Go that isolates container syscalls for agent sandboxes.
- **[kagent](https://github.com/kagent-dev/kagent):** CNCF Kubernetes control
  plane for SRE and platform agents.
- **[Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox):**
  Kubernetes `Sandbox` and `SandboxWarmPool` custom resources for isolated
  stateful agents.

### Vector storage

Use these Go vector databases and clients for embedding search:

- **chromem-go:**
  [github.com/philippgille/chromem-go](https://pkg.go.dev/github.com/philippgille/chromem-go)
  (embedded pure-Go vector store with zero external dependencies).
- **Milvus:**
  [github.com/milvus-io/milvus](https://github.com/milvus-io/milvus)
  (distributed vector database with a Go client at
  [milvus/client/v2](https://pkg.go.dev/github.com/milvus-io/milvus/client/v2)).
- **pgvector-go:**
  [github.com/pgvector/pgvector-go](https://pkg.go.dev/github.com/pgvector/pgvector-go)
  (PostgreSQL vector support for `pgx` and `database/sql`).
- **sqlite-vec:**
  [github.com/asg017/sqlite-vec-go-bindings/ncruces](https://pkg.go.dev/github.com/asg017/sqlite-vec-go-bindings/ncruces)
  (single-file SQLite vector search without `cgo`).
- **Weaviate:**
  [github.com/weaviate/weaviate](https://github.com/weaviate/weaviate) (Go
  vector database with keyword and vector search, client at
  [weaviate-go-client/v6](https://pkg.go.dev/github.com/weaviate/weaviate-go-client/v6)).

## Use AI coding agents on Go repositories

Go's strict compiler, standard formatting, and fast test runner make
AI-generated code easier to verify. Give your agent access to Go toolchain
commands and clear test targets.

### Go toolchain and editor protocols

Connect your coding agent to standard Go tools for accurate type information
and code fixes:

- **Language Server Protocol (`gopls`):** Connect your agent to
  [`gopls`](https://pkg.go.dev/golang.org/x/tools/gopls) for exact definitions,
  references, and type diagnostics instead of text search. Install it with
  `go install golang.org/x/tools/gopls@latest`. For an example setup, see
  Claude Code's
  [`gopls-lsp` plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/gopls-lsp)
  and [plugin docs](https://code.claude.com/docs/en/plugins).
- **`go fix`:** Starting in Go 1.26, `go fix` rewrites outdated Go patterns
  models often emit and supports `//go:fix inline` migrations. See
  [Using go fix to modernize Go code](https://go.dev/blog/gofix).
- **`pkg.go.dev` JSON API:** Query machine-readable package docs, versions, and
  symbols instead of scraping HTML. See the
  [pkg.go.dev API docs](https://pkg.go.dev/api) and
  [announcement post](https://go.dev/blog/pkgsite-api).
- **`gopls` MCP server (experimental):** Run `gopls` as an MCP server for
  agents without native LSP support. See the
  [gopls MCP documentation](https://go.dev/gopls/features/mcp).

### Agent skills (`SKILL.md`) {#agent-skills-skillmd}

[Agent Skills](https://agentskills.io) is an open format for packaging repo
workflows and Go guidelines in `SKILL.md` files. Coding agents load each skill
only when it's relevant. Community-maintained Go skill catalogs include:

- **[JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines):**
  GoLand team skills that help coding agents match your project's Go version
  and idioms.
- **[samber/cc-skills-golang](https://github.com/samber/cc-skills-golang):**
  Focused Go skills covering error handling, options, and common idioms.
- **[spf13/go-skills](https://github.com/spf13/go-skills):** Go idioms, project
  layout, and version-aware patterns.

### Make Go repos agent-friendly

Give your coding agent a fast, deterministic check loop it can run after every
edit:

```sh
go vet ./...
go test -race ./...
```

Run `go fix ./...` as a separate modernization step rather than on every edit
so it doesn't mix unrelated rewrites into your diff. Running `go test` executes
code from the repository, so let agents run it only in trusted codebases or
inside a sandbox.

Two Go-specific repo habits prevent common agent failures:

- **Handle multi-module repos:** `go test ./...` at the repo root skips nested
  `go.mod` directories. Use a `go.work` file or list every module path in your
  repo's agent instructions.
- **Keep unit tests fast and deterministic:** Gate slow integration tests
  behind `-short` or a `//go:build integration` tag. Use
  [`testing/synctest`](https://pkg.go.dev/testing/synctest) (Go 1.25+, see
  [Testing Time](https://go.dev/blog/testing-time)) instead of `time.Sleep` for
  concurrent tests. Run targeted subtests with `-run` and `-json`.

### Contribute AI-assisted code to Go

When contributing to the Go project itself, you must understand, review, and
take responsibility for every line you submit. See
[Go Contributions in the LLM Era](https://go.dev/blog/llm-era).

## Resources

### Official Go blog posts

These Go blog posts cover AI tooling, testing, and project policies:

- [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) (December
  2026): Go project expectations for AI-assisted open-source contributions.
- [Go Turns 17](https://go.dev/blog/17years) (November 2026): Go 1.26 and 1.27
  milestones, generics, and AI-assisted development.
- [The pkg.go.dev API](https://go.dev/blog/pkgsite-api) (May 2026):
  Machine-readable JSON API for Go tools and coding agents.
- [Using go fix to modernize Go code](https://go.dev/blog/gofix) (February
  2026): Automated code modernization and `//go:fix inline`.
- [Testing Time (and other asynchronicities)](https://go.dev/blog/testing-time)
  (August 2025): Deterministic concurrency tests with `testing/synctest`.
- [Building LLM-powered applications in Go](https://go.dev/blog/llmpowered)
  (September 2024): Compares Go SDKs and frameworks on a retrieval-augmented
  generation (RAG) server. Its `ragserver` example imports the archived
  `github.com/google/generative-ai-go` SDK, so use `google.golang.org/genai`
  instead.

### Guides and articles

These external guides walk through building agents and using them on Go
codebases:

- [The Death and Rebirth of MCP](https://danicat.dev/posts/the-death-and-rebirth-of-mcp/)
  by Daniela Petruzalek (December 2026): Practical look at MCP tool-schema
  token cost, CLIs, and agent skills.
- [My thoughts on sandboxing agents](https://patel.codes/words/my-thoughts-on-sandboxing-agents.html) by Neal Patel (September 2026): An alternate way to think about running agents safely.
- [Thoughts on starting new projects with LLM agents](https://eli.thegreenplace.net/2026/thoughts-on-starting-new-projects-with-llm-agents)
  by Eli Bendersky (June 2026): Lessons from building a Go WebAssembly toolkit
  with coding agents.
- [How to Build an Agent](https://ampcode.com/notes/how-to-build-an-agent) by
  Thorsten Ball (2025): Complete file-editing coding agent written in under 400
  lines of Go.
- [Mastering Genkit: Go Edition](https://mastering-genkit.github.io/mastering-genkit-go/)
  by Xavier Portilla Edo and Nozomi Koborinai (2025): Open-source book covering
  flows, tools, MCP, RAG, and observability in Go.

## Inclusion criteria

To keep this page useful and neutral, additions must meet these guidelines:

- **Provider SDKs:** Official first-party provider SDKs published on
  `pkg.go.dev`.
- **Protocols and infrastructure:** Open multi-vendor specs (including widely
  used community Go SDKs), projects under neutral governance (such as CNCF,
  Linux Foundation, or Kubernetes), core Go OS primitives, or widely used
  open-source Go runtimes.
- **Frameworks and libraries:** Open-source Go modules on `pkg.go.dev` with
  sustained adoption and a distinct role.
- **Skills and guides:** Go-focused technical resources with a neutral
  one-line description.
- **Everything else:** Omit from this page; readers can search
  [pkg.go.dev](https://pkg.go.dev/) or browse
  [Awesome Go](https://github.com/avelino/awesome-go).

Keep each curated peer list short and alphabetical (with official SDKs listed
first where applicable).
