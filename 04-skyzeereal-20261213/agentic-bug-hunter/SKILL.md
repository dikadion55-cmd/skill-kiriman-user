---
name: agentic-bug-hunter
description: Workflow bug bounty end-to-end: recon, pre-hunt learning, hunting, chaining, validasi, reporting; plus web3/LLM/MCP audit. Diadaptasi dari SKILL.md https://github.com/awarexone/Agentic-Bug-Hunter (teks saja, tanpa script/hooks). Pakai hanya untuk target in-scope/berizin.
---

# agentic-bug-hunter

Sumber: https://github.com/awarexone/Agentic-Bug-Hunter — diinstall 13 Des 2026 atas go-ahead user, hanya isi SKILL.md yang diadaptasi. JANGAN jalankan install.sh/install_tools.sh/hooks dari repo sumber.

## Fungsi
Workflow bug bounty end-to-end: recon, pre-hunt learning, hunting, chaining, validasi, reporting; plus web3/LLM/MCP audit.

## Aturan pakai
- Hanya target in-scope program resmi / kode milik user / audit berizin. Di luar scope = stop.
- PoC aman, read-only, reproducible. Jangan klaim severity tanpa bukti.
- Validasi temuan sebelum report: dampak nyata, bukan teori/scanner noise.
- Untuk detail per topik, baca file SKILL.md sumber di indeks bawah (teks pengetahuan saja).

## Indeks skill sumber (26)
- **Agentic-Bug-Hunter** (`~/workspace/skill-review/Agentic-Bug-Hunter/SKILL.md`): Complete bug bounty workflow — recon (subdomain enumeration, asset discovery, fingerprinting, HackerOne scope, source code audit), pre-hunt learning (disclosed reports, tech stack research, mind maps,
- **agentic-app-audit** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/agentic-app-audit/SKILL.md`): Black-box security audit of a DEPLOYED AI agent (not the MCP server behind it) — tool-call hijacking, cross-session memory poisoning, confused-deputy via connected tools, agent-to-agent IDOR, excessiv
- **argus** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/argus/SKILL.md`): Argus — the all-seeing scanner suite. Six automated scanners for high-value web + LLM bug classes — CORS misconfiguration (origin reflection / null / credentialed read), CRLF & host-header injection, 
- **bb-methodology** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/bb-methodology/SKILL.md`): Use at the START of any bug bounty hunting session, when switching targets, or when feeling lost about what to do next. Master orchestrator that combines the 5-phase non-linear hunting workflow with t
- **bug-bounty** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/bug-bounty/SKILL.md`): Complete bug bounty workflow — recon, pre-hunt learning, vulnerability hunting (IDOR, SSRF, XSS, auth bypass, CSRF, race conditions, SQLi, XXE, file upload, business logic, GraphQL, HTTP smuggling, ca
- **bug-chaining** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/bug-chaining/SKILL.md`): 
- **bugcrowd-reporting** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/bugcrowd-reporting/SKILL.md`): Bugcrowd-specific reporting tactics complementing report-writing: VRT category search-and-fallback strategy when no exact match exists, manual severity override when VRT defaults underrate impact, sev
- **cicd-security** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/cicd-security/SKILL.md`): CI/CD pipeline security hunting — GitHub Actions workflow injection, secret exfiltration, self-hosted runner poisoning, dependency confusion, OIDC token theft, and supply chain attacks. Covers sisakul
- **client-reverse** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/client-reverse/SKILL.md`): Client-side request-signing and anti-bot token reversal for bug bounty — when a request carries a sign/sig/hmac/token/nonce/timestamp/X-Sensor header that Burp Repeater cannot replay, recover the sign
- **cloud-pentest** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/cloud-pentest/SKILL.md`): Post-access cloud exploitation for AWS, GCP, and Azure — what to do AFTER you obtain credentials or reach a metadata endpoint. Covers IAM enumeration and privilege escalation (iam:PassRole, CreatePoli
- **credential-attack** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/credential-attack/SKILL.md`): Password spray methodology for bug bounty — when to do it vs web-vuln hunting, the wordlist-gen + breach-check + osint-employees + spray pipeline, mode selection (http-form / oauth / o365 / okta), rat
- **graphql-audit** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/graphql-audit/SKILL.md`): GraphQL security hunting — introspection abuse, field suggestion enumeration (clairvoyance), batching DoS, IDOR via aliasing, auth bypass, injection via arguments, subscription abuse, depth/complexity
- **johnwick** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/johnwick/SKILL.md`): Use when the user says "run johnwick" / "/johnwick", hands you a bug-bounty target or scope and wants the full manual+recon+automated hunt run end-to-end, or asks to hunt a target with total coverage 
- **jsmax** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/jsmax/SKILL.md`): High-impact JavaScript analysis and exploitation engine. Use when you have a list of JS URLs and need to extract secrets, endpoints, JWTs, MD5 hashes, and critical data to prove high-impact vulnerabil
- **llm-redteam** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/llm-redteam/SKILL.md`): LLM application red-teaming — prompt injection (direct + indirect), jailbreak, system-prompt leak, data exfiltration, guardrail bypass, multi-turn crescendo, cross-lingual + cipher + invisible-unicode
- **mcp-server-audit** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/mcp-server-audit/SKILL.md`): Security audit of Model Context Protocol (MCP) servers — tool poisoning, prompt injection via tool descriptions and results, unscoped/over-privileged tools, path traversal in file tools, command injec
- **meme-coin-audit** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/meme-coin-audit/SKILL.md`): Meme coin and token security audit — rug pull detection (honeypot, hidden mint, fee manipulation, LP lock bypass), Solana SPL token analysis (freeze authority, mint authority, metadata mutability), To
- **mobile-pentest** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/mobile-pentest/SKILL.md`): Mobile app pentest for bug bounty (Android APK + iOS IPA) — runtime-first workflow: install app, proxy through Burp/mitmproxy, drive the UI, capture packets, then test the API exactly like a web targe
- **omni-killchain** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/omni-killchain/SKILL.md`): 
- **pii-hunter** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/pii-hunter/SKILL.md`): 
- **report-writing** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/report-writing/SKILL.md`): Bug bounty report writing for H1/Bugcrowd/Intigriti/Immunefi — report templates, human tone guidelines, impact-first writing, CVSS 3.1 scoring, title formula, impact statement formula, severity decisi
- **security-arsenal** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/security-arsenal/SKILL.md`): Security payloads, bypass tables, wordlists, gf pattern names, always-rejected bug list, and conditionally-valid-with-chain table. Use when you need specific payloads for XSS/SSRF/SQLi/XXE/NoSQLi/comm
- **triage-validation** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/triage-validation/SKILL.md`): Finding validation before writing any report — 7-Question Gate (all 7 questions), 4 pre-submission gates, always-rejected list, conditionally valid with chain table, CVSS 3.1 quick reference, severity
- **web2-recon** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/web2-recon/SKILL.md`): Web2 recon pipeline — subdomain enumeration (subfinder, Chaos API, assetfinder), live host discovery (dnsx, httpx), URL crawling (katana, waybackurls, gau), directory fuzzing (ffuf), JS analysis (Link
- **web2-vuln-classes** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/web2-vuln-classes/SKILL.md`): Complete reference for 26 web2 bug classes with root causes, detection patterns, bypass tables, exploit techniques, and real paid examples. Covers IDOR, auth bypass, XSS (postMessage), SSRF (11 IP byp
- **web3-audit** (`~/workspace/skill-review/Agentic-Bug-Hunter/skills/web3-audit/SKILL.md`): Smart contract security audit — 10 DeFi bug classes (accounting desync, access control, incomplete path, off-by-one, oracle, ERC4626, reentrancy, flash loan, signature replay, proxy), pre-dive kill si
