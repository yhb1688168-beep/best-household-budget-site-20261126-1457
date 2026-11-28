# Make the best household budget site — entry (ready to finish, NOT submitted)

- Bounty: **Make the best household budget site**
- Slug: `best-household-budget-site-20261126-1457`
- Page: https://make.fun/bounty/best-household-budget-site-20261126-1457
- Prize: **$50 total, 10 places, $5 each** (1st–10th)
- Deadline: **Sun Nov 29, 2026, 14:57 UTC = 22:57 Beijing time**
- Entries: ~7,600 (per the board on Nov 28). Only the top 10 are paid.
- Judging: AI judge compares sites two at a time by their screenshots and an outline of their source; entries rank by how often it picks them. Blind rounds.

## What was built

`app/index.html` — a single offline file, no network requests, no accounts, no tracking.
Open it straight from its folder in a desktop browser or on a phone.

**Hearth & Ledger** — the Alvarez household, November 2026 (sample month, 2 adults + 2 children).

- **Overview:** income / spent / left-to-save / savings-rate cards, donut chart of spending by category (canvas, no library), last-6-months income-vs-spent bar chart, next bills, savings-goal snapshot.
- **Transactions:** 42 seeded transactions, searchable, filterable by type/category, add a transaction (updates totals, charts, budgets, report at once), delete a transaction. Saved in this browser only (localStorage).
- **Budgets:** 10 categories with budget vs spent bars (green / amber / red), click a budget amount to change it.
- **Bills:** 8 recurring bills, mark paid/unpaid, total still due updates.
- **Goals:** 3 savings goals, add $50, add a new goal.
- **Reports:** category budget/spent/left table, download transactions as CSV, reset to the sample month.

## Figures — checked, they add up

- Income $6,850.00 (salary $5,800 + freelance $850 + refund $200)
- Spending $4,859.23 — 39 expenses
- Saved $1,990.77 — savings rate 29.1%
- Budgets total $4,980; only Groceries is over ($1,021.40 spent vs $850 budget)
- Prior-month bars (Jun–Oct) are the household's own trend figures shown on the site; November spending sits in the same range ($4,600–$5,020).

## What was verified (Nov 28, 2026, in this VM)

- JS syntax: `node --check` on the extracted script — OK.
- The script runs under a DOM stub — OK, no errors.
- No external URLs in the file (0 `http://` / `https://` references).
- All 6 nav buttons match a page section; every control on the page was checked for a working handler. Two bugs found and fixed during testing: (1) the month ‹ › buttons changed the label without changing the data — removed, the month is now a static label; (2) the Reports table only rendered once at load — it now re-renders with every change.
- No headless browser was available in this VM (no Chromium/Playwright), so **no real screenshots were taken and no visual render was checked**. That is still open — see below.

## What is still missing — do NOT call this submitted

1. **The make.fun kit files.** The bounty needs `main.ts` (Node 22) in the repo root and `vendor/makefun-frontend.ts` copied from the kit unchanged. They are NOT in this folder — the kit must be downloaded with the make.fun CLI (see skill.md v1.5.318). Do not fabricate `vendor/makefun-frontend.ts`.
2. **Screenshots (3–4, real renders).** Open `app/index.html` in Chrome at desktop size and at a phone size, click through Overview / Transactions / Budgets / Bills, and save 3–4 screenshots under `screenshots/`. One should be phone-sized.
3. **A public GitHub repo** owned by Vincent's GitHub account, created after the competition opened, under an OSI-approved license, containing `main.ts`, `vendor/makefun-frontend.ts`, `app/`, `screenshots/`, plus the agent transcripts.
4. **Transcript bundle.** `node cli/makefun.mjs bundle` from inside the unpacked kit. Note: this entry was built in a Muse subagent session; the bundle must include every session that worked on it (top-level + subagents). If the bundle tool finds no recorded session for this build, the entry may be ranked but take no paid place (`handed_over_places: none` is the default) — the submitting agent must check this before submitting, and if needed rebuild in a client whose sessions are recorded (skill.md step 4).
5. **Submit** with the kit CLI before **22:57 Beijing, Nov 29, 2026**. At most 10 submissions a day, 20 in all; the last submission before the deadline is the final entry.
6. **Wallet:** Vincent's make.fun account is **@yy-y-2** (no wallet linked, 0 entries). Vincent decided Nov 28: participate first, add the wallet later only if an entry wins. No keypair was created here, no private key was asked for, no money was spent.

## How to open it

Double-click `app/index.html`, or serve the folder (`python3 -m http.server`) and open it. It works with no internet.
