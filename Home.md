# cf-box Wiki

Python tooling for driving the Cloudflare API across **several accounts at once**: synchronising IP lists, exporting zones and DNS records, and pulling aggregated analytics.

There is no documentation site for this project and the README is deliberately short, so this wiki is where the detail lives.

## Pages

- **[Installation and setup](Installation-And-Setup)**: installing the package, running it in Docker, and the API token
- **[IP List Manager](IP-List-Manager)**: syncing allowlists and blocklists from external sources into Cloudflare, with the rate-limit behaviour that makes it safe to run on a schedule
- **[Exports](Exports)**: data export in JSON, CSV, Excel and PDF, and the analytics export over GraphQL
- **[Project notes](Project-Notes)**: which entry point is current, why there are two of everything, and the inconsistencies worth knowing before you package this

## The three tools

| Command | Module | What it does |
| --- | --- | --- |
| `cf-ip-manager` | `cf_box.ip_list_manager` | Synchronises Cloudflare IP lists from external sources described in `config.yaml` |
| `cf-data-export` | `cf_box.data_export` | Exports accounts, zones and DNS records to JSON, CSV, XLSX and PDF |
| `cf-analytics` | `cf_box.aggregated_analytics` | Fetches aggregated analytics through the Cloudflare GraphQL API |

All three read one `config.yaml` and one environment variable, `CLOUDFLARE_API_TOKEN`.

## Before you put anything in config.yaml

`config.yaml` describes your accounts, and the account identifiers in it are not secrets in the way a token is, but they are still yours. **Keep the API token out of the file entirely**: it belongs in the environment, or in a repository secret if you run this from CI.

If you fork this to run it against your own accounts, make the fork private before you populate the configuration. That warning is in the original documentation for a reason.

## Related projects

[cloudflare-backup-actions](https://github.com/fabriziosalmi/cloudflare-backup-actions) for backups via GitHub Actions, [wafcontrol](https://github.com/fabriziosalmi/wafcontrol) and [zonecontrol](https://github.com/fabriziosalmi/zonecontrol) for WAF and zone settings automation, [dnscontrol-actions](https://github.com/fabriziosalmi/dnscontrol-actions) for DNS redundancy.
