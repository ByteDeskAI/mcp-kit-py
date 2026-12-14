# Helms AI MCP Kit for Python (`mcp-kit-py`)

Strict, zero-dependency Python 3.11+ runtime for the **Helms AI MCP Kit** unified `MCP / CLI -> API` contract, matching `mcp-kit-ts` and `mcp-kit-go`.

> **Canonical Umbrella & Documentation Portal:** [https://github.com/Helms-AI/mcp-kit](https://github.com/Helms-AI/mcp-kit)

## Highlights

- **Single Command Contract (`CommandSpec[TIn, TOut, TCtx]`):** Define each operation once with typed input validation (`Protocol`), handler, JSON Schema, operation kind (`read` | `write` | `destructive`), and optional `read_only_description`.
- **Enforced Parity (`CommandRegistry[TCtx]`):** Enforces `<tool_prefix>_` naming, `[WRITE] ` description prefix on mutating operations, unique `id` / `mcp_name` / `cli_path`, and `verify_parity()`.
- **Dual Adapters over One Execution Pipeline:**
  - **MCP Stdio JSON-RPC 2.0 Server (`McpStdioServer`):** Supports both `Content-Length` and NDJSON framing, `initialize`, `ping`, `tools/list`, and `tools/call`, automatically stripping write tools and swapping to `read_only_description` when `read_only=True`. Includes `register_with_mcp_sdk()` for optional integration with the official `mcp` Python SDK.
  - **CLI Dispatcher (`dispatch_cli`):** Parses `--flag value`, `--flag=value`, boolean flags, and `--json <payload>`, executing the exact same validation, read-only guard, audit hook, and handler in-process.
- **Runtime Guards & Observability:** `READ_ONLY_HEADER` (`x-mcp-read-only`), `REQUEST_ID_HEADER` (`x-request-id`), `assert_not_in_kubernetes()`, `AuditWriter` (`MemoryAuditWriter`, `JsonlAuditWriter`), `HealthRegistry` (`/healthz`, `/readyz`), and `CompactionBudget`.
- **Zero Core Runtime Dependencies:** Built exclusively on Python 3.11+ standard library with optional extras for `mcp` and `pydantic>=2.0`.

## Installation

```bash
pip install helms-mcp-kit
```

Optional extras:

```bash
pip install "helms-mcp-kit[pydantic]"
pip install "helms-mcp-kit[mcp]"
```

## Quick Start

```python
from dataclasses import dataclass
from mcp_kit_py import (
    CommandRegistry,
    CommandSpec,
    McpServerConfig,
    McpStdioServer,
    MemoryAuditWriter,
    ObjectValidator,
    CliOptions,
    dispatch_cli,
)
from mcp_kit_py.types import JsonObject


@dataclass(frozen=True)
class PingInput:
    target: str


@dataclass(frozen=True)
class AppContext:
    environment: str


def parse_ping(raw: JsonObject) -> PingInput:
    target = raw.get("target")
    if not isinstance(target, str) or not target:
        raise ValueError("target must be a non-empty string")
    return PingInput(target=target)


def handle_ping(inp: PingInput, ctx: AppContext) -> JsonObject:
    return {"pong": inp.target, "env": ctx.environment}


registry: CommandRegistry[AppContext] = CommandRegistry(tool_prefix="demo")
registry.register(
    CommandSpec(
        id="ping",
        mcp_name="demo_ping",
        cli_path=("ping",),
        description="Ping a target service.",
        read_only_description="Ping a target service (read-only mode).",
        operation="read",
        input_schema={
            "type": "object",
            "properties": {"target": {"type": "string"}},
            "required": ["target"],
        },
        validator=ObjectValidator(parse_ping),
        handler=handle_ping,
    )
)

registry.verify_parity(strict=True)

# Run via CLI
audit = MemoryAuditWriter()
cli_result = dispatch_cli(
    registry,
    ["ping", "--target", "api"],
    AppContext(environment="prod"),
    options=CliOptions(audit_writer=audit),
)
print(cli_result.stdout)

# Or run as MCP stdio server
server = McpStdioServer(
    registry,
    config=McpServerConfig(name="demo-mcp", version="0.1.0", audit_writer=audit),
)
```

## Development

```bash
python3 -m unittest discover -s tests -v
pytest --cov=src/mcp_kit_py --cov-branch --cov-fail-under=80
mypy --strict src/mcp_kit_py
```

## License

MIT — see [LICENSE](LICENSE).
