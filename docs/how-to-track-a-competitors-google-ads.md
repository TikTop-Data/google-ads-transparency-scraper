# How to track a competitor's Google ads

Track the ads a competitor runs on Google, with the format, the dates it was first and last shown and the landing page. A watch returns only ads you have not seen before.

## When to use it

Use this guide with [Google Ads Transparency Scraper](https://apify.com/redfoxscout/google-ads-transparency-scraper) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `advertisers`: Website domains (nike.com), advertiser names (Shopify Inc.) or advertiser IDs (AR...), one per line.
- `maxItems`: Ads checked per search (the newest by last shown date come first). For advertiser rows: rows per search.
- `includeDetails`: Also fetch each ad's A/B variations, the countries it ran in, its size, the YouTube link of video ads and the text of Search text ads. One or two extra requests per ad, so runs are slower.

## Steps

1. Put the competitor website, for example `nike.com`, in `advertisers`.
2. Set `onlyNewAds` to true and give the watch a `monitorName`, for example `Nike weekly`.
3. Run the Actor once. The first run returns the ads it finds and remembers them under that name.
4. Schedule the Actor weekly in the Apify Console with the same input. Later runs return only new ads.
5. Set `region` to see only the ads shown in one country.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| advertiserName | format | firstShown | lastShown | daysRunning | landingDomain | adUrl |
|---|---|---|---|---|---|---|
| Nike, Inc. | text | 2022-11-30 | 2026-12-09 | 1471 | nike.com | https://adstransparency.google.com/advertiser/AR16735076323… |
| Nike Retail BV | image | 2026-12-07 | 2026-12-09 | 3 | nike.com | https://adstransparency.google.com/advertiser/AR18378488041… |
| Nike Retail BV | text | 2025-10-24 | 2026-12-09 | 412 | nike.com | https://adstransparency.google.com/advertiser/AR18378488041… |

**Price: $1.50 per 1,000 results.** Duplicates and failed searches are free. Apify's free plan ($5 monthly credit) covers about 3,300 results a month.

Actor: [Google Ads Transparency Scraper on the Apify Store](https://apify.com/redfoxscout/google-ads-transparency-scraper). Back to the [repository README](../README.md).
