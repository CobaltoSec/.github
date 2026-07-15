# CobaltoSec

**Offensive Security Platform Engineering** — building AI-native security tooling.

We build platforms that reduce an unknown target to an executable attack chain, with an intelligence layer applied before execution. Not automation for automation's sake — decision systems that keep the operator in control at the moments that matter.

## Tools

| Tool | Description | Status |
|---|---|---|
| **[Corvus](https://github.com/CobaltoSec/corvus)** | OWASP MCP Top 10 scanner — 34 modules, 300 servers audited, 50 responsible disclosures | Active |
| **[Kestrel](https://github.com/CobaltoSec/kestrel)** | AI-native HTB engagement framework — 77 MCP tools, blind fingerprinting, cross-session resume | Active |
| **[llamascope-mcp](https://github.com/CobaltoSec/llamascope-mcp)** | AI infrastructure auditing MCP server — detects exposed Ollama/Gradio/vLLM/LMStudio | Active |
| **[Merlin](https://github.com/CobaltoSec/merlin)** | LLM Attack Surface Framework — OWASP LLM Top 10 coverage, prompt injection chains | Active |
| **[Condor](https://github.com/CobaltoSec/condor)** | OWASP ASI Top 10 scanner for agentic AI platforms (Flowise, Langflow, Dify, AutoGen) | Active |

## Approach

The standard toolchain runs blind. We add an intelligence layer first:

- **MCP ecosystem**: automated security audit at scale — 300+ production servers, 50 advisories filed
- **HTB / engagements**: fingerprint → knowledge query → directed execution — ~6 operator decisions, not 19
- **AI infrastructure**: detect exposed instances before attackers do — model poisoning, config leaks, CVEs
- **LLM surfaces**: prompt injection chains, jailbreak taxonomy, tool-call abuse

## Responsible Disclosure

50 security advisories filed — 7 published, 43 in active coordinated 90-day disclosure window.  
Published: [GHSA-43j9](https://github.com/advisories/GHSA-43j9-hmpq-cgv7) · [GHSA-hv3x](https://github.com/advisories/GHSA-hv3x-m9fv-4vhf) · [GHSA-3f55](https://github.com/advisories/GHSA-3f55-qgq4-f88c) · [GHSA-jgxf](https://github.com/advisories/GHSA-jgxf-j67w-w284) · [GHSA-32vx](https://github.com/advisories/GHSA-32vx-mq6h-p8f3) · [GHSA-wx78](https://github.com/advisories/GHSA-wx78-8jx3-wcv9) · [GHSA-prc4](https://github.com/advisories/GHSA-prc4-649r-564g)

## Stack

Python · Claude Code · MCP SDK · PostgreSQL · pgvector · Kali Linux

---

[cobalto-sec.tech](https://cobalto-sec.tech) · HTB: [Cobalt0](https://app.hackthebox.com/profile/Cobalt0)
