# Runway — Make your money last

A mobile-first, AI-assisted campus budgeting prototype for students. Plan through the next stipend date, establish a protected cash buffer, preview an impulse purchase, and track spending. No login or server-side storage; all data is stored in your own browser.

**Deployed prototype:** https://runway-student-budget.embarko.app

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

