# Runway — Make your money last

A mobile-first, AI-assisted campus budgeting prototype for students. Plan through the next stipend date, establish a protected cash buffer, preview an impulse purchase, and track spending. No login or server-side storage; all data is stored in your own browser.

## Run locally

Open `index.html` in a modern browser, or run `python3 -m http.server 8000` and open <http://localhost:8000>.

## Demo checklist

1. Set starting cash, buffer and top-up date in Edit my budget.
2. Preview ₹150 or enter a custom number to see the adjusted daily allowance and projected remaining cash. Try an amount greater than the available balance to see the warning.
3. Log an expense. Verify that totals and spending list update. Reload to test local storage.
4. Remove a log entry or reset the fictional example if needed.

## Deployment

Standalone static HTML with no dependencies or API keys. Deploy the project directory on Embarko. Keep the live app and test it on a mobile browser.

Made with AI assistance at the entrant's request. The sample data is fictional. This is an educational budgeting calculator, not financial advice.


## Calendar analytics (v2)
- Log expenses and actual incoming money with native date inputs; income adds to cash, expenses subtract. Existing v1 browser records migrate automatically without changing the storage key. Opening cash is not treated as income.
- Day/month/year calendar controls and previous/next navigation, calendar spend markers, income markers, and period transaction history.
- Recorded expense total, incoming total, net cash flow, ranked categories and largest purchases, based on selected civil date ranges.
- Saving suggestions depend on actual records and warn about incomplete data. Lower-risk India-focused savings education links to DICGC and SEBI; no guaranteed returns or individual investment recommendations.
- All data remains in local browser storage. No accounts, bank access, external finance APIs or transmission of transactions.

## Verification
Run `node analytics-test.cjs` for pure date and ledger tests. Browser smoke checks should cover initial sample values, income and expense entry, period switching, reload and removal.
