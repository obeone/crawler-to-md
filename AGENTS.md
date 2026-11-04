# AGENTS.md

Canonical project instructions for coding agents. Maintain shared guidance here.

## Project Overview

crawler-to-md is a Python CLI tool that crawls websites and exports their content as Markdown and JSON files. It uses SQLite for tracking crawl state (visited links, scraped pages) and BeautifulSoup + MarkItDown for HTML-to-Markdown conversion.

## Commands

```bash
# Install in development mode
uv pip install -e .

# Run the tool
crawler-to-md --url https://example.com

# Lint
ruff check .

# Run all tests
pytest

# Run a single test file
pytest tests/test_scraper.py

# Run a single test function
pytest tests/test_scraper.py::test_is_valid_link
```

Log level is controlled via the `LOG_LEVEL` environment variable (default: `WARN`).

## Architecture

The pipeline flows: **CLI (cli.py)** -> **Scraper** -> **DatabaseManager** -> **ExportManager**.

- `cli.py`: Parses arguments, wires components together, runs the crawl-then-export sequence. Entry point is `main()`, registered as `crawler-to-md` console script.
- `scraper.py` (`Scraper`): Fetches pages via `requests.Session`, extracts links with BeautifulSoup, converts HTML to Markdown via MarkItDown (writes to a temp file, then converts). Supports rate limiting, delay, proxy, and CSS-like include/exclude filters on HTML elements before conversion.
- `database_manager.py` (`DatabaseManager`): SQLite wrapper with two tables: `links` (url, visited) for crawl frontier and `pages` (url, content, metadata) for scraped content. All DB operations use `with self.conn:` for implicit transactions.
- `export_manager.py` (`ExportManager`): Reads all pages from the database and exports as a single concatenated Markdown file (with header level adjustment), a JSON file, or individual Markdown files preserving URL path structure.
- `utils.py`: URL-to-filename conversion, URL directory extraction, list deduplication.
- `log_setup.py`: Global logging setup using `coloredlogs` with a custom `TqdmHandler` so log output doesn't break progress bars.

## Key Design Details

- The scraper uses a **crawl frontier pattern**: URLs go into the `links` table, the main loop pulls unvisited links, scrapes them, discovers new links, and repeats until no unvisited links remain.
- HTML-to-Markdown conversion goes through a temp file because MarkItDown expects a file path, not a string.
- Include filters create a new BeautifulSoup with only matching elements; exclude filters decompose (remove) matching elements in-place.
- Version is managed by `setuptools_scm` from git tags (no hardcoded version).

## Test Structure

Tests mirror the source modules: `tests/test_scraper.py`, `tests/test_database_manager.py`, `tests/test_export_manager.py`, `tests/test_utils.py`, `tests/test_cli.py`. Tests use a `DummyDB` subclass to avoid real SQLite in scraper tests.

## Linting

Ruff is configured with `line-length = 88` and rules `E, F, W, I` (pycodestyle errors/warnings, pyflakes, isort).
