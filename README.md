# John Ramsay Insurance Agency LLC Reporting Site

Static client reporting site for John Ramsay Insurance Agency LLC (GOAL account #433), deployed on Vercel.

## Structure

- `index.html`: hub in the current front page layout (headline, new since the last review, three things to know, what happens next), with Campaign Reports and Website & Research sections
- Campaign Reports, year to date (Jan 1 through Nov 20, 2026, with all-time context since Apr 15, 2025):
  - `John-Ramsay-Campaign-Overview-YTD-11-20-26.html`: all campaigns, Marketplace included
  - `John-Ramsay-Auto-Campaign-Performance-YTD-11-20-26.html`: Auto (New) and Auto together, opening with Analytics Breakdowns and Quote and Bind Mix
  - `John-Ramsay-Home-Campaign-Performance-YTD-11-20-26.html`: Home, opening with Analytics Breakdowns and Quote and Bind Mix
  - `John-Ramsay-Analytics-Breakdowns-11-20-26.csv` and `John-Ramsay-Quote-Bind-Mix-11-20-26.csv`: every GOAL Analytics row behind those two sections (quote funnels only; the Marketplace is not in GOAL Analytics)
  - `John-Ramsay-Monthly-Sales-by-Source-11-20-26.html`: monthly sales by source and ad channel, with the ad channels that have the fewest quotes and binds
  - `John-Ramsay-Source-ZIP-Sales-11-20-26.html` and `John-Ramsay-ZIP-Sales-11-20-26.csv`: sales by source, ad channel, county and ZIP
  - `John-Ramsay-Inbound-Call-Review-11-20-26.html`: inbound call review, Aug 22 to Nov 20, 2026 (the last 90 days)
  - `John-Ramsay-Most-Valuable-Prospect-11-20-26.html`: for Auto and Home, the attribute values with the most bound policies, lowest CPA marked
  - `John-Ramsay-Update-Since-Nov-20-12-29-26.html`: update since the Nov 20 review, from the Dec 16 export, the Dec 29 lead list and GOAL through Dec 28, 2026, the last full day (new leads, year to date updated, results by producer, what we changed, inbound calls since Nov 20)
  - `John-Ramsay-Performance-by-Window-12-29-26.html`: performance metrics by reporting window (30, 60, 90 and 120 days and annual, all ending Dec 28, 2026): leads, spend, quote rate, bind rate, quote to bind, contact rate (30, 60, 90 and 120 day views only), items, CPA, cost per item and cost per quote, for all campaigns and by campaign. Leads and spend are GOAL's counts for the window; quotes, sales and items are counted on leads that arrived inside the window. The hub carries the same toggle on its performance panel. The choice is remembered in localStorage key `goal-window`, and `?w=30`, `?w=60`, `?w=90`, `?w=120` or `?w=year` sets it. The other reports are not windowed and stay year to date through Nov 20.
- Website & Research (Oct 14, 2026):
  - `John-Ramsay-SEO-Audit-10-14-26.html`: agency web page and local listings audit
  - `John-Ramsay-WA-*`: Washington demographic and wildfire/earthquake research, plus the ZIP CSV
- `vercel.json`: clean URLs, security headers, `noindex`, and redirects from the 11-04-26 and 11-18-26 report URLs to the 11-20-26 ones, and from the 12-16-26 update and window URLs to the 12-29-26 ones

No build step. Push to `main` and Vercel redeploys.
