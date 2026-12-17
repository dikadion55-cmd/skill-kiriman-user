---
name: cloudflare-security-audit
description: Audit kode berlapis dengan re-check anti false-positive untuk codebase/API/CLI/library. Diadaptasi dari SKILL.md https://github.com/cloudflare/security-audit-skill (teks saja, tanpa script/hooks). Pakai hanya untuk target in-scope/berizin.
---

# cloudflare-security-audit

Sumber: https://github.com/cloudflare/security-audit-skill — diinstall 13 Des 2026 atas go-ahead user, hanya isi SKILL.md yang diadaptasi. JANGAN jalankan install.sh/install_tools.sh/hooks dari repo sumber.

## Fungsi
Audit kode berlapis dengan re-check anti false-positive untuk codebase/API/CLI/library.

## Aturan pakai
- Hanya target in-scope program resmi / kode milik user / audit berizin. Di luar scope = stop.
- PoC aman, read-only, reproducible. Jangan klaim severity tanpa bukti.
- Validasi temuan sebelum report: dampak nyata, bukan teori/scanner noise.
- Untuk detail per topik, baca file SKILL.md sumber di indeks bawah (teks pengetahuan saja).

## Indeks skill sumber (2)
- **lean** (`~/workspace/skill-review/security-audit-skill/bench/audit-variants/lean/SKILL.md`): Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused reviews, vulnerability research, security audits, pen t
- **security-audit** (`~/workspace/skill-review/security-audit-skill/skills/security-audit/SKILL.md`): Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused reviews, vulnerability research, security audits, pen t
