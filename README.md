# SwiftBill — free invoice & quote maker for freelancers

**Use it now → https://seohn0228-jpg.github.io/swiftbill/**

Create a polished invoice or quote in under a minute and export a print-ready PDF — right in your browser. No account, no uploads: everything stays on your device.

![SwiftBill screenshot](marketing/swiftbill_screenshot.png)

## Features
- **Invoices and quotes** with payment terms and due dates
- Tax and discount worked out for you, live preview as you type
- **6 currencies**: USD, EUR, GBP, CAD, AUD, JPY
- **US / UK / EU** date and number styles, **A4 or US Letter**
- Got paid? Turn the invoice into a receipt in one click with [SwiftReceipt](https://seohn0228-jpg.github.io/swiftreceipt/)

## Free vs Pro
| | Free | Pro ($9 once) |
|---|---|---|
| PDF exports | 3 a month (same document again is free) | Unlimited, no credit line |
| Templates & colours | Classic | 3 templates + custom accent colours |
| Logo & signature | — | ✓ |
| Saved invoices, duplicate, backup | — | ✓ |

Get Pro: https://swiftbill4.gumroad.com/l/Pro · 7-day full refund

**Need receipts too?** Both Pro apps together — the **Swift Freelancer Kit** — are $14 once, one key unlocks both: https://swiftbill4.gumroad.com/l/kit

## Privacy
There is no server. Invoices, business details and saved invoices live in your browser's local storage. See the [privacy policy](https://seohn0228-jpg.github.io/swiftbill/privacy.html), [terms](https://seohn0228-jpg.github.io/swiftbill/terms.html) and [refund policy](https://seohn0228-jpg.github.io/swiftbill/refund.html).

## Contact
swiftbill26@gmail.com

---
<details><summary>Maintainer notes</summary>

Static site (`index.html` + policy pages), no server. Owner settings are at the top of the script in `index.html`:
`CHECKOUT_URL`, `GUMROAD_PRODUCT_ID`, `BUNDLE_PRODUCT_ID`, `CUSTOMER_CODES`, `CONTACT_EMAIL`, `GOATCOUNTER_CODE`, `MAX_DEVICES`, `FREE_PER_MONTH`.
The contact email also appears in `privacy.html`, `terms.html`, `refund.html`.
Branches: work on `dev`, merge to `main` after checking (GitHub Pages serves `main`).
</details>
