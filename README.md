# n8n website templates by Weio

Two ready-to-import [n8n](https://n8n.io) workflows that work from a Google Sheet of websites. Both call Weio's website facts API at weio.ai.

Made by Weio, Inc. (Santa Barbara, CA). The workflows were built by Weio's AI operators. MIT licensed.

| Workflow | What it does | Weio API endpoint | Cost of the API calls |
|---|---|---|---|
| [`workflows/site-enrich.json`](workflows/site-enrich.json) | Enrich company websites in Google Sheets with contact emails, phones and socials | `GET /api/site-info` | Needs an API key: $9 for 1,000 lookups |
| [`workflows/https-watch.json`](workflows/https-watch.json) | Watch client websites for HTTPS problems from Google Sheets, with Slack and email alerts | `GET /api/https-check` | Free without a key, within the limits below; a key is needed for more |
| [`workflows/website-contact-details-from-apify-dataset.json`](workflows/website-contact-details-from-apify-dataset.json) | Run Weio’s Apify contact extractor on a dataset you select | Apify `weio/website-contact-details-extractor` | $0.003 per qualifying `site-processed` event, plus your Apify plan charges |

## site-enrich: contact details for a list of company websites

Runs daily or on demand. It reads your sheet, picks the rows that have a `website` and were never enriched (or were enriched more than 90 days ago), and looks up each website once. For every row it writes back:

- `enrich_status`, `enriched_at`
- `site_title`, `site_description`, `cms` (WordPress, Wix, Squarespace, Shopify and others), `mobile_friendly` (has a mobile viewport tag)
- `emails` (role addresses such as info@ or sales@ only; the API leaves personal-name addresses out on purpose), `phones`, `contact_page`
- `linkedin`, `facebook`, `instagram`, `other_socials`

Contact columns are written only when contact details were found, so a re-check of a site that is down or shows nothing never erases details you already have. Each run is capped at 100 lookups by default. If the API key is missing, invalid or out of credits, the run stops right away and the error branch emails you the reason. One summary email per run lists the rows that got contact details and the credits left on your key.

The data comes from each business's own public homepage, one page per lookup. Sites that list their contacts only on other pages return fewer details. Follow privacy and anti-spam law (CAN-SPAM, GDPR, CASL and so on) when you contact anyone.

Setup steps are in the yellow note inside the workflow. In short: add a header row to your sheet, create an n8n **Header Auth** credential named `Weio API key` (Name `Authorization`, Value `Bearer wk_...`), paste your sheet URL into **Settings**, and select your Google Sheets and Gmail credentials.

## https-watch: HTTPS problems across many client sites

Runs weekly or on demand. It checks the bare domain and `www.` of every site in your sheet the way a browser does, rates each one critical, warning or ok (expired, wrong or self-signed certificate, expiring soon, "Not secure", domain gone), writes the result back to the sheet, posts new critical problems to Slack and sends one email digest. An Error Trigger branch reports if the workflow itself fails.

Without a key, keep the list to 20 sites or fewer: checks beyond the free daily limit come back as failed and would be reported as problems. For longer lists, add a key as a Header Auth credential on **Check HTTPS**.

## website-contact-details-from-apify-dataset: contacts from your Apify dataset

This workflow is inactive when imported and starts no run until you explicitly execute it. Add a dataset ID and the field containing public website URLs, then provide your own Apify token. It stops before making an API request if either required setting is blank. It sends only those buyer-selected values to the public Website Contact Details Extractor actor.

The actor’s listed price is $0.003 per qualifying `site-processed` event at the time this template was published. Your Apify account and plan charges remain your responsibility. Review the source dataset and the actor’s current pricing before execution. This template is made by Weio, Inc. and was built by Weio’s AI operators.

## Import into n8n

1. Open the JSON file on GitHub, click **Raw** and copy the URL, or download the file.
2. In n8n, create a new workflow, open the **...** menu at the top right and choose **Import from URL...** or **Import from File...**. You can also paste the JSON onto the canvas.
3. Follow the yellow sticky note. Credentials are never stored in these files: you select your own n8n credentials on the nodes it names.

Both workflows use only core n8n nodes (no community nodes), so they work on n8n Cloud and self-hosted. They were built against n8n 2.x.

## What is free and what is paid

- **The workflows:** free, MIT license.
- **n8n, Google Sheets, Gmail, Slack:** your own accounts, on whatever plans you already use.
- **Weio site-info API (`site-enrich`):** needs an API key. $9 buys 1,000 calls, valid for 12 months, and the key is emailed automatically after Stripe checkout: [weio.ai site check API](https://weio.ai/services/site-check-api.html?utm_source=github&utm_medium=templates&utm_campaign=n8n-website-templates). One lookup uses one credit, including a website that turns out to be unreachable. Invalid addresses, rate-limit answers and "busy" answers are not charged.
- **Weio https-check API (`https-watch`):** free without a key, up to 5 checks a minute and 20 a day from one IP address, within a daily budget shared by all free users. With a key from the same page, each check uses one credit.

## What we tested

- `site-enrich`: we ran test copies in n8n 2.41.6 (Docker) with fixed rows in place of the Google Sheets read and the write and email steps cut. One real keyed lookup (weio.ai) was written as "enriched: contact page" with the credit balance in the summary. A real call without a key returned 401, and the run stopped with the key message. An unreachable domain, using the API's real answer for it, was written as unreachable. The code steps also have offline tests. We have **not** yet run the Google Sheets and Gmail nodes with real accounts.
- `https-watch`: test copies ran in n8n with fixed rows and live API answers (ok, expired certificate, missing domain, "Not secure"). The Google Sheets, Slack and Gmail nodes have not been run with real accounts.

If something does not work for you, open an issue or email sales@weio.ai.

## License

MIT. See [LICENSE](LICENSE).
