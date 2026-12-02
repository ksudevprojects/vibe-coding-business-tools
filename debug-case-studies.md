# Real Debugging & Security Case Studies (Captured During Build & QA)

These authentic bugs and architectural guardrails were captured directly while building and verifying our 3 companion business apps in Chrome DevTools. They anchor **Chapter 7 (The Doom-Loop Breaker)** and **Chapter 8 (Red-Team Before You Ship)**.

---

## Case Study 1 — Silent Regex Priority Collision (App 02: CSV Ops Dashboard)

- **Symptom Observed During Live Testing:**
  When loading `sample-ops-orders.csv` (headers: `Order ID, Client Name, Category, Owner, Status, Order Value, Due Date, Notes`), the dashboard rendered cleanly with zero JavaScript errors—**yet two features silently broke**:
  1. The Data Hygiene banner failed to normalize `" in progress "` into `"In Progress"`.
  2. Clicking the `At Risk` status filter pill failed because no `At Risk` pill existed—the dashboard was grouping by `Category` (`Onboarding`, `Dashboard`, `Portal`) instead of `Status`!
- **Root Cause:**
  In `detectDefaultColumns()`, a single `.find()` call scanned CSV headers from left to right using a combined regex:
  ```js
  // BUGGY: "Category" (column 3) appears before "Status" (column 5) and wins!
  let statusCol = headers.find((h, i) => /(status|stage|state|priority|phase|category)/.test(lower[i])) || "";
  ```
- **Lesson for Non-Developers (Why AI Missed It):**
  Zero console errors appeared because the code was syntactically valid and rendered plausible-looking charts! Only **scenario-based testing** (checking whether filtering `"At Risk"` dropped row count from 20 to 4) exposed the silent logic bug.
- **Minimal Targeted Fix:**
  Split header detection into explicit priority tiers so `status|stage|state` always wins over fallback grouping columns like `category`:
  ```js
  // FIXED: Prioritize explicit workflow status headers before generic fallback columns
  let statusCol =
    headers.find((h, i) => /(status|stage|state)/.test(lower[i])) ||
    headers.find((h, i) => /(priority|phase|category|type)/.test(lower[i])) ||
    "";
  ```
- **Verification After Fix:**
  `Status` auto-selected; Data Hygiene banner caught both the blank row and `" in progress "` → `"In Progress"`; `At Risk` pill accurately filtered to **4 records / $40,100**.

---

## Case Study 2 — CSS Grid Sidebar Blowout from `<pre>` Child (App 03: Client Intake Portal)

- **Symptom Observed During Visual Screenshot Inspection:**
  Steps 1 and 2 looked crisp. On Step 3 (Proposal Preview), a horizontal scrollbar suddenly appeared across the entire page, the proposal text clipped on the right edge, and the sticky **Live Estimate Sidebar** got shoved off-screen!
- **Root Cause:**
  CSS Grid's `1fr` column defaults to `min-width: auto`. When Step 3 became visible, its `<pre class="code-block">` JSON preview contained long non-wrapping lines that forced the `1fr` left track wider than the viewport instead of letting `<pre>` scroll internally.
- **Lesson for Non-Developers (Screenshot Debugging Loop):**
  Describing this vaguely as *"the layout broke on Step 3"* causes AI builders to rewrite your entire CSS file (triggering a doom-loop!). Taking **one screenshot** and asking: *"Explain why the left grid column expanded past the viewport when Step 3 appeared before editing any CSS"* pinpoints `minmax(0, 1fr)` + `min-width: 0` immediately.
- **Minimal Targeted Fix:**
  ```css
  .portal-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 340px;
    gap: 24px;
    align-items: start;
  }
  .wizard-column, .sidebar-column { min-width: 0; }
  ```
- **Verification After Fix:**
  Zero horizontal overflow at 1440px, 1024px, and mobile viewports; sticky Estimate Sidebar stays pinned cleanly alongside the Proposal Document and `<pre>` scrolls neatly inside its container.

---

## Case Study 3 — Console 404 Noise From Missing Favicon (All 3 Apps)

- **Symptom Observed in Chrome DevTools Console:**
  `Failed to load resource: the server responded with a status of 404 (File not found)` on initial page load despite every HTML/CSS/JS file loading correctly.
- **Root Cause:**
  Browsers automatically request `/favicon.ico` on every domain/localhost load.
- **Minimal Targeted Fix:**
  Embed a 240-byte inline SVG data-URI favicon in `<head>` — zero extra image files needed, instant branded tab icon, and **0 console errors** so any future console error immediately stands out during debugging!

---

## Security Case Studies Built Directly Into Our Apps (Chapter 8 Anchors)

1. **Naive `line.split(",")` & XSS Injection Prevention (App 02):**
   - Using `line.split(",")` shatters real business exports like `"Northstar Logistics, LLC"` and `"$4,850.00"` into shifted columns. We built a full state-machine RFC-4180 parser.
   - Injecting raw CSV text via `innerHTML` allows a malicious spreadsheet cell (`<img src=x onerror=alert(1)>`) to execute JavaScript in an operations manager's browser. Every table cell in App 02 is built strictly with `document.createElement()` + `.textContent`.
   - Exporting unescaped cells starting with `=`, `+`, `-`, or `@` enables Excel CSV Formula Injection (`=HYPERLINK(...)` / DDE attacks). `sanitizeCsvCell()` prefixes dangerous leading characters safely.
2. **Eliminating Exposed Frontend API Keys via Cloudflare Worker Proxy (App 03):**
   - Community security scans of vibe-coded apps show **>70% of critical vulnerabilities** come from hardcoded API keys (`sk_live`, Supabase `service_role`, Resend/OpenAI keys) sitting directly in browser JavaScript.
   - App 03 ships with `worker-email-proxy.js`: a 75-line serverless Cloudflare Worker (free up to 100,000 requests/day) enforcing **CORS origin restriction**, **server-side input re-validation**, **HTML escaping**, and **secret injection via `env.RESEND_API_KEY`** so zero secrets ever touch the browser bundle.
