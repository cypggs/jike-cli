# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
pip install -e .          # Install in editable mode
jike --version            # Verify installation
python -m jike_cli        # Run as module
```

No test suite or linter is configured yet.

## Architecture

Layered design: CLI → Auth/Models → Formatter/Output → Vendored Jike Client → Jike API.

**`cli.py`** — Click command group (entry point `jike`). Every command calls `_get_client()` to load tokens, executes API calls, then `_save_refreshed_tokens()` to persist any refreshed tokens. Output mode: `--json` flag or non-TTY → JSON; otherwise Rich formatting.

**`auth.py`** — Token persistence to `~/.config/jike-cli/tokens.json` (0600 perms). Configurable via `JIKE_CLI_CONFIG_DIR` env var.

**`models.py`** — Dataclasses (`Post`, `User`, `Comment`, `Notification`) with `from_api(dict)` for API deserialization and `to_dict()` for JSON output. Top-level parser functions (`parse_feed`, `parse_search`, `parse_notifications`, `parse_user_list`) handle response extraction.

**`formatter.py`** — Rich rendering functions, one per model type. Uses Rich Panel for posts, Table for lists.

**`output.py`** — `is_tty()` detection and `print_json()` that calls `to_dict()` on dataclasses.

**`_jike/`** — Vendored from [imHw/jike-skill](https://github.com/imHw/jike-skill) (MIT). `JikeClient` wraps all Jike API endpoints with automatic 401→refresh→retry. `auth.py` handles QR code login flow (create session → render QR → poll confirmation → refresh tokens). API base: `https://api.ruguoapp.com`.

## Key Patterns

- **Token refresh**: `JikeClient._request()` catches 401, calls `_refresh()`, retries once. CLI layer always calls `_save_refreshed_tokens()` after each command to persist any updated tokens.
- **Dual output**: All read commands check `json_flag or not is_tty()` to decide Rich vs JSON output.
- **Error handling**: Commands catch `requests.HTTPError`, print to stderr with Rich red styling, exit 1.
- **Command naming**: Hyphenated (`delete-post`, `delete-comment`). Required args are positional, optional controls are `--flags`.
- **Model convention**: Every dataclass has `from_api()` classmethod (handles nested/missing fields defensively) and `to_dict()` for serialization.

## Dependencies

click, rich, requests, qrcode. Build backend: hatchling. Python ≥3.10.
