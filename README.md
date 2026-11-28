# Home Readiness Check

A single-page tool that scores home-buying readiness from three inputs:

- **Debt-to-income (DTI):** housing cost plus other debts as a share of gross income. Green at 36% or less, yellow up to 43%, red above.
- **Credit score:** green at 670+, yellow at 620-669, red below 620.
- **Savings progress:** a jar that fills toward down payment + closing costs + a cash reserve.

The overall verdict follows the weakest of the three. All math runs in the browser; no data is sent or stored.

## Assumptions to adjust

Thresholds, the 0.7% PMI estimate (used under 20% down), and default inputs are in the `<script>` block of `index.html`.

Estimates only, not financial advice.
