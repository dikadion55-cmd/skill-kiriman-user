---
name: cdmx-security-review
description: Security review + filter temuan scanner jadi yang plausible & provable; secret/dependency/CVE/OWASP check. Diadaptasi dari SKILL.md https://github.com/cdmx-in/security-review (teks saja, tanpa script/hooks). Pakai hanya untuk target in-scope/berizin.
---

# cdmx-security-review

Sumber: https://github.com/cdmx-in/security-review — diinstall 13 Des 2026 atas go-ahead user, hanya isi SKILL.md yang diadaptasi. JANGAN jalankan install.sh/install_tools.sh/hooks dari repo sumber.

## Fungsi
Security review + filter temuan scanner jadi yang plausible & provable; secret/dependency/CVE/OWASP check.

## Aturan pakai
- Hanya target in-scope program resmi / kode milik user / audit berizin. Di luar scope = stop.
- PoC aman, read-only, reproducible. Jangan klaim severity tanpa bukti.
- Validasi temuan sebelum report: dampak nyata, bukan teori/scanner noise.
- Untuk detail per topik, baca file SKILL.md sumber di indeks bawah (teks pengetahuan saja).

## Indeks skill sumber (3)
- **security-audit** (`~/workspace/skill-review/security-review/plugin/security-audit/SKILL.md`): Use when the user asks for a security review, security audit, vulnerability scan, secret scan, dependency or CVE check, OWASP review, pentest review, compliance evidence, or asks "is this safe to ship
- **security-audit-dast** (`~/workspace/skill-review/security-review/plugin/security-audit-dast/SKILL.md`): Run an authorized dynamic scan (ZAP, nuclei) or authorization probe against a running app. Only runs when the user types /security-audit-dast <url>.
- **security-audit-fix** (`~/workspace/skill-review/security-review/plugin/security-audit-fix/SKILL.md`): Apply fixes for the findings in an existing security-audit report, one commit per finding. Only runs when the user types /security-audit-fix.
