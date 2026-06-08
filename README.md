# budgetOS

A single-file, no-backend **Drop-Bucket budgeting calculator** (the "Bucket
Calculator"). You set your income and expenses; it distributes available cash
across prioritized spending/saving **buckets** and models debt payoff.

The app runs as a small in-browser "desktop": floating, draggable windows per
bucket, a dock, and a top-bar with live Income / Fixed / Flow / Saved metrics.
Over its life it grew from a simple allocator into a debt-payoff workbench:

- **Flow distribution** — separates locked bills from distributable "flow" and
  splits the remainder across buckets by weight; savings capture the spillover.
- **Debt payoff** — Avalanche / Snowball / Even / Aggressive strategies, a
  "DebtFree Pro" simulator (velocity, balance, and amortization-table views),
  and payoff *plans* that lock amounts and track month-by-month progress.
- **Analytics** — allocation and debt-projection charts (a custom lightweight
  chart engine, later Chart.js).

State persists to `localStorage`; data exports to timestamped JSON/CSV.

## Files

- `index.html` — the calculator.
- `whitepaper.html` — the technical whitepaper: the Weighted Hierarchical
  Distribution "Master Equation", the DFP simulation engine, and the
  dual-simulation (Standard vs Aggressive) model. Its earlier revision is
  preserved in git history rather than as a separate file.

## Branches

Single branch — **`main`**. It carries the reconstructed version history, with
the project's original three hand-made commits merged into its ancestry.

## Reconstructed history

This predates full git use; the author saved each iteration as a separate file
(`v1.html` … `v64.html`). `main` replays them as the evolution of `index.html`
(v52 was never saved; v60 was identical to v59; `final.html` == v64), ending at
the production build (`prod/index.html`). The companion whitepaper's revisions
are interleaved at their real dates (its earlier revision lives in history).
Commit dates reflect the source files' real
mtimes — trust the order; the branding churned through FLOWOS / BucketOS /
BudgetOS before settling on **budgetOS**.

## License

GPLv3. See [LICENSE](LICENSE).
