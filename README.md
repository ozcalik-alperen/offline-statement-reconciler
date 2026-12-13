# Offline Bank Statement Analyzer — Showcase

A **100% offline** desktop dashboard built for personal use to parse multi-bank statements locally, verify row-by-row balance totals, filter out double-counted internal transfers, and query spending summaries through a local LLM (`localhost`).

### 1. Multi-Bank Balance Check & Transfer Filtering
*(Demonstration below uses 100% synthetic generated statements)*

![Statement Reconciliation Demo](docs/finans_demo.gif)

### 2. Local AI (`localhost` Ollama / LM Studio) Spending Q&A

![Local AI Analysis Demo](docs/finans_local_ai_demo.gif)

---

## Why I Built It

Bank and credit-card statements come in inconsistent formats (`PDF`, `XLSX`, `.xls`, `CSV`) and usually inflate monthly spending totals because inter-account transfers (`FAST/EFT/virman`) and credit-card bill payments get counted twice. Since I did not want to upload personal financial statements to third-party web apps, I designed this local tool around four practical rules:

1. **Exact Kuruş Arithmetic:** Stores and sums amounts as integer `kuruş` rather than floating-point decimals so multi-month totals do not drift.
2. **Automatic Statement Self-Check:** Compares parsed rows against the bank's own printed running balance and period-total lines, marking each uploaded file as `✅ Verified`, `⚠️ Partial`, or `❌ Unverified`.
3. **Double-Counting Prevention:** Detects and separates duplicate uploads, refunds, inter-account transfers, and checking-to-credit-card debt payments so net spending reflects actual purchases.
4. **Strict Local Privacy:** Masks sensitive identifiers (IBAN, ID, card numbers, names) before storage, connects only to `localhost` for optional local AI summaries, and is verified with automated `pytest` tests on synthetic bank data.

---

> *Developed for personal offline use with AI-assisted coding tools; reconciliation rules, privacy logic, and synthetic verification cases designed by me. Visual showcase only — source code is kept private.*
```
