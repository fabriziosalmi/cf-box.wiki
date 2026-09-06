# Project notes

Things that are visible only by reading the repository, and that will confuse you otherwise.

## There are two of everything

The repository contains both a packaged module and the standalone scripts it grew out of:

| Current | Legacy |
| --- | --- |
| `cf_box/data_export.py` | `cloudflare_data_export.py` |
| `cf_box/ip_list_manager.py` | `cloudflare_ip_list_manager.py` |
| `cf_box/aggregated_analytics.py` | `cloudflare_aggregated_analytics.py` |

**Use the package.** The console commands `cf-data-export`, `cf-ip-manager` and `cf-analytics` map to it, and so do the `docker compose` services, which run `python -m cf_box.<module>`.

The root-level scripts are what the older per-tool documents still show (`python3 cloudflare_data_export.py`). They are the previous generation: synchronous, and built on a different dependency set. If you follow those instructions you are running the old code path, which is usually not what you want.

## Two dependency sets, and they disagree

`pyproject.toml` describes the current package: `aiohttp`, `pydantic`, `sqlalchemy`, `structlog`, `jinja2`, `weasyprint`, `pandas`, `openpyxl`.

`requirements.txt` is the legacy set: `requests`, `reportlab`, `mysql-connector-python`, `pandas`, `openpyxl`, `pyyaml`.

They are not two views of the same thing: one uses `aiohttp` and WeasyPrint, the other `requests` and ReportLab. **Install with `pip install -e ".[dev]"`**, not from `requirements.txt`, unless you specifically intend to run the legacy scripts.

## The licence is stated three different ways

At the time of writing:

| Where | Says |
| --- | --- |
| `LICENSE` file, and what GitHub reports | **AGPL-3.0** |
| `pyproject.toml` | `GPL-3.0`, with a GPLv3 classifier |
| `ip_list_manager.md` | MIT |

The `LICENSE` file is the one that governs, so treat this project as **AGPL-3.0** until the others are reconciled. If you are deciding whether you can use this inside something else, that distinction is not academic: AGPL, GPL and MIT impose very different obligations. Worth an issue rather than an assumption.

## Handling secrets

The token is read from `CLOUDFLARE_API_TOKEN` and never from the configuration file. Keep it that way:

- In CI, a repository secret
- Locally, your shell environment or a `.env` you do not commit
- Never in `config.yaml`, which is the file most likely to be shared or committed

`config.yaml` does contain your account identifiers. They are not credentials, but they identify you, so a fork you populate with real accounts should be private. The original documentation says this explicitly and it is worth repeating.

Anonymisation (`anonymize: true`) covers reports and console output, not the configuration file.

## Development

```bash
pip install -e ".[dev]"
pre-commit install

pytest
black cf_box/
ruff check cf_box/
mypy cf_box/
```

The package layout is small and readable: `client.py` for the async HTTP client, `models.py` for the Pydantic models, `database.py` for SQLAlchemy, `pdf_generator.py` for template-based PDFs, `logging_config.py` for structlog, and one module per tool.

## Not a Cloudflare product

This project is not affiliated with, or supported by, Cloudflare. The API it drives is theirs and can change under it.
