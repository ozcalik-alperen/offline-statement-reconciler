# Offline Bank Statement Analyzer — Showcase

A **100% offline** multi-bank statement parser, mathematical balance-chain reconciler, double-counting filter, and loopback-locked local-LLM (`localhost`) analytics workspace (**Python**, **Streamlit**, **SQLite**).

### 1. Multi-Bank Reconciliation & Double-Counting Protection
*(Demonstration below uses 100% synthetic generated statements)*

![Statement Reconciliation Demo](docs/finans_demo.gif)

### 2. Privacy-Locked Local AI (`localhost` Ollama / LM Studio) Analysis

![Local AI Analysis Demo](docs/finans_local_ai_demo.gif)

---

## Problem & Engineering Design

Checking-account and credit-card statements arrive in inconsistent formats (`PDF`, `XLSX`, HTML-disguised `.xls`, `;`-delimited Windows-1254 `CSV`) and routinely inflate total spending due to inter-account transfers and credit-card bill payments. Rather than uploading financial records to cloud aggregators, this system processes everything locally and verifies its own parsing accuracy:

1. **Integer-Cent (`Kuruş`) Exact Accounting:** All monetary arithmetic runs in 64-bit integer `kuruş` (`12.50 TL → 1250`), preventing floating-point rounding drift across multi-month archives.
2. **Self-Auditing Mathematical Reconciliation:**
   * **Checking Balance Chain:** Verifies `balance[i] - balance[i-1] == amount[i]` on every row (including pairwise overdraft / KMH transitions).
   * **Credit-Card Statement Calibration:** Calibrates variable-column PDF tables against the statement's printed `TOPLAM` and `Period Debt` anchors, assigning a verification badge (`✅ Verified`, `⚠️ Partial`, `❌ Unverified`) to every imported file.
3. **5-Stage Double-Counting Filter:** Resolves cross-file duplicates, card refunds, inter-bank transfers (`virman/FAST/EFT`), intra-household transfers, and checking-to-credit-card bill payments (excluding a card bill payment *only* when that billing cycle's itemized card statement is loaded).
4. **Two-Layer PII Scrubbing:** Irreversibly strips IBANs, modulo-10/11 checksum-verified Turkish National IDs (TCKN), card numbers, phones, and emails *before* rows touch SQLite, while masking household member names (`[AİLE_ÜYESİ]`) at display and report time.
5. **Loopback-Locked Local AI Client:** Connects exclusively to `127.0.0.1` / `localhost` (Ollama / LM Studio) with environment proxies (`trust_env=False`) and HTTP redirects (`allow_redirects=False`) disabled so summaries cannot leak through external proxies.
6. **Automated Verification:** Validated against **289 `pytest` unit and regression tests** built entirely on synthetic multi-bank statement generators.

---

> *This repository is a visual and architectural showcase. Source code is kept private and available for walkthrough upon request.*
