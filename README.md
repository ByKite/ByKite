<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Kite (@ByKite) — Systems and AI Infrastructure" src="./assets/banner-dark.svg" width="100%">
</picture>

<br>

I build deterministic guardrails and single-purpose Unix / MCP primitives that sit between autonomous models and production infrastructure: pre-flight budget locks, structural contract verifiers, on-chain micropayment bridges, and browser-native hardware emulators.

```sh
# 1. Pre-reserve worst-case LLM spend before opening sockets & trip repeated MCP tool loops
uvx tokfuse --max-usd 1.50 --max-loop 3 -- python agent.py

# 2. Verify HTML/JSON contracts: exit 0 on match, exit 3 on Cloudflare block, exit 2 with <2KB diff
curl -sL https://example.com/catalog | uvx domdrift check -c contract.json
```

### Open-Source Systems & Primitives

| Project | Stack | Mechanism & Boundary | Status |
| :--- | :--- | :--- | :--- |
| **[tokfuse](https://github.com/ByKite/tokfuse)** | `Python 3.11+` · `stdlib` | Local HTTP/SSE proxy (`BEGIN IMMEDIATE` SQLite WAL) that reserves `input + max_tokens` USD pre-flight and refunds unused delta on settle, paired with a `stdio` MCP loop breaker and process-group reaper. | [![PyPI](https://img.shields.io/pypi/v/tokfuse?style=flat-square&color=0969da)](https://pypi.org/project/tokfuse/) [![CI](https://github.com/ByKite/tokfuse/actions/workflows/ci.yml/badge.svg)](https://github.com/ByKite/tokfuse/actions/workflows/ci.yml) |
| **[domdrift](https://github.com/ByKite/domdrift)** | `Python 3.11+` · `stdlib` | HTML5 CSS & JSONPath contract verifier that separates `HTTP 200` anti-bot challenges (`exit 3`) from layout drift (`exit 2`, `<2KB` secret-redacted repair bundle via prefix bisection) + SSRF-safe MCP server. | [![PyPI](https://img.shields.io/pypi/v/domdrift?style=flat-square&color=0969da)](https://pypi.org/project/domdrift/) [![CI](https://github.com/ByKite/domdrift/actions/workflows/ci.yml/badge.svg)](https://github.com/ByKite/domdrift/actions/workflows/ci.yml) |
| **[datatoll-mcp](https://github.com/ByKite/datatoll-mcp)** | `TypeScript` · `MCP` · `x402` | Stateless Streamable HTTP MCP bridge with Base USDC (`x402`) per-request cryptographic settlement for structured commercial datasets. | [![License: MIT](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)](https://github.com/ByKite/datatoll-mcp/blob/main/LICENSE) |
| **[LanQiao](https://github.com/ByKite/LanQiao)** | `Rust` · `WASM` · `React` | Cycle-accurate Intel 8051 MCU simulator compiled to `wasm32-unknown-unknown`, executing Keil `.hex` binaries client-side with matrix keypad, UART baud timing, and LED PWM integration. | [![Live Demo](https://img.shields.io/badge/demo-live-1a7f37?style=flat-square)](https://lanqiao.thecode.blog/) [![CI](https://github.com/ByKite/LanQiao/actions/workflows/ci.yml/badge.svg)](https://github.com/ByKite/LanQiao/actions/workflows/ci.yml) |
| **[handwriting-answer](https://github.com/ByKite/handwriting-answer)** | `Python` · `FastAPI` · `React` | Local-first multimodal reasoning and A4 stroke-layout synthesis workbench over OpenAI-compatible Vision & Image endpoints. | [![CI](https://github.com/ByKite/handwriting-answer/actions/workflows/ci.yml/badge.svg)](https://github.com/ByKite/handwriting-answer/actions/workflows/ci.yml) |

### Selected Upstream Engineering

- **[unclecode/crawl4ai#2655](https://github.com/unclecode/crawl4ai/pull/2655)** (`88k+ ★`) — Preserved `RoundRobinProxyStrategy` proxy pools across `CrawlerRunConfig.dump()` / `load()` serialization round-trips and guarded empty iterators against PEP 479 `RuntimeError` while keeping `Provenance.UNTRUSTED` rejection intact.
- **[backnotprop/plannotator#3879](https://github.com/backnotprop/plannotator/pull/3879)** (`15.8k+ ★`) — Handled trailing tab timestamp metadata when unquoting C-escaped Git diff file paths in code review patches.
- **[ViceVerse-cz/Serein#1106](https://github.com/ViceVerse-cz/Serein/pull/1106)** (`2k ★` · Merged) — Decoupled Arch Linux package dependency version floors from build-host installed package versions.

### Engineering Principles

- **Zero-dependency cold start where possible**: CLI guardrails (`tokfuse`, `domdrift`) ship on pure Python 3.11+ standard library so `uvx <tool>` starts in milliseconds inside ephemeral CI runners and agent sandboxes without C-extension or transitive version conflicts.
- **Explicit failure exit codes over silent fallbacks**: Separate network/input errors (`1`), structural drift (`2`), anti-bot soft-blocks (`3`), and budget/loop trips (`75`/`76`) at the process boundary before downstream state is mutated.
- **Least-privilege supply chain**: All GitHub Actions workflows run with `permissions: contents: read`, `persist-credentials: false`, SHA-pinned actions, and OIDC trusted publishing.
