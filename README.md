# ROTO-Q 360 monthly results

A static site for GitHub Pages. There is no build step.

## Publish
1. Push `index.html`, the `reports` folder and the `pdf` folder to a repository.
2. In Settings > Pages, deploy from the `main` branch, root folder.

Anyone with the link can read the site and its JSON files. The page asks search engines not to list it.

## Send a month to the client
Open the month and select **Copy link**, or write the link yourself:

| Link ending | Opens |
|---|---|
| `#2026-11` | November, overview |
| `#2026-11/meta` | November, Meta Ads |
| `#2026-11/creators` | November, Creators |
| `#2026-11/google` | November, Google Ads |
| `#2026-11/email` | November, Email and SMS |
| `#2026` | The full 2026 report |
| `#2026/meta` | 2026, Meta Ads (also `/creators`, `/google` and `/email`) |
| (nothing) | The newest year |

## Add a month
1. Copy `reports/2026-12.json` to `reports/2027-01.json`.
2. Change `month`, the numbers and the text.
3. Add `"2027-01"` to `months` in `reports/index.json`.

The first month of a new year adds that year to the month picker and the home page by itself.

## Creators
`creators.list` in a month file holds the numbers from that month's Creators Report sheet. Each creator has `name`, `spend`, `revenue`, `orders`, `ads`, `views`, `reach`, `clicks` and `posts`. Rankings, best posts, the three notes and the year totals are worked out from it. To write your own text, add `title`, `notes` or `next` next to `list`.

Use one spelling per creator, or the same person shows up twice. Add `"kind": "brand"` to ads that don't show a creator.

November and December 2025 have a creators report only. They are listed in `creatorsOnly` in `index.json`.

## The year report
Totals, quarters and charts add up by themselves from the months. The written parts are in `reports/2026.json`: the story of the year, best sellers, customers, states, holiday season, campaigns, lessons and priorities. Remove any part and its section disappears.

For a new year, copy it to `reports/2027.json` and add `"2027"` to `years` in `reports/index.json`. Until then, the 2027 page shows only what it can add up.

## PDF files
The **PDF** button gives the client the ready-made file in `pdf`, such as `pdf/2026-11.pdf`. `pdfs` in `reports/index.json` lists the months that have one.

A month that isn't on that list still works: the button opens the browser's print window, where you choose **Save as PDF**. To make a ready file for a new month, save that PDF as `pdf/2027-01.pdf` and add `"2027-01"` to `pdfs`. Turn on background graphics if your browser asks.

If you change a month's numbers, replace its PDF too, because the file doesn't update by itself. Do the same for the year file, `pdf/2026.pdf`.

## What to type
Write for an owner who doesn't know ad terms. Say "every $1 brought in $5" instead of "5x ROAS". Plain language for the numbers, and the Better or Worse labels, are added automatically.

- **Top:** `headline` and `summary`.
- **`store`:** sales, orders, visits, the same month last year, sales for each day, and the best-selling products.
- **`meta` and `google`:** spend, revenue, orders, ctr, and cpm (Meta) or cpc (Google), plus `title`, `notes` and an optional `next`.
- **`email`:** email and SMS revenue, automated (`flowRevenue`) and `campaignRevenue`, orders, emails received, rates, Klaviyo spend, plus `title`, `notes` and `messages`.
- **`event`** (optional): a sale inside the month, such as BFCM. See `2026-11.json`.

Any email number you leave out is hidden. ROAS, averages, changes, colors and charts are calculated.

Product photos load from the Shopify store. Their links are in `productImages` in `index.json`.

Opened from disk, `index.html` shows a built-in copy of 2026. Online, it reads the `reports` folder.
