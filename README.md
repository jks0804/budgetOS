# budgetOS

**A single-file, no-backend personal-finance "operating system."** budgetOS is a
client-side **Drop-Bucket budget calculator** that does real-time zero-based
budgeting *and* projects debt payoff — presented as a small in-browser desktop of
draggable windows. Open `index.html` in any browser; there's no server, build
step, or account, and all state lives in `localStorage`.

Under the hood it fuses two engines (the full math is in
[`whitepaper.html`](whitepaper.html)):

1. a **Weighted Hierarchical Distribution** engine for zero-based budgeting, and
2. **DebtFree Pro (DFP)** — a discrete-event simulator for debt amortization.

## Concepts

- **Buckets & items** — money is organized into buckets (expense, debt, or
  savings), each holding line items. Buckets and items carry a **priority weight
  (0–10)**.
- **Income streams** — one or more income sources; everything allocates from
  their combined total.
- **Locked vs. flow** — items marked *locked* (fixed bills) are funded first.
  Whatever remains — the **Free Flow** — is what budgetOS distributes.
- **Zero-based distribution** — Free Flow cascades to **active buckets by
  weight**, then is subdivided to **items by weight**; the leftover
  cent-accurate remainder (the *spillover*) drops entirely into a savings item,
  so every dollar is assigned. (This is the whitepaper's *Master Distribution
  Equation*.)

## Debt payoff (DebtFree Pro)

- **Strategies** — Avalanche (highest APR first), Snowball (lowest balance
  first), and Even split, with epsilon-tolerant tie handling.
- **Simulation** — a monthly discrete-event loop (up to 600 months / 50 years)
  accrues interest, pays minimums, then rolls the remaining budget onto the
  target debt(s); freed minimums cascade forward as debts clear.
- **Fix-Date solving** — ask for a target payoff month and a **binary search**
  (25 simulations per input change) finds the budget that hits it.
- **Aggressive mode** — locks a debt's minimum payment as a floor *and* adds its
  weighted share of Free Flow on top, to pay down faster.
- **Dual simulation** — every update runs two scenarios in parallel: a
  **Standard baseline** (bank minimums only, dashed lines) vs. an **Aggressive
  trajectory** (your full flow, solid lines), so the time/interest "delta" is
  visible at a glance — across velocity, balance, and month-by-month data-table
  views.
- **Payoff plans** — commit a simulated plan and it locks the amounts, tracks
  month-by-month progress, and can be stopped to restore the original state.

## The interface

A macOS-style desktop, entirely client-side:

- Floating, **draggable & resizable windows** per bucket; a **dock**; and a top
  bar with live **Income / Fixed / Flow / Saved** metrics and a clock.
- Light/dark **theme toggle**.
- An **Analytics** window with allocation and debt-projection charts.
- **localStorage** persistence, plus **JSON/CSV export** (timestamped) and
  import for backup/portability.
- Self-contained: a custom lightweight chart engine and confetti/particle
  effects, inline SVG icons — no backend, minimal CDN reliance.

## Files

- `index.html` — the entire application (single file).
- `whitepaper.html` — the technical whitepaper: the Master Distribution
  Equation, the DFP simulation loop and binary-search solver, and the
  dual-simulation rendering model. *(Its earlier revision is preserved in git
  history rather than as a separate file.)*

## Running it

Open `index.html` in a browser — that's all. No install, build, or server.

## Branches & history

Single branch — **`main`**, which carries the reconstructed version history with
the project's original three hand-made commits merged into its ancestry.

This project predates full git use; each iteration was saved as a separate file
(`v1.html` … `v64.html`). `main` replays them as the evolution of `index.html`
(v52 was never saved, v60 was identical to v59, and `final.html` == v64), ending
at the production build, with the companion whitepaper's revisions interleaved at
their real dates. Commit dates reflect the source files' real mtimes — trust the
order; the branding churned through FLOWOS / BucketOS / BudgetOS before settling
on **budgetOS**.

## License

GPLv3 — see [LICENSE](LICENSE). budgetOS is the brainchild of Jon Stroh.
