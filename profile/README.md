# CobaltoSec — AI & MCP Security Research

We build offensive security tools for the MCP/LLM ecosystem and run responsible disclosure programs.

---

## Frameworks

| Tool | Description | Install |
|------|-------------|---------|
| [**Corvus**](https://github.com/CobaltoSec/corvus) | OWASP MCP Top 10 scanner | `pip install cobaltosec-corvus` |
| [**Condor**](https://github.com/CobaltoSec/condor) | Agentic AI security scanner — OWASP ASI Top 10 | `pip install cobaltosec-condor` |
| [**llamascope-mcp**](https://github.com/CobaltoSec/llamascope-mcp) | AI infrastructure auditing (Ollama / Gradio / vLLM) | `pip install llamascope-mcp` |
| [**Merlin**](https://github.com/CobaltoSec/merlin) | LLM attack surface framework — OWASP LLM Top 10 | `pip install cobaltosec-merlin` |
| [**Kestrel**](https://github.com/CobaltoSec/kestrel) | HTB MCP pentest framework — 74 tools, 441 tests | open source |

---

## CS-01: MCP Ecosystem Audit

> 23 production MCP servers · 62 vulnerabilities · 43 true positives · 4 responsible disclosures

| GHSA | Package | Severity | Status |
|------|---------|----------|--------|
| [GHSA-mf64-cgv4-ppcx](https://github.com/advisories/GHSA-mf64-cgv4-ppcx) | @playwright/mcp (Anthropic/Microsoft) | MEDIUM | MSRC pending |
| [GHSA-7763-c5gf-v5fj](https://github.com/advisories/GHSA-7763-c5gf-v5fj) | mcp-shell-server | HIGH | Published |
| [GHSA-7w27-7xwv-x6x2](https://github.com/advisories/GHSA-7w27-7xwv-x6x2) | mcp-server-sqlite | MEDIUM | Published |
| [GHSA-pr6r-h66r-m47j](https://github.com/advisories/GHSA-pr6r-h66r-m47j) | server-everything | MEDIUM | Published |

Disclosure timeline: 90 days → [Ekoparty 2026](https://ekoparty.org).

---

🌐 [cobalto-sec.tech](https://cobalto-sec.tech)
