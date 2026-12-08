# SandboxAPI MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-blue)](https://modelcontextprotocol.io)
[![Languages](https://img.shields.io/badge/languages-12-green)](https://sandboxapi.dev)
[![License](https://img.shields.io/badge/license-MIT-orange)](LICENSE)

Hosted Streamable HTTP Model Context Protocol (MCP) adapter for **SandboxAPI V4.4.0**. Connect MCP-compatible AI agents to isolated code execution in 12 programming languages backed by gVisor-sandboxed Docker containers with 12-language `sbx-runner` warm pools. All code execution is performed by the SandboxAPI V4 REST API through either the RapidAPI gateway or Direct SandboxAPI accounts.

> **Hosted remote only:** SandboxAPI does not publish a standalone public Docker image or local package for this adapter. Connect directly to `https://mcp.sandboxapi.dev/mcp` using your RapidAPI subscription key or Direct SandboxAPI key (`sbx_...`), or use the remote-only stdio bridge `sbx mcp`. (The pre-V4 prototype is preserved on branch `archive/v1.0.0-pre-v4` / tag `v1.0.0-pre-v4`.)

## Availability and billing

The hosted Streamable HTTP endpoint is:

```text
https://mcp.sandboxapi.dev/mcp
```

It accepts either your RapidAPI key or a Direct SandboxAPI key (`sbx_...`) as an HTTP Bearer token (`Authorization: Bearer <your API key>`). Each key remains request-scoped and is forwarded only to its pinned upstream origin (`https://sandboxapi.p.rapidapi.com:443` for RapidAPI keys; `https://api.sandboxapi.dev:443` for Direct `sbx_...` keys) with zero cross-channel forwarding.

For **RapidAPI keys**, `tools/list` advertises four stateless tools; each invocation maps to exactly one RapidAPI endpoint call, so it uses one RapidAPI request:

| MCP tool | RapidAPI endpoint |
|---|---|
| `execute_code` | `POST /v1/execute` (or `POST /v1/execute/stream` when `_meta.progressToken` is sent) |
| `execute_batch` | `POST /v1/execute/batch` |
| `list_languages` | `GET /v1/languages` |
| `get_capabilities` | `GET /v1/languages`, with adapter metadata derived locally |

For **Direct SandboxAPI keys (`sbx_...`)**, `tools/list` additionally exposes four Direct-only stateful session tools, and `get_capabilities` calls `GET /v1/me` (unmetered) to return caller-specific tier, limits, quota, and per-tool billing rules:

| Direct MCP tool | Direct REST endpoint | Direct billing |
|---|---|---|
| `session_start` | `POST /v1/sessions` (optional fixed `network_enabled` / `allowed_domains`) | Unmetered (bounded by concurrency and hourly rate limits) |
| `session_execute` | `POST /v1/sessions/{id}/execute` (default 32 KiB output cap, configurable via `max_output_bytes`) | 1 run |
| `session_inspect` | `GET /v1/sessions/{id}` or `GET /v1/sessions/{id}/files` | Unmetered |
| `session_close` | `DELETE /v1/sessions/{id}` | Unmetered |

All tools emit MCP `structuredContent` alongside JSON fallback text, carry static MCP annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`), and preserve `Retry-After` guidance on `429`/`503` responses. The adapter never falls back to local execution in release mode.

Authentication requires an MCP client that can attach a custom `Authorization` header. Claude Code, Codex, Cursor, VS Code, and Google Antigravity support this directly. Claude Desktop's remote connector UI can also send request headers for organizations with access to Anthropic's limited beta. SandboxAPI does not yet expose OAuth onboarding. Never put an API key in the endpoint URL.

## Current scope

- Twelve runtimes backed by single-use `sbx-runner` warm pools: Python, JavaScript, TypeScript, Bash, Java, C++, C, Go, PHP, Ruby, C#, and Rust
- Four stateless tools for RapidAPI keys; eight tools (adding `session_start`, `session_execute`, `session_inspect`, `session_close`) for Direct `sbx_...` keys
- Streamable HTTP transport (`POST /mcp` stateless JSON-RPC, upgrading to per-request SSE `notifications/progress` when `execute_code` callers supply `_meta.progressToken`) and remote-only stdio bridge (`sbx mcp`)
- gVisor (`runsc`) isolation and normal REST resource controls
- Stateless MCP tools (`execute_code`, `execute_batch`) keep execution network off; Direct `session_start` optionally accepts fixed `network_enabled` / `allowed_domains` on eligible paid plans
- Package install, binary file upload/download, opt-in persistent Python kernels (`interpreter_mode: "persistent"`), raw SSE streaming, and async remain REST-only (RapidAPI sessions also remain REST-only)

## Tools

### `execute_code`

Execute one source snippet in a fresh sandbox.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `language` | string | Yes | `python3`, `javascript`, `typescript`, `bash`, `java`, `cpp`, `c`, `go`, `php`, `ruby`, `csharp`, or `rust` |
| `code` | string | Yes | Source code, up to 1 MB |
| `timeout` | integer | No | Requested seconds; hosted adapter ceiling 150, with BASIC limited to 30 and PRO to 60 |
| `stdin` | string | No | Standard input, up to 1 MB |
| `max_output_bytes` | integer | No | Optional stdout/stderr byte cap per stream (1 to 262,144) |

The complete encoded JSON-RPC HTTP request has one shared 2 MiB envelope. `code` and `stdin` each have a 1 MiB field ceiling, but JSON escaping and protocol overhead mean they cannot both reach that ceiling in one request. Hosted `execute_code` returns at most 256 KiB for each of `stdout` and `stderr`. The `truncated` flag reports clipped output. The corresponding direct REST single-execution limit is 1 MiB per stream.

Example result:

```json
{
  "id": "exec_abc123",
  "status": "completed",
  "language": "python3",
  "stdout": "Hello, World!\n",
  "stderr": "",
  "exit_code": 0,
  "execution_time_ms": 42,
  "memory_used_kb": 8192
}
```

### `execute_batch`

Execute independent snippets through the REST batch endpoint. The adapter accepts at most 20 items. BASIC is limited to 10 items, and every paid plan (PRO, ULTRA, MEGA) can submit up to 20. One batch tool invocation is one RapidAPI request, regardless of item count. REST batch work uses bounded workers, preserves input order, and has a 150-second request wall-clock budget. Managed HTTPS is not available in batch requests. Each returned batch item retains at most 16 KiB for each of `stdout` and `stderr` and reports `truncated` on overflow.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `executions` | array | Yes | 1–20 objects with `language`, `code`, and optional `timeout`/`stdin`; BASIC accepts at most 10 |

### `list_languages`

Return the languages and runtime versions reported by `GET /v1/languages`.

### `get_capabilities`

Call `GET /v1/languages` once and combine that result with the adapter's own four-tool metadata. The returned `max_request_body_bytes` (2,097,152), `max_output_size_bytes` (262,144), `global_max_timeout_seconds` (150), and `global_max_batch_size` (20) are V4 adapter ceilings, not the caller's active entitlements. The output value is per stdout/stderr stream for single execution; batch output retains 16 KiB per stream per item. The authenticated RapidAPI plan may impose lower limits.

## Supported Languages

| Language | Canonical ID | Version | Aliases |
|---|---|---|---|
| Python | `python3` | 3.12.3 | `python`, `py`, `py3` |
| JavaScript (Node.js) | `javascript` | 22.21+ | `js`, `node`, `nodejs` |
| TypeScript | `typescript` | 5.6.3 | `ts` |
| Bash | `bash` | 5.2 | `sh`, `shell` |
| Java | `java` | 21 | `jdk` |
| C++ | `cpp` | GCC 12 | `c++`, `cplusplus` |
| C | `c` | GCC 12 | `gcc` |
| Go | `go` | 1.22 | `golang` |
| PHP | `php` | 8.5 | — |
| Ruby | `ruby` | 4.0 | `rb` |
| C# | `csharp` | .NET 10 (C# 14) | `c#`, `cs` |
| Rust | `rust` | 1.99 | `rs` |

## Client setup

Subscribe to [SandboxAPI on RapidAPI](https://rapidapi.com/sandboxapidev/api/sandboxapi). For clients using an environment variable below, provide `SANDBOXAPI_RAPIDAPI_KEY` to the process that launches the client. A desktop app opened from a launcher may not inherit your terminal's environment. Keep actual keys in environment variables, secret stores, or personal configuration outside your repository.

### Claude Code

Add this to `.mcp.json` at your project root. Claude Code expands the environment variable in the header; the file itself contains no secret. Approve the server when prompted, then check its connection with `/mcp`.

```json
{
  "mcpServers": {
    "sandboxapi": {
      "type": "http",
      "url": "https://mcp.sandboxapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${SANDBOXAPI_RAPIDAPI_KEY}"
      }
    }
  }
}
```

[Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).

### Codex

Add this to `~/.codex/config.toml`. The environment variable supplies the Bearer token without storing it in the TOML file. The tool timeout allows for the hosted adapter's 150-second execution ceiling and response delivery.

```toml
[mcp_servers.sandboxapi]
url = "https://mcp.sandboxapi.dev/mcp"
bearer_token_env_var = "SANDBOXAPI_RAPIDAPI_KEY"
tool_timeout_sec = 180
```

Alternatively, register the server with the CLI, then set `tool_timeout_sec` in the generated configuration if you need runs longer than Codex's default 60-second tool timeout:

```sh
codex mcp add sandboxapi --url https://mcp.sandboxapi.dev/mcp --bearer-token-env-var SANDBOXAPI_RAPIDAPI_KEY
```

[Codex MCP documentation](https://developers.openai.com/codex/mcp/).

### Cursor

Add this to your personal `~/.cursor/mcp.json` and restart Cursor. Its environment variable syntax differs from Claude Code's.

```json
{
  "mcpServers": {
    "sandboxapi": {
      "url": "https://mcp.sandboxapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SANDBOXAPI_RAPIDAPI_KEY}"
      }
    }
  }
}
```

[Cursor MCP documentation](https://cursor.com/docs/mcp).

### VS Code Local harness (compatibility profile)

Subscribe to [SandboxAPI on RapidAPI](https://rapidapi.com/sandboxapidev/api/sandboxapi), then use this profile in the Local harness through `.vscode/mcp.json` or your VS Code user MCP configuration. The current guided flow labels these destinations deprecated compatibility options. Prompt inputs are not forwarded to Copilot harness sessions; use the official configuration-destination guidance for those:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "sandboxapi-key",
      "description": "SandboxAPI RapidAPI key",
      "password": true
    }
  ],
  "servers": {
    "sandboxapi": {
      "type": "http",
      "url": "https://mcp.sandboxapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${input:sandboxapi-key}"
      }
    }
  }
}
```

For another client, use Streamable HTTP only if it supports a custom header:

```text
URL: https://mcp.sandboxapi.dev/mcp
Authorization: Bearer <your RapidAPI key>
```

Do not commit a key to a repository. Prefer the client's prompted-secret or credential-store feature.

### Google Antigravity

In the IDE, open **MCP Servers → Manage MCP Servers → View raw config**. Use `serverUrl` for the remote endpoint. Replace the placeholder only in personal `mcp_config.json`; keep the actual key out of shared workspace files.

```json
{
  "mcpServers": {
    "sandboxapi": {
      "serverUrl": "https://mcp.sandboxapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_RAPIDAPI_KEY"
      }
    }
  }
}
```

[Antigravity MCP documentation](https://antigravity.google/docs/mcp).

### Claude Desktop

Use **Customize → Connectors → Add custom connector** for a remote server, rather than putting a remote URL into `claude_desktop_config.json`, which configures local MCP servers. Anthropic's request-header authentication is a limited beta available only to selected organizations. If your connector dialog includes **Request headers**, choose **No sign-in** and configure:

```text
URL: https://mcp.sandboxapi.dev/mcp
Request header: Authorization
Value: Bearer <your RapidAPI key>
```

If Request headers is unavailable, use one of the coding clients above. SandboxAPI OAuth onboarding remains planned.

[Claude connector authentication documentation](https://claude.com/docs/connectors/custom/add-unlisted#authenticate-with-request-headers).

### Independently check the connection

Use the checked setup recipe and importable MCP Inspector template at [sandboxapi.dev/resources/mcp-setup/](https://sandboxapi.dev/resources/mcp-setup/) with a personal copy outside shared source control.

## Plan enforcement

These are the V4.4.0 RapidAPI entitlements enforced after the MCP adapter calls RapidAPI:

| Plan | Price | Requests / RapidAPI subscription period | Hosted MCP timeout | Accepted batch items |
|---|---:|---:|---:|---:|
| **BASIC** | $0 | 500 | 30s | 10 |
| **PRO — Recommended** | $19 | 10,000 | 60s | 20 |
| **ULTRA** | $49 | 50,000 | 150s | 20 |
| **MEGA** | $149 | 200,000 | 150s | 20 |

One call to any RapidAPI endpoint is one request. RapidAPI's Bandwidth billing object includes 10,240 MB/month (1 unit = 1 MB), then $0.001 per MB above that allowance.

RapidAPI's gateway maximum is 180 seconds. Hosted MCP deliberately stops response-held execution and batch work at 150 seconds, leaving 30 seconds for result delivery and cleanup. ULTRA's 300-second and MEGA's 600-second limits are available only on the REST async endpoint, which MCP does not expose.

The table does not imply that MCP exposes every REST feature. Stateful sessions and their Pro/Ultra/Mega ceilings of 2/5/8 are REST-only. Managed public HTTPS is also REST-only and off by default; BASIC and playground are denied, while PRO, ULTRA, and MEGA can opt in and optionally provide up to 32 exact or explicit wildcard domain rules.

## Security boundary

Hosted release mode:

- binds only to an explicit loopback address behind Caddy TLS ingress;
- forwards only to pinned HTTPS origins (`https://sandboxapi.p.rapidapi.com:443` for RapidAPI keys; `https://api.sandboxapi.dev:443` for Direct `sbx_...` keys) with zero cross-channel forwarding;
- disables redirects, environment proxies, and dials to any other host;
- bounds request and response sizes and applies cancellation/time limits;
- accepts stateless JSON-RPC over `POST /mcp` only: other methods return 405 before authentication or capacity accounting, and the standalone GET SSE stream is disabled so idle connections cannot pin capacity;
- limits in-flight requests per Bearer token (`MCP_MAX_CONCURRENT_PER_KEY`, default 4; excess calls get 429 with `Retry-After`) inside the process-wide `MCP_MAX_CONCURRENT_REQUESTS` cap (default 32; excess calls get 503);
- never logs, persists, or shares the caller's RapidAPI key (Caddy strips `Authorization` from access logs);
- constructs no Docker executor and has no direct-execution fallback.

The downstream REST service provides gVisor (`runsc`) isolation, resource limits, and ephemeral stateless containers. Because the MCP schemas have no `network` object, MCP executions remain on the default network-off path. Package installs and stateful workflows use separate REST endpoints and are not MCP tools.

## Removal and support

To disconnect SandboxAPI MCP, remove the `sandboxapi` entry from your MCP client configuration and, if desired, rotate or revoke your application key in your RapidAPI dashboard.

- General support: [hello@sandboxapi.dev](mailto:hello@sandboxapi.dev)
- Security contact: [security@sandboxapi.dev](mailto:security@sandboxapi.dev) · [Trust Center](https://sandboxapi.dev/security/)

## Links

- [Website](https://sandboxapi.dev)
- [Hosted MCP guide](https://sandboxapi.dev/mcp/)
- [REST documentation](https://sandboxapi.dev/docs/)
- [Trust Center](https://sandboxapi.dev/security/)
- [RapidAPI listing](https://rapidapi.com/sandboxapidev/api/sandboxapi)
- [MCP specification](https://modelcontextprotocol.io)

## License

MIT — see [LICENSE](LICENSE).
