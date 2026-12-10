# Stripe & Shopify Chargeback Evidence PDF Specification & Sample Dossiers

**Deterministic, bank-compliant single-PDF dispute evidence packets (`<= 2.35 MB` · `<= 18 Pages` · `0 External Hyperlinks` · `Visa CE 3.0` Liability Shift)**

- **Live Zero-Login Workbench:** [https://disputepacket-pdf.onrender.com](https://disputepacket-pdf.onrender.com) (`0%` commission · read-only safe · never auto-submits · 24h auto-shred)
- **Engineering Deep Dive (`Dev.to`):** [Fighting Stripe & Shopify Chargebacks Without Paying 25-30% Fees](https://dev.to/leienks/fighting-stripe-shopify-chargebacks-without-paying-25-30-fees-the-25mb-19-page-and-visa-ce-1ihn)

---

## Visual Preview — Page 1 (`Executive Case Brief`)

Issuing-bank analysts review a typical chargeback response in **60 to 90 seconds**. Instead of uploading 8 loose Retina screenshots or letting a 25%–30% commission bot submit generic AI prose weeks before your deadline, every packet puts a structured **Executive Case Brief** and chronological verification matrix on **Page 1**:

![Executive Case Brief — Visa 10.4 CE 3.0 Qualified Sample](assets/visa_10_4_page1.png)

---

## Downloadable Sample Bank-Compliant PDFs (`samples/`)

All four sample dossiers in [`samples/`](samples/) are compiled deterministically (zero LLM/AI text generation) and verified against gateway upload ceilings:

| Sample PDF | Reason Code & Scenario | Pages | Size | Key Compliance Proof |
| :--- | :--- | :---: | :---: | :--- |
| [`samples/visa_10_4_ce30_qualified.pdf`](samples/visa_10_4_ce30_qualified.pdf) | **Visa `10.4` (Fraudulent / Card-Absent)** | `5` | `0.57 MB` | **Visa CE 3.0 Qualified** (`2` prior undisputed orders `[120, 365]` UTC days prior matching IP/Device + Email/Address) + red-boxed buyer message |
| [`samples/visa_13_1_item_not_received.pdf`](samples/visa_13_1_item_not_received.pdf) | **Visa `13.1` (Merchandise Not Received)** | `5` | `0.57 MB` | Full inline rasterized carrier scan (`0` external links) + delivery timestamp vs. dispute filing delta |
| [`samples/mastercard_4853_not_as_described.pdf`](samples/mastercard_4853_not_as_described.pdf) | **Mastercard `4853` (Cardholder Dispute / Not as Described)** | `5` | `0.57 MB` | Checkout policy acceptance timestamp + highlighted customer correspondence |
| [`samples/subscription_canceled_12img_compressed.pdf`](samples/subscription_canceled_12img_compressed.pdf) | **Recurring Subscription Canceled (12 High-Res Exhibits)** | `8` | `1.08 MB` | Two-pass selective grayscale + vivid RGB red-box/yellow-highlight compression (`3.36 MB` raw compressed to `1.08 MB`, `<= 18 pages`) |

---

## The 4 Hard Card-Network & Gateway Rules Enforced

1. **Single-File Upload Cap (`< 2.50 MB`, enforced at `<= 2.35 MB`)**
   - Stripe and Shopify Payments reject individual evidence files over ~`2.5 MB`. Text-heavy screenshots (support emails, DMs, policy snapshots) are converted to high-contrast grayscale while preserving full-color red bounding boxes (`#DC2626`) and yellow highlight callouts on top.
2. **Mastercard `19-Page` System Ceiling (enforced at `<= 18 Pages`)**
   - Mastercard's dispute gateway rejects evidence packages exceeding `19 pages` (`dispute_evidence_page_limit_exceeded`). Exhibits are packed cleanly into structured audit pages so critical proof is never truncated or buried.
3. **Zero External Hyperlinks (`0` `/URI` PDF Annotations)**
   - Issuing-bank analysts operate behind strict VDI firewalls and do not click external USPS/UPS/FedEx tracking links or cloud-drive URLs. All tracking milestones and policy excerpts are rendered inline inside the PDF.
4. **Visa Compelling Evidence 3.0 (`10.4` Fraud) `[120, 365]` UTC Day Window**
   - Automatically verifies whether `>= 2` prior undisputed, unrefunded paid orders exist within `120` to `365` UTC days before `dispute_created_at`, matching `>= 2` core identifiers including at least one Primary Anchor (`ip_address` or `device_id`).

---

## Free 72-Hour Public Beta Unlock Pass

You can load any of the 4 presets—or drag in your own screenshots, draw red boxes / yellow highlights in the browser Canvas, or pull read-only metadata via a Stripe Restricted Key (`rk_...`, processed strictly in request memory with zero disk persistence)—at:

👉 **[https://disputepacket-pdf.onrender.com](https://disputepacket-pdf.onrender.com)**

During our 72-hour public beta, paste this **50-use beta pass code** into the **Access pass code** box to unlock and download clean watermark-free PDFs for free:

```text
3Wf_jmYHV4JYrkBZT3ty54vDI4EjgvT0XD7XHI3w7rE
```
