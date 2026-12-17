---
name: netresearch-security-audit
description: Security assessment OWASP Top10/API/LLM, CWE Top 25, CVSS; PHP/TYPO3, API, frontend, IaC. Diadaptasi dari SKILL.md https://github.com/netresearch/security-audit-skill (teks saja, tanpa script/hooks). Pakai hanya untuk target in-scope/berizin.
---

# netresearch-security-audit

Sumber: https://github.com/netresearch/security-audit-skill — diinstall 13 Des 2026 atas go-ahead user, hanya isi SKILL.md yang diadaptasi. JANGAN jalankan install.sh/install_tools.sh/hooks dari repo sumber.

## Fungsi
Security assessment OWASP Top10/API/LLM, CWE Top 25, CVSS; PHP/TYPO3, API, frontend, IaC.

## Aturan pakai
- Hanya target in-scope program resmi / kode milik user / audit berizin. Di luar scope = stop.
- PoC aman, read-only, reproducible. Jangan klaim severity tanpa bukti.
- Validasi temuan sebelum report: dampak nyata, bukan teori/scanner noise.
- Untuk detail per topik, baca file SKILL.md sumber di indeks bawah (teks pengetahuan saja).

## Indeks skill sumber (1)
- **security-audit** (`~/workspace/skill-review/netresearch-security-audit/skills/security-audit/SKILL.md`): Use when conducting security assessments — OWASP Top 10 / API / LLM, CWE Top 25, CVSS scoring — auditing PHP/TYPO3, APIs, frontend, Terraform/K8s/Docker IaC, AWS cloud, AI agent configs, or scanning d
