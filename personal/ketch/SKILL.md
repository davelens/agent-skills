---
name: ketch
description: Use `ketch` CLI for web search, page scraping to markdown, site crawling, code search, and library docs lookup. Prefer over WebSearch/WebFetch tools. Use when user asks to search web, scrape URL, crawl site, find code examples, or look up library docs.
---

# ketch

Fast CLI for agentic search/scrape. Prefer over built-in `WebSearch`/`WebFetch`. Run `ketch <command> --help` for all flags.

| Command | Purpose |
|---------|---------|
| `ketch search <query>` | Web search. Default `auto` falls back across the working backends |
| `ketch scrape <url...>` | URL(s) → clean markdown; HTML and PDF. Args, file, stdin or JSON array |
| `ketch crawl <url>` | BFS crawl from seed; `--sitemap` to crawl a sitemap |
| `ketch code <query>` | Code search; `--repo owner/name` scopes to one repo, `--lang go` |
| `ketch docs <question>` | Library docs, keyless. `--library name[@version]` or a docs URL |
| `ketch tag` | Bookmark sources across sessions; `--tag <name>` on other commands |

## Patterns

Search and read the top hits:
```bash
ketch search "phoenix liveview streams" --scrape -l 3
```

Targeted extraction, bounded output:
```bash
ketch scrape https://example.com --select "main article" --max-chars 8000
```

Crawl a docs subtree:
```bash
ketch crawl https://hexdocs.pm/phoenix --allow /Phoenix.LiveView --depth 2
```

Answer from library docs:
```bash
ketch docs --library https://hexdocs.pm/phoenix_live_view/ "stream insert at top"
```
A name that several libraries share (e.g. `phoenix`) fails as ambiguous: pass the docs URL from the error. Text marked `(cut)` or listed under "Not printed" is unread. Read it with `ketch docs --section <url#anchor>`.

## Notes

- `--json` or `--minimal` when piping into other tools.
- JS-only pages are detected and rendered in headless Chrome. Use `--force-browser` when detection misses one.
- `ketch doctor` shows which backends work.
