# IP List Manager

Keeps Cloudflare [custom IP lists](https://developers.cloudflare.com/waf/tools/lists/custom-lists/) in sync with external sources, across as many accounts as you configure, from one YAML file.

```bash
cf-ip-manager
```

```
Managing IP lists for F************i@g****.com's Account (ID: 1e7ed1...0fbe52)
Managing IP lists for L********o@g****.com's Account (ID: b2f381...099a43)
Report saved: reports/cf_sync_2025-01-31_11-29-56.md
```

## Configuration

```yaml
accounts:
  - id: "your-account-id"
    name: "Example Cloudflare Account"
    lists:
      - name: "bad_ips"
        sync_from: "https://github.com/stamparm/ipsum/raw/refs/heads/master/levels/3.txt"
        type: "text"
      - name: "trusted_aws_ips"
        sync_from: "https://raw.githubusercontent.com/lord-alfred/ipranges/main/aws.json"
        type: "json"
    notifications:
      webhook: "https://your-webhook-url.com"
```

| Key | Meaning |
| --- | --- |
| `name` | The name of the list **in Cloudflare**. It must match the list you want to fill |
| `sync_from` | URL of the source |
| `type` | `text` for one entry per line, `json` for a JSON source |
| `notifications.webhook` | Where to post the outcome of a run, per account |

The shipped `config.yaml` carries commented-out entries for the major cloud and CDN providers (AWS, Azure, GCP, Oracle, Cloudflare, Fastly, StackPath, Akamai). Uncomment what you need rather than writing the URLs from scratch.

## What a run does

1. Reads `config.yaml`
2. Fetches the current state of each Cloudflare list
3. Downloads each source
4. Compares, and **skips the update entirely when nothing changed**
5. Applies the change as a single bulk update
6. Caches the source locally
7. Writes a Markdown report under `reports/`

Steps 4 and 5 are the ones that make this safe to run on a schedule.

## Rate limits

Cloudflare allows roughly 1,200 API requests per five minutes per account. The tool works within that in three ways: one bulk update instead of many small ones, a local cache so unchanged sources are not re-fetched, and a 300 to 600 second backoff when it is rate-limited anyway.

The practical consequence: a scheduled run every few hours across several accounts is fine. What is not fine is running it in a tight loop while testing, since the backoff will make it look hung when it is being polite.

## Reports and notifications

Every run writes a Markdown report to `reports/` (or wherever `reporting.output_dir` points), named with the timestamp. With `anonymize: true`, emails and account identifiers in reports and output are masked, which is what makes a report safe to paste into an issue or a chat.

If a `webhook` is configured for an account, the result is posted there too.

## Things to get right

- **The list must already exist in Cloudflare** with the same name. This tool fills lists, it does not create your list structure for you
- **Check what you are importing.** A public blocklist added to a list that is wired into a *block* rule will start refusing traffic the moment it syncs. Pilot a new source against a list that is not enforced yet
- **A source that goes away** is worth noticing: an empty or failed download should not quietly empty a list you rely on. Read the first report after adding a source
