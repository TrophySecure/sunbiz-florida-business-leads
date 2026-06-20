[Sunbiz Florida Business Leads](https://apify.com/practicaltools/sunbiz-florida-business-leads?fpr=data)

**☀️ Florida Fresh Business Leads (Sunbiz Scraper)**

**Get new business leads 24 hours after they file. Beat the competition by 90 days.**

Most lead generation tools (like Google Maps scrapers) are too slow. They only show you businesses *months* after they launch, once they've verified their address. By then, they already have a bank account, a website, and insurance.

**Florida Fresh Business Leads** connects directly to the Florida Department of State (Sunbiz) daily filing database. It identifies new LLCs and Corporations **the morning after** they file their paperwork. It also supports **historical scraping** by automatically falling back to archived year folders (e.g., 2020-2024) if an older date range is provided.

## ---

**🚀 Why This Actor?**

- **⚡ First-Mover Advantage:** Reach new business owners before they even have a Tax ID (FEIN).
- **📬 Direct Mail Ready:** Extracts the **Mailing Address** (often different from the physical address) so your letters actually get delivered.
- **👤 Decision Maker Contact:** Parses out the "Authorized Person" (CEO/Owner) name, giving you a specific contact, not just "Current Resident."
- **🛡️ 100% Verified:** Data comes directly from the official state government records (Sunbiz.org), not third-party databases.

## ---

**🎯 Perfect For**

| Industry | The Use Case |
| --- | --- |
| **Business Bankers** | Offer checking accounts to entities that just incorporated (and don't have one yet). |
| **Insurance Agents** | Sell General Liability/Workers Comp to new LLCs (a legal requirement). |
| **Web Agencies** | Pitch "New Business Packages" (Logo + Site) before they hire someone else. |
| **Accountants/CPA** | Target businesses with isFresh: true (No FEIN) to sell Tax ID setup services. |

## ---

**⚙️ Data Output**

We provide a clean, enriched JSON object for every new filing.

**Key Feature:** The isFresh flag tells you if the business has a Tax ID yet. If true, they are a prime target for setup services.

```
{  
    "documentNumber": "L25000556930",  
    "entityName": "GULF LINE CONSTRUCTION LLC",  
    "status": "Active",  
    "filingType": "FLAL",  
    "filingDate": "2025-12-12",  
    "feiNumber": null,  
    "isFresh": true,  // TRUE = No Tax ID detected (Hot Lead!)  
    "contactMethods": {  
        "mailing": {  
            "address": "3095 SPRING OAK AVE, PALM HARBOR, FL, 34684",  
            "type": "Verified Government Record"  
        },  
        "phone": null,  
        "email": null  
    },  
    "notes": "No FEIN detected. Perfect candidate for Tax/Banking setup services. Ideal for Direct Mail.",  
    "owners": [  
        {  
            "name": "PENNOYER NICHOLAS",  
            "title": "AMBR",  
            "type": "Person"  
        }  
    ],  
    "mailingAddress": {  
        "street": "3095 SPRING OAK AVE",  
        "city": "PALM HARBOR",  
        "state": "FL",  
        "zip": "34684",  
        "country": "US"  
    },  
    "contact_string": "GULF LINE CONSTRUCTION LLC (PALM HARBOR, FL) - Owner: PENNOYER NICHOLAS"  
}
```

## ---

**🛠 Input Configuration**

This actor is designed to be simple. Just set the date range (or leave it blank for "Yesterday").

- **startDate**: (Optional) The date to start scraping from (Format: YYYY-MM-DD).

- *Default:* If left empty, it scrapes **Yesterday's** filings.
- **endDate**: (Optional) The date to end scraping (Format: YYYY-MM-DD).

- *Default:* If left empty, it scrapes up to **Today**.
- **entityType**: Filter by LLC, Corporation, or All.
- **maxItems**: Limit the number of leads (Default: 100).
- **proxyConfiguration**: Standard Apify Proxy settings (recommended).

**Example Input:**

```
{  
  "startDate": "2025-12-28",
  "maxItems": 50
}
```

## ---

**💡 How to Scale**

Since Sunbiz publishes new files every business day, we recommend setting up an **Apify Schedule** for this Actor.

- **Recommended Schedule:** Every weekday at **7:00 AM EST**.
- **Workflow:** Schedule the actor -> Automatically export results to Google Sheets/Airtable -> Your Sales Team works the "New Leads" list every morning.

## ---

**🛡 Legal & Compliance**

This actor accesses **public record data** provided by the Florida Department of State pursuant to Florida's Public Records Law (Chapter 119, F.S.). It is designed for legitimate B2B outreach. Users are responsible for complying with all local marketing regulations (CAN-SPAM, etc.) when contacting these businesses.