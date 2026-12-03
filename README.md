# StoreWise — Inventory Management Prototype

**Supporting portfolio project | Browser application**

Explores inventory visibility, stock alerts, point-of-sale workflows, sales trends, product and supplier records, and data-management controls. The interface also exposes PIN, encryption and sync settings; their security and integration functionality have not been independently validated.

## Management case brief
**Situation / task:** Maintain local stock and transaction records and identify replenishment alerts.

**Analysis / solution:** Local inventory workflow, PIN access, sample dashboard and threshold checks.

**Recommendation / illustrative result:** Use low-stock flags as investigation triggers, not proof of inventory accuracy.

**Validation and lessons:** Browser smoke passed previously; encryption, security and integration readiness not certified.

[Continuous improvement history](IMPROVEMENT_LOG.md)

## Review
Open [index.html](index.html) from a local copy alongside the JavaScript and CSS files. The source references Chart.js via a CDN. Check filename case and script loading before deployment.

## Status and limitations
Prototype only; full browser acceptance, security review, accounting accuracy and external storage integration testing are pending. Do not enter real customer, payment, staff or supplier information. No production readiness or AI capability is claimed.

## Featured operations management portfolio
[Explore the curated portfolio](https://github.com/StiliIlist/vendor-scaled-operations-lab-Select-Public./blob/main/PORTFOLIO.md).


## Architecture and operational rules
- [index.html](index.html): interface and script references; [style.css](style.css): visual styling; [app.js](app.js): application logic, stock alerts, transactions, settings and storage/sync routines.
- [Crypto.js](Crypto.js), [Lock](Lock), [Staff](Staff), [Tour.js](Tour.js), [training](training): supplemental source artifacts; their integration and execution are not established. Before the fix, the HTML referenced lowercase `tour.js` while the repository contains `Tour.js`; check on case-sensitive hosts before deployment.

**Source-observed rules:** Low stock is flagged when stock ≤ product minimum; recorded sales subtract item quantity from stock. Example: stock 12, minimum 10, sale 3 → stock 9 and low-stock alert. This is an alert threshold, not an optimized reorder point. The original code used browser localStorage for cloud sync tokens; do not use real credentials or records until reviewed. The stock-threshold percentage in source is not a physical inventory accuracy measure.

### Proposed acceptance tests
Create a fictional SKU; sell within and beyond available stock; verify quantity reconciliation, threshold boundaries, tax/total rounding, duplicate records, refresh persistence, export and reset. Test the file-case issue and inspect console errors. Security and external sync need separate review; no cloud authentication is required for the local demo review.


## Quality update — December 2026
The tour script reference now matches the actual case-sensitive filename. Cloud authorization controls are disabled for the public portfolio demo, OAuth callback no longer imports tokens, legacy token keys are removed on unlock, and token persistence calls were removed. Existing cloud helper code is retained but not advertised as a supported integration. Use fictional local data only; browser execution, cryptography and security have not been independently validated. This is a risk-reduction measure, not a security certification.

## Continuous improvement history
[Improvement log](IMPROVEMENT_LOG.md) — dated changes, scoped QA evidence, unresolved defects and next actions.
