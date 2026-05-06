# OpenClaw Perplexity Search Skill

A small OpenClaw skill and helper scripts for querying Perplexity through an authenticated browser session.

## Files

- `skills/perplexity-search/SKILL.md` — OpenClaw skill definition.
- `scripts/perplexity_search.py` — Search CLI.
- `scripts/perplexity_refresh_cookies.py` — Cookie refresh CLI using Playwright CDP.

## Security

This repository does **not** include cookies, API keys, tokens, passwords, or personal paths.

Runtime cookies are expected at:

```text
$HOME/.openclaw/perplexity_cookies.json
```

Never commit cookie files or browser profile data.
