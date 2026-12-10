# Google Ads Transparency Scraper: examples for the Apify Actor

Google Ads Transparency Scraper is an Apify Actor that returns every Google ad a competitor runs, with new-ad alerts. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $1.50 per 1,000 results.** Duplicates and failed searches are free. Apify's free plan ($5 monthly credit) covers about 3,300 results a month.

The Actor runs on Apify: [Google Ads Transparency Scraper on the Apify Store](https://apify.com/redfoxscout/google-ads-transparency-scraper). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`. An example with ready-made input: [new-google-ads-from-competitor-weekly](https://apify.com/redfoxscout/google-ads-transparency-scraper/examples/new-google-ads-from-competitor-weekly).

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| advertiserName | format | firstShown | daysRunning | width | height |
|---|---|---|---|---|---|
| Nike, Inc. | text | 2022-11-30 | 1471 | 348 | 305 |
| Nike Retail BV | image | 2026-12-07 | 3 | 300 | 250 |
| Nike Retail BV | text | 2025-10-24 | 412 |  |  |

## Example input

`examples/input.json`:

```json
{
  "advertisers": [
    "nike.com"
  ],
  "maxItems": 10,
  "includeDetails": true
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~google-ads-transparency-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"advertisers": ["nike.com"], "maxItems": 10, "includeDetails": true}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Guides

- [How to track a competitor's Google ads](docs/how-to-track-a-competitors-google-ads.md): Track the ads a competitor runs on Google, with the format, the dates it was first and last shown and the landing page. A watch returns only ads you have not seen before.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-track-a-competitors-google-ads.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
