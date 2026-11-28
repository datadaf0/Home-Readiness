# Home Readiness Check

A single-page tool that scores home-buying readiness from three inputs:

- **Debt-to-income (DTI):** housing cost plus other debts as a share of gross income. Green at 36% or less, yellow up to 43%, red above.
- **Credit score:** green at 670+, yellow at 620-669, red below 620.
- **Savings progress:** a jar that fills toward down payment + closing costs + a cash reserve.

The overall verdict follows the weakest of the three. All math runs in the browser; no data is sent or stored.

## Pages

- `index.html`: starting page with links to each section
- `readiness.html`: readiness check (DTI, credit, savings jar)
- `search.html`: home search list, with each home checked against your budget
- `listings.html`: price range from your budget, search links for Zillow, Redfin, and Realtor.com, and optional live listings from the RentCast API (free plan: 50 requests/month)

### Live listings notes

- Paste your RentCast key into the page; it is saved only in your browser. Never commit a key to the repo.
- If the browser blocks the API call, put a small proxy (for example a Cloudflare Worker) between the page and RentCast and keep the key there.

## Run locally

Open `index.html` in a browser (it links to the other pages).

## Publish with GitHub Pages

1. Create a repo and add `index.html` and `README.md`.
2. Go to **Settings > Pages**, set the source to your main branch (root), and save.
3. Your tool will be live at `https://<your-username>.github.io/<repo-name>/`.

## Assumptions to adjust

Thresholds, the 0.7% PMI estimate (used under 20% down), and default inputs are in the `<script>` block of `index.html`.

Estimates only, not financial advice.
