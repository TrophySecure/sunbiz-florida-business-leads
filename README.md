[Sunbiz Florida Business Leads](https://apify.com/pink_comic/sunbiz-florida-business-leads?fpr=data)

# Florida Business Leads - Sunbiz Daily Entity Filings

Get verified Florida business leads with officer names, EINs, registered agents, and addresses. Download every LLC, corporation, and partnership filed in Florida for any date or date range from the official Sunbiz feed. Target newly formed entities for B2B outreach, insurance sales, legal services, and compliance. Results in minutes, not days.

No browser automation. No proxies. Downloads directly from the official Sunbiz SFTP bulk data server.

---

## What You Get

Each result is one business entity filing. A typical business day in Florida produces hundreds to several thousand new filings.

| Field | Type | Description |
| --- | --- | --- |
| `documentNumber` | string | FL Division of Corporations document/filing number |
| `name` | string | Entity name |
| `status` | string | Entity status (Active, Inactive, etc.) |
| `filingType` | string | Filing type code (DOMLC, FORPRO, DOMNP, FORLC, etc.) |
| `fileDate` | string | Original filing date |
| `feiNumber` | string | Federal Employer ID (EIN) |
| `stateCountry` | string | State or country of incorporation |
| `principalAddress` | object | Principal business address |
| `mailingAddress` | object | Mailing address |
| `registeredAgentName` | string | Registered agent name |
| `registeredAgentAddress` | object | Registered agent address |
| `officers` | array | Officers, directors, and managers (up to 6 per entity) |
| `annualReports` | array | Annual report years and filing dates |
| `lastTransactionDate` | string | Date of last transaction on record |

---

## Sample Output

```
{
  "documentNumber": "L26000161070",
  "name": "EXAMPLE CONSULTING LLC",
  "status": "Active",
  "filingType": "DOMLC",
  "fileDate": "2026-03-19",
  "feiNumber": "",
  "stateCountry": "FL",
  "principalAddress": {
    "street1": "123 MAIN STREET",
    "city": "ORLANDO",
    "state": "FL",
    "zip": "32801"
  },
  "mailingAddress": {
    "street1": "123 MAIN STREET",
    "city": "ORLANDO",
    "state": "FL",
    "zip": "32801"
  },
  "registeredAgentName": "DOE JANE",
  "registeredAgentAddress": {
    "street1": "123 MAIN STREET",
    "city": "ORLANDO",
    "state": "FL",
    "zip": "32801"
  },
  "officers": [
    {
      "title": "CEO",
      "name": "DOE JANE",
      "address": "123 MAIN STREET",
      "city": "ORLANDO",
      "state": "FL",
      "zip": "32801"
    }
  ]
}
```

---

## Who Uses This

**Business bankers** targeting newly formed LLCs and corps for business checking accounts, credit lines, and merchant services. Download daily filings to find entities registered this week before competitors reach them.

**Insurance agents** selling general liability, E&O, and workers' comp to new businesses. Officer names and principal addresses are ready for outreach the day the entity is filed.

**Accountants and CPAs** prospecting new business clients at tax season. New LLC filings mean new businesses that need bookkeeping, payroll, and tax prep.

**Web agencies and SaaS sales teams** building targeted prospect lists of Florida businesses. Filter by filing type and active status to focus on operating companies.

**Compliance and legal teams** verifying that a counterparty is an active, properly registered Florida entity before executing contracts, extending credit, or onboarding a vendor.

---

## How to Use

### Step 1: Configure your date range

Daily filing files are available for Florida business days (Monday–Friday, excluding state holidays). The Sunbiz SFTP feed is updated each business day.

**Download filings for a single day:**

```
{
  "startDate": "2026-03-14"
}
```

**Download filings for a date range:**

```
{
  "startDate": "2026-03-10",
  "endDate": "2026-03-14"
}
```

**Filter to active domestic LLCs only:**

```
{
  "startDate": "2026-03-14",
  "filingTypes": ["DOMLC"],
  "activeOnly": true
}
```

### Input reference

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | Yes | First date to download filings for (YYYY-MM-DD). |
| `endDate` | string | No | Last date to download filings for (YYYY-MM-DD). Defaults to `startDate` if empty. |
| `filingTypes` | string[] | No | Filter to specific filing type codes. Leave empty for all types. |
| `activeOnly` | boolean | No | When true, only returns entities with Active status. Default: false. |

### Common filing type codes

| Code | Description |
| --- | --- |
| `DOMLC` | Domestic Limited Liability Company |
| `FORLC` | Foreign Limited Liability Company |
| `DOMPRO` | Domestic Profit Corporation |
| `FORPRO` | Foreign Profit Corporation |
| `DOMNP` | Domestic Non-Profit Corporation |
| `FORNP` | Foreign Non-Profit Corporation |
| `DOMLP` | Domestic Limited Partnership |

Leave `filingTypes` empty to receive all entity types.

---

## Cost Estimate

Pricing is $0.002 per result.

| Run size | Estimated cost |
| --- | --- |
| 100 results | ~$0.20 |
| 500 results | ~$1.00 |
| 1,000 results | ~$2.00 |
| 5,000 results | ~$10.00 |

Florida typically has hundreds to several thousand new business filings on each business day. A single-day run without filters will return all filings for that day. Use `filingTypes` and `activeOnly` to limit output to what you need.

---

## Output Formats

Results are available in JSON, CSV, and Excel from the Apify dataset viewer. Connect to downstream tools via the Apify API or webhooks.

---

## FAQ

**Does this require a paid API key or credentials?**
No. Sunbiz bulk data is freely available via the Florida Division of Corporations public SFTP server. No account or API key is required.

**How far back does the data go?**
The Sunbiz SFTP feed provides daily filing files. Availability of historical files depends on what Sunbiz retains on the SFTP server. Recent files (past several months) are reliably available. For older historical data, contact the Florida Division of Corporations directly.

**What is in the officers array?**
Each entry includes the officer's name, title (e.g. MGR, MGRM, P, VP, S, T), and address if provided. Up to 6 officers are included per entity, reflecting what was submitted in the filing.

**What does the annual reports array contain?**
Each entry includes the report year and the date it was filed. This shows how consistently the entity has maintained its annual report obligations with the state.

**Can I get filings for weekends or holidays?**
No. The Sunbiz SFTP feed publishes files only for Florida business days. Requesting a weekend or holiday date will return no results for that date. Multi-day ranges automatically skip non-business days.

**Why might an entity show as Inactive?**
An entity may become inactive if it fails to file annual reports, is administratively dissolved by the state, or voluntarily withdraws. The `activeOnly` flag filters these out if you only want operating companies.

**Is the data real-time?**
Filing data reflects what Sunbiz published for the requested dates. Same-day filings may not appear until the next business day when Sunbiz processes and uploads the daily file.

## Related actors

- [US Business Entity Search](https://apify.com/pink_comic/us-business-entity-search) -- search 18 states at once
- [Building Permits & Construction Leads](https://apify.com/pink_comic/building-permits-construction-leads) -- active permits across 50+ cities
- [TX Business Leads](https://apify.com/pink_comic/texas-business-leads) -- Texas business entity search
- [Email Validation](https://apify.com/pink_comic/email-validation-checker) -- bulk email verification