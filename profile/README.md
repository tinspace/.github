![Tin Suite: security, chaos testing and forensics for AI agents](https://github.com/tinspace/.github/raw/main/docs/media/tin-suite-hero.svg)

# Tin Suite — Security, Chaos Testing & Forensics for AI Agents

[![Tinplate MCP on Glama](https://glama.ai/mcp/connectors/dev.tinplate/edge-apis/badges/score.svg)](https://glama.ai/mcp/connectors/dev.tinplate/edge-apis)
[![TinTrace MCP on Glama](https://glama.ai/mcp/connectors/io.github.tinspace/tintrace/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.tinspace/tintrace)
[![GitHub Marketplace Actions](https://img.shields.io/badge/GitHub_Marketplace-3_Actions_Live-2ea44f?logo=github)](https://github.com/marketplace?query=tinspace)
[![Plugin Directory](https://img.shields.io/badge/Plugin_Directory-Tinplate_%26_TinTrace-111827)](https://grok-build.directory/plugins/tinplate-ai-agent-security-guardrails)
[![TinLab 100/100 Agent Ready](https://img.shields.io/badge/TinLab_Readiness-100%2F100_Agent_Ready-22c55e)](https://tinlab.dev/ratings)
[![Tin Suite Hub](https://img.shields.io/badge/Tin_Suite-tinspace.dev-111827)](https://tinspace.dev)

> **Prevent (`tinplate.dev`) -> Test (`tinlab.dev`) -> Investigate (`tintrace.dev`)**
> Deterministic, zero-storage edge infrastructure for **MCP**, **A2A v1.0**, and **x402 v2** agents.

---

## The 3-Pillar Tin Suite Loop

| Pillar | What It Does | Browser / Hosted MCP | SDKs & CLI | Public Repo |
| --- | --- | --- | --- | --- |
| **01 · Prevent — Tinplate** | Deterministic edge guardrails: prompt injection, PII/secret redaction, MCP manifest linting, x402 spend caps (`18` keyless MCP tools / `30` w/ key). | [tinplate.dev](https://tinplate.dev) · `https://api.tinplate.dev/mcp` · [Glama](https://glama.ai/mcp/connectors/dev.tinplate/edge-apis) | `npm i @tinspace/tinplate-sdk` · `pip install tinplate` | [tinspace/tinplate-action](https://github.com/tinspace/tinplate-action) |
| **02 · Test — TinLab** | `64`-scenario deterministic chaos sandbox (`24` x402 + `23` MCP + `17` A2A), `8` mock facilitator profiles, `0–100` Readiness Scores + Ed25519 JWS attestations. | [tinlab.dev](https://tinlab.dev) · [sandbox.tinlab.dev](https://sandbox.tinlab.dev) · [Ratings](https://tinlab.dev/ratings) | Rust CLI `v0.1.0` · `npm i @tinspace/tinlab-trust-gate` · `pip install tinlab` | [tinspace/tinlab-action](https://github.com/tinspace/tinlab-action) |
| **03 · Investigate — TinTrace** | Zero-storage black-box recorder, SHA-256 JCS + Ed25519 verifier, structural diff gate & TinLab YAML exporter (`4` MCP tools w/ `outputSchema`). | [tintrace.dev](https://tintrace.dev) · `https://api.tintrace.dev/mcp` · [Glama](https://glama.ai/mcp/connectors/io.github.tinspace/tintrace) | Rust CLI `v0.1.0` · `npm i @tinspace/tintrace-hono` | [tinspace/tintrace-action](https://github.com/tinspace/tintrace-action) |

---

## Connect Both Hosted MCP Servers (No Signup Required)

```json
{
  "mcpServers": {
    "tinplate": {
      "url": "https://api.tinplate.dev/mcp"
    },
    "tintrace": {
      "url": "https://api.tintrace.dev/mcp"
    }
  }
}
```

---

## Live Workflow Previews

| Tinplate Guardrails | TinLab Chaos Sandbox | TinTrace Forensics |
| --- | --- | --- |
| ![Tinplate Demo](https://github.com/tinspace/tinplate-action/raw/main/docs/media/tinplate-cli-guardrails.gif) | ![TinLab Demo](https://github.com/tinspace/tinlab-action/raw/main/docs/media/tinlab-cli-chaos.gif) | ![TinTrace Demo](https://github.com/tinspace/tintrace-action/raw/main/docs/media/tintrace-cli-forensics.gif) |

---

## Zero-Storage Guarantee & Service Policy

- **Zero Payload Logging:** Tinplate, TinTrace, and TinLab public endpoints evaluate payloads statelessly in memory (`0` D1, `0` KV, `0` R2 storage bindings on `tintrace.dev` / `api.tintrace.dev`; `tintrace.dev` browser viewer enforces `connect-src 'none'`).
- **Support & Security:** [tinspace.dev](https://tinspace.dev) · [support@tinspace.dev](mailto:support@tinspace.dev) · [security@tinspace.dev](mailto:security@tinspace.dev)
- **Service Policy:** All self-serve Tin Suite APIs, MCP endpoints, sandbox, CLI, and SDKs are **provided as-is, best-effort, no SLA unless agreed in a written Business/Enterprise contract.**
