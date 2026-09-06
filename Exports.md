# Exports

Two read-only tools. Neither changes anything in your Cloudflare account, so they are the safe way to check that your token and configuration are right.

## Data export

```bash
cf-data-export
```

Walks every account the token can see and exports accounts, zones and DNS records:

| Format | File | Good for |
| --- | --- | --- |
| JSON | `exports/cloudflare_export.json` | The full structure, and anything you want to process further |
| CSV | `exports/cloudflare_dns_records.csv` | DNS records in a table |
| XLSX | `exports/cloudflare_dns_records.xlsx` | The same, for a spreadsheet |
| PDF | `exports/cloudflare_export.pdf` | A printable summary |

It handles pagination across many accounts, zones and records, retries on rate limiting using the `Retry-After` header, and **detects that nothing changed and skips the write**, so running it on a schedule does not churn files.

## Analytics export

```bash
cf-analytics
```

Pulls aggregated analytics through the Cloudflare GraphQL API and writes them alongside the other exports.

## Anonymisation

```yaml
anonymize: true
```

Masks emails and account identifiers in the output and in the console:

```
Exporting data for account: F************i@g****.com's Account (ID: 1e7ed1...0fbe52)
```

It is on in the shipped configuration, and it is the right default. Turn it off only for an export that stays on your machine. An anonymised export is the one you can attach to a ticket without a second thought.

## What an export contains

Even anonymised, an export lists **every zone and every DNS record** you have. That is a map of your infrastructure: internal hostnames, staging environments, mail configuration, the lot. Anonymisation hides who the account belongs to, not what is in it.

Treat `exports/` as sensitive, keep it out of version control, and clean it out when you are done. The same applies to the PDF, which is the format most likely to end up attached to an email.
