**[Propwire Scraper](https://apify.com/dz_omar/propwire-scraper?fpr=smcx63)** collects **property leads from Propwire** for any US state, city, county or ZIP code: **owner names and mailing addresses, equity, pre-foreclosure filings, mortgages, tax records and MLS listing agents**. Set your filters, paste a Propwire search link, or look up properties by address or ID — and get Propwire's own data, complete and unchanged.

Perfect for **real estate investors**, **wholesalers**, **direct-mail marketers**, **agents** and **data teams** who need motivated-seller lists without clicking through a map one parcel at a time.

## What does Propwire Scraper do?

- **Search by place and filters** — states, cities, counties and ZIP codes, 26 lead types (pre-foreclosure, absentee owner, high equity, tired landlord, vacant, MLS failed…), property type, value, equity, bedrooms, size, year built, last sale, years owned, properties owned, tax delinquency.
- **Past Propwire's 9,999-per-search limit** — a search with more matches is read in estimated-value bands, highest value first. In testing on Apify, 5,000 search results across all of Texas took about 2 minutes; for very large pulls, split by county or ZIP code and use *only new or changed* to collect just what moves.
- **Full property records** — owner names and type, mailing address, owner portfolio, open loans with balance and rate, mortgage and transfer history, foreclosure filing, tax, parcel and building details, MLS history and listing agent.
- **Only new or changed** — schedule it and get just the properties that are new to your search or have changed since the last run; unchanged ones are not returned or billed.
- **Look up what you already have** — street addresses, parcel numbers (APN), property links and property IDs.
- **Clear answers** — bad input is explained before anything is charged, and an empty run says why in a `NO_RESULTS` record.

### What data can you extract from Propwire?

| Category | Fields |
|---|---|
| Property | address, city, state, ZIP, county, coordinates, parcel number, property type, land use, bedrooms, bathrooms, living and lot size, year built, units, stories |
| Value & equity | estimated value, estimated equity ($ and %), open loans, total loan balance, combined loan-to-value, first loan (lender, amount, balance, rate, payment, type, maturity) |
| Owner | owner names and type, occupied or absentee, out of state, mailing address, years owned |
| Owner portfolio | properties owned, portfolio value, equity and mortgage balance, every property ID the owner holds |
| Foreclosure | filing type and date, auction date and place, lender, borrower, trustee and attorney, case number, original loan, default, judgment and opening bid |
| Sale, tax & listing | last sale date and price, assessed and market value, tax billed and delinquent year, MLS status, list price, days on market, listing agent name, email and phone |
| Lead flags | every Propwire lead type that applies to the property |

Each result has three parts: `search` and `details` are Propwire's own objects, exactly as returned (original keys and nesting, nothing dropped, renamed or corrected), and `_meta` is what this Actor adds — typed, flat fields read from them (owner, mailing address, loans, foreclosure, tax, listing agent…), data-quality notes, and the source and time. Fields a property does not have are `null`, never invented.

### Why use Propwire Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) and **proxy rotation** without managing any infrastructure. A 100-result run costs about **$0.10** on the FREE plan.

## How to scrape Propwire

1. Open Propwire Scraper in Apify Console.
2. Pick a **state**, **city**, **county** or **ZIP code** — or paste a Propwire search link into **Propwire links or property IDs**.
3. Choose **lead types** and any filters (start small: **Maximum results** `25`).
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Propwire?

Pay only for what you get. Prices per event by Apify plan:

| Event | FREE | BRONZE | SILVER | GOLD+ |
|---|---|---|---|---|
| Property | $0.0006 | $0.00052 | $0.00047 | $0.00042 |
| Property full record | $0.0004 | $0.00033 | $0.0003 | $0.00028 |
| Run start (per GB of memory) | $0.002 | $0.002 | $0.0015 | $0.0015 |

- **1,000 properties with full records** cost about **$1.00** on FREE and **$0.70** on GOLD (plus the start fee).
- **1,000 properties without the full record** (search summary only) cost about **$0.60** on FREE and **$0.42** on GOLD.
- With **only new or changed** turned on, unchanged properties are neither returned nor billed.
- Inputs that cannot be run (a bad link, an address that matches nothing) are never charged. Set **Max cost per run** to cap spending; the Actor stops at the cap and delivers only what was charged.
- Test with `maxItems: 10` first.

## Input and output examples

### Input

```json
{
    "states": [
        "FL"
    ],
    "leadTypes": [
        "preforeclosure"
    ],
    "propertyTypes": [
        "commercial",
        "mfh_5_plus"
    ],
    "minValue": 1000000,
    "maxItems": 25
}
```

| Input | What it does |
|---|---|
| `states`, `cities`, `counties`, `zipCodes` | Each place is searched on its own; results are combined and de-duplicated. |
| `leadTypes` + `leadTypeMode` | *All* gives a narrower list (every type must apply); *Any* gives a wider one. |
| `startUrls` | A Propwire search link (everything its search bar can express), a property link or a property ID. |
| `addresses` | Street addresses or parcel numbers; each returns the property's full record. |
| `monitoringMode` | Only properties that are new or changed since your last run. |

### Output

A real result, `_meta` only (`search` and `details` hold Propwire's own objects and are not repeated here):

```json
{
    "_meta": {
        "property_id": "1436109",
        "url": "https://propwire.com/realestate/1261-Nw-59th-St/1436109/property-details",
        "address": "1261 Nw 59th St, Miami, FL, 33142",
        "property_type": "MFR",
        "estimated_value": 1792058,
        "estimated_equity": 0,
        "estimated_equity_percent": null,
        "lead_types": [
            "preforeclosure"
        ],
        "owner_names": [
            "Safer Capital Llc"
        ],
        "owner_types": [
            "COMPANY"
        ],
        "owner_mailing_address": "8200 Nw 41st St, Doral, FL 33166",
        "owner_mailing_differs": true,
        "absentee_owner": false,
        "ownership_years": 18,
        "portfolio_properties_owned": 1,
        "loans_active": 1,
        "loans_total_balance": 1378955.65,
        "combined_ltv_percent": 76.9,
        "first_loan_lender": "BERKADIA COMMERCIAL MORTGAGE LLC",
        "first_loan_rate": 7.03,
        "last_sold_date": "2022-01-07",
        "last_sold_price": 1750000,
        "tax_billed_amount": 36066.02,
        "foreclosure_stage": "LIS PENDENS",
        "foreclosure_recording_date": "2026-10-01",
        "foreclosure_lender": "US Bank Trust Company National Association",
        "mls_status": "ACTIVE",
        "detail_status": "ok",
        "data_notes": [
            "owner_portfolio_details.properties_purchased_last_6_months is a placeholder in the source (\"NEED TO MAP\"), not a value",
            "owner_portfolio_details.properties_purchased_last_12_months is a placeholder in the source (\"NEED TO MAP\"), not a value"
        ],
        "scraped_at": "2026-12-13T12:15:11.883Z",
        "source": "propwire_scraper"
    }
}
```

## Other Actors you might need


<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** | No Result Cap, Full Photos & Zestimates |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Propwire?

The Actor collects publicly available property-record and listing data. Laws and Propwire's terms of use vary by country and use, and owner names and addresses are personal data in some jurisdictions — check your obligations before you contact owners or build a database. This is not legal advice.

### How many properties can one run collect?

In testing on Apify (December 2026), 5,000 search results across all of Texas took about 2 minutes, six Texas counties with 800 each under 2 minutes, and 1,000 properties with full records about 2 minutes (each full record is one more read from Propwire, so records are the slow part). With the default 1-hour run timeout, that is well over 10,000 properties with full records per run; raise the timeout for more. A run stops shortly before its timeout and keeps everything it delivered. Propwire shows at most 9,999 properties per search; when a search has more matches and you ask for more than that, this Actor reads it in estimated-value bands (highest first, or lowest first if you choose). Propwire sometimes stops answering a very large whole-state search: the run then ends "Finished with gaps", nothing is charged for the part it could not read, and running it again or by county gets the rest. For tens of thousands of properties, split by county or ZIP code, and use *only new or changed* on a schedule. If thousands of properties share exactly the same estimated value (for example unvalued land at $0), only the first 9,999 of that value can be read.

### Which Propwire lead types are supported?

The 26 lead types Propwire offers to every account. Categories Propwire keeps for its paid Premium Leads add-on are refused up front with a clear message instead of returning a wrong, unfiltered list.

### What does "only new or changed" count as a change?

A change in lead types, listing status or list price, a new sale, a change of owner type, or an estimated value that moved 10% or more. Monthly re-estimates below 10% never count. Each returned row carries `change_type`, `changed_fields` and `previous_values`.

### Can I paste a search link from Propwire?

Yes. Set your filters on propwire.com and copy the address; every filter in it is applied. Links with lead types Propwire reserves for Premium members are refused.

### Do I need a Propwire account?

No. Everything is collected without a Propwire login, cookies or API key — just tell the Actor what to look for.

### Does it return phone numbers or emails for property owners?

No. Owner contact data from skip tracing is not part of what this Actor collects. You get owner names and types, the **mailing address** and the owner's whole portfolio, which is what direct mail and list-matching need. Listing agents' business phone and email are included on actively listed properties, as the listing publishes them.

### Why did my run return fewer results than I asked for?

The search had fewer matches, a filter removed some, a result was already delivered by another of your areas or links, your max cost per run was reached, the run reached its timeout (it stops shortly before and keeps what it delivered), or Propwire did not answer part of a very large search ("Finished with gaps" — nothing is charged for that part). The run's status line and log say which, and a run with no results writes a `NO_RESULTS` record that explains why.

### What happens to unmatched addresses or invalid input?

They produce a guidance row that says what was wrong. Nothing is charged for input that could not be run.

### What if Propwire changes its data?

`search` and `details` are passed through exactly as Propwire returns them, so new or renamed fields appear under Propwire's own names — nothing silently turns empty. Source values that are placeholders rather than data (Propwire sends the text `NEED TO MAP` in some portfolio fields) are left untouched and listed in `_meta.data_notes`.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

It saves progress and resumes where it left off, without delivering or charging the same result twice.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available property records and listing data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — owner names and mailing addresses are public-record data about property owners; you are responsible for using them lawfully (for example under CCPA, GDPR, TCPA and CAN-SPAM, and your local do-not-mail rules).
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Propwire is implied.

---

*Propwire Scraper — by FlowExtract API. Turn any website into structured data.*
