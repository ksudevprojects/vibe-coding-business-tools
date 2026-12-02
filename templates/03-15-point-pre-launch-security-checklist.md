# 15-Point Pre-Launch Security & Privacy Checklist — Ksu Dev

1. [ ] Zero hardcoded secret API keys (`sk_`, `re_`, `service_role`) in HTML, CSS, JS, or Git history.
2. [ ] All secrets stored strictly in encrypted server environment variables (e.g., Cloudflare Worker Secrets).
3. [ ] Local spreadsheet tools process files 100% inside browser RAM (zero server transmission).
4. [ ] All user-supplied / CSV text renders strictly via `.textContent` (zero raw `innerHTML`).
5. [ ] Exported CSV cells neutralize leading `=`, `+`, `-`, `@` formula injection characters.
6. [ ] All numeric and form inputs enforce strict min/max/length bounds and handle `NaN`/empty states.
7. [ ] Server proxies restrict CORS `Origin` strictly to your live domain (never `*` on paid APIs).
8. [ ] Server proxies independently re-validate submitted payloads.
9. [ ] Database tables (if any) enforce Row Level Security (RLS) on SELECT/INSERT/UPDATE/DELETE.
10. [ ] Two-Account Incognito IDOR Boundary Test passed (Account B cannot view Account A's records).
11. [ ] Live site served strictly over HTTPS (automatic on Cloudflare Pages & GitHub Pages).
12. [ ] Security response headers configured (`_headers`: `X-Content-Type-Options: nosniff`, `Referrer-Policy`).
13. [ ] Fresh-Session Adversarial Pentest Prompt executed and all Critical/High issues closed.
14. [ ] Zero real customer PII inside sample fixtures or screenshots.
15. [ ] Clean rollback checkpoint archived before publishing.

Interactive live scorer: https://ksudev-tools.pages.dev/tools/security-checker/
