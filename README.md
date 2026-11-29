# IRS Form 1099-DA & Form 8949 (Boxes G–L) Reconciliation Checklist (2025–2026)

A concise, developer-maintained open reference checklist for reconciling **IRS Form 1099-DA** statements when **Box 1g (Cost Basis)** is left blank and **Box 9 (Noncovered Security)** is checked.

- **Free 1099-DA CSV Health Checker (100% browser-local, zero-upload, zero-SSN):** [fix1099da.usesheetforge.com/tools/1099-da-checker](https://fix1099da.usesheetforge.com/tools/1099-da-checker)
- **16 Exchange & Wallet Cost-Basis Export Guides:** [fix1099da.usesheetforge.com/exchanges](https://fix1099da.usesheetforge.com/exchanges) · **8 IRS Box Guides:** [fix1099da.usesheetforge.com/form-fields](https://fix1099da.usesheetforge.com/form-fields)
- **Free 15-Second Overpayment Calculator (no login):** [fix1099da.usesheetforge.com/calculator](https://fix1099da.usesheetforge.com/calculator)
- **Zero-SSN Browser Redaction & Form 8949 Workbench:** [fix1099da.usesheetforge.com/workbench](https://fix1099da.usesheetforge.com/workbench)
- **Broker & Tax Software Guides (Coinbase, Robinhood, Kraken, PayPal, Cash App, Gemini, TurboTax, FreeTaxUSA, H&R Block):** [fix1099da.usesheetforge.com/guides](https://fix1099da.usesheetforge.com/guides)

---

## 1. Quick Reference: Form 8949 Digital Asset Checkboxes

| Holding Period | 1099-DA Issued & Basis Reported to IRS | 1099-DA Issued (Box 9 — Basis NOT Reported) | Not Reported on Form 1099-DA |
| :--- | :--- | :--- | :--- |
| **Short-Term** (held ≤ 1 calendar year) | **Box G** | **Box H** | **Box I** |
| **Long-Term** (held > 1 calendar year) | **Box J** | **Box K** | **Box L** |

## 2. Five Rules to Prevent IRS CP2000 Mismatches

1. **Match Box 1f Gross Proceeds to $0.00:** Never net gains inside column (d). Your combined Form 8949 proceeds across Boxes G + H + J + K must match your broker's Form 1099-DA Box 1f total to the exact cent.
2. **Do Not File Blank Box 1g at $0 Cost Basis:** Leaving column (e) empty taxes 100% of your proceeds as capital gain—especially painful for transferred-in BTC/ETH or USDC/USDT/PYUSD stablecoins.
3. **Follow Per-Account FIFO (IRS Rev. Proc. 2024-28):** Match disposals against lots held inside the specific broker account rather than universal cross-wallet pooling unless you documented an eligible allocation.
4. **Watch Box 11a / 11b (Qualifying Stablecoins):** Brokers may elect optional aggregate reporting for qualifying stablecoins ≤ $10,000. Do not split or double-count aggregate stablecoin lines.
5. **Protect Your SSN:** Never upload raw unredacted 1099-DA PDFs to untrusted tools. Mask SSN/TIN, legal name, address, and account numbers locally inside your browser first.

## Broker-Specific Guides

- [Coinbase 1099-DA Missing Cost Basis](https://fix1099da.usesheetforge.com/guides/coinbase-1099-da-missing-cost-basis)
- [Robinhood 1099-DA Blank Cost Basis in TurboTax](https://fix1099da.usesheetforge.com/guides/robinhood-1099-da-blank-cost-basis-turbotax)
- [Kraken 1099-DA Box 9: Form 8949 Box H vs K](https://fix1099da.usesheetforge.com/guides/kraken-1099-da-box-9-form-8949-box-h-vs-k)
- [PayPal Crypto 1099-DA Missing Basis](https://fix1099da.usesheetforge.com/guides/paypal-1099-da-missing-cost-basis)
- [Cash App Bitcoin 1099-DA Cost Basis](https://fix1099da.usesheetforge.com/guides/cash-app-1099-da-bitcoin-cost-basis)
- [Ledger & MetaMask Transfers on Form 1099-DA](https://fix1099da.usesheetforge.com/guides/ledger-metamask-self-custody-transfer-1099-da)

> *Disclaimer: Informational checklist only — not legal or tax advice. Consult a qualified CPA or enrolled agent for complex tax situations.*
