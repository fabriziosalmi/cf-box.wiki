# Installation and setup

## From source

```bash
git clone https://github.com/fabriziosalmi/cf-box.git
cd cf-box
pip install -e ".[dev]"
```

This installs the `cf_box` package and puts three commands on your path: `cf-ip-manager`, `cf-data-export` and `cf-analytics`. Python 3.8 or newer.

## With Docker

```bash
docker build -t cf-box .
docker run -e CLOUDFLARE_API_TOKEN=your_token cf-box
```

Or with Compose, which is the more useful form because it mounts the configuration and the output directories:

```bash
docker compose up cf-data-export
docker compose up cf-analytics
docker compose up cf-ip-manager
```

Each service mounts `config.yaml` read from the working directory, and writes into `exports/` and `reports/` on the host, so results survive the container.

## The API token

```bash
export CLOUDFLARE_API_TOKEN="your_api_token_here"
```

All three tools read this variable. Nothing reads a token from `config.yaml`, which is deliberate: the configuration file is meant to be shareable, the token is not.

**Scope the token to what you actually run.** The export tools only read, so a read-only token is enough for them. The IP list manager writes: it needs permission to edit account-level lists. A token that can do everything on every account is a poor trade when two narrower tokens would do.

If you run this from GitHub Actions, the token belongs in a repository secret, never in the workflow file.

## Configuration

One `config.yaml` for all three tools:

```yaml
accounts:
  - id: "your-account-id"
    name: "Example Cloudflare Account"
    lists:
      - name: "bad_ips"
        sync_from: "https://github.com/stamparm/ipsum/raw/refs/heads/master/levels/3.txt"
        type: "text"
    notifications:
      webhook: "https://your-webhook-url.com"

anonymize: true
reporting:
  enabled: true
  output_dir: "reports"
```

`accounts` and `lists` drive the [IP List Manager](IP-List-Manager). `anonymize` and `reporting` are global and affect the [exports](Exports) as well.

## Checking it works

Start with an export rather than a sync: it only reads, so a misconfiguration costs you nothing.

```bash
cf-data-export
```

You should see one line per account and the export files appearing under `exports/`. Once that works, the token and the account identifiers are right, and the IP list manager will work too.
