# Gaussian Labs

**Deterministic supply-chain security and runtime controls for MCP servers and AI coding agents.**

- Website: [https://www.gaussianlabs.dev](https://www.gaussianlabs.dev)
- Latest Research: [State of MCP & Coding-Agent Supply-Chain Integrity (Late 2026)](https://www.gaussianlabs.dev/research/state-of-mcp-2026)
- Security & Design Partners: [bright@gaussianlabs.dev](mailto:bright@gaussianlabs.dev)

---

## Flagship Open-Source Project: [Piton](https://github.com/gaussian-labs/piton) (`v0.5.1`, MIT)

[![PyPI](https://img.shields.io/pypi/v/piton-cli?color=f97316&label=PyPI)](https://pypi.org/project/piton-cli/)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-Piton%20Action-0b0d12?logo=github)](https://github.com/marketplace/actions/piton-mcp-lockfile-ai-agent-supply-chain-gate)
[![CI](https://github.com/gaussian-labs/piton/actions/workflows/ci.yml/badge.svg)](https://github.com/gaussian-labs/piton/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](https://github.com/gaussian-labs/piton/blob/main/LICENSE)

Instead of wrapping AI agents in probabilistic prompt firewalls, Piton enforces deterministic cryptographic pins, static config linting, offline shadow-to-enforce replay, and wire-speed Envoy runtime controls:

- **Split-Hash MCP Lockfiles (`piton.lock`):** Separates `inputSchema` (`structural_sha256`) from docstring prose (`description_sha256`) so third-party rug pulls and silent parameter injections fail closed without breaking CI on internal docstring edits.
- **Coding-Agent RCE Scanner (`uvx piton-cli scan --repo .`):** Zero-egress, 2-dependency CLI (`pydantic` + `pyyaml`, no LLM keys) catching `.claude/settings.json` hook RCE, `.vscode/tasks.json` `folderOpen` autorun, malicious `.mcp.json` STDIO commands, and hidden Unicode overrides in `.cursor/rules`, with native OASIS SARIF v2.1.0 output (`--format sarif`).
- **Shadow Replay & Policy Compilers (`piton replay` / `piton export`):** Replays tokenized OpenTelemetry spans offline to verify zero false blocks before compiling to `CEL` ([Solo.io `agentgateway`](https://github.com/gaussian-labs/piton/blob/main/docs/integrations/solo-agentgateway.md)), `Cedar` ([Stacklok ToolHive](https://github.com/gaussian-labs/piton/blob/main/docs/integrations/stacklok-toolhive.md)), Claude Code `managed-mcp.json`, or Cursor enterprise allowlists.
- **Go Envoy v3 `ext_proc` Sidecar & Control Plane:** Distroless multi-arch sidecar enforcing live `tools/list` pinning, OIDC JWKS / RFC 8693 OBO, response projection, secret scrubbing, and Slack/Web MRTR approvals.

### Try It in 10 Seconds

```bash
# Scan any repository locally (zero install, zero egress)
uvx piton-cli scan --repo .

# Or test against our intentionally poisoned fixture repository
git clone https://github.com/gaussian-labs/piton-vuln-demo.git && uvx piton-cli scan --repo piton-vuln-demo
```

---

## Repositories

| Repository | Purpose |
| :--- | :--- |
| [**`gaussian-labs/piton`**](https://github.com/gaussian-labs/piton) | Core Python CLI (`piton-cli`), GitHub Action, SARIF/CEL/Cedar/IDE exporters, Go Envoy v3 `ext_proc` sidecar, Helm chart, and Control Plane |
| [**`gaussian-labs/piton-vuln-demo`**](https://github.com/gaussian-labs/piton-vuln-demo) | Intentionally poisoned `.claude/`, `.vscode/`, `.mcp.json`, and `.cursor/rules/` fixture repository verified in CI |
| [**`gaussian-labs/gaussianlabs-site`**](https://github.com/gaussian-labs/gaussianlabs-site) | Public website (`www.gaussianlabs.dev`) and empirical MCP supply-chain research reports |
