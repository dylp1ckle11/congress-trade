# Politician Trade Tracker

A dark, terminal-style tracker for stock trades disclosed by members of Congress. It starts with Nancy Pelosi's recent disclosures and lets you add more people.

- **Candlestick timeline**: each candle is one trade (green = buy, red = sell; taller = bigger), with 3/6/12-trade moving averages.
- **Trade ledger**: filter buys/sells, search by ticker.
- **Add people**: enter trades by hand. Saved in your own browser.

Data: snapshot of public disclosures from InsiderFinance, captured Dec 3, 2026. Members have up to 45 days to report, and amounts are estimates from disclosed ranges. Not investment advice.

To add someone for every visitor, edit the `PEOPLE` list (`BASE`) near the top of the script in `index.html`.
