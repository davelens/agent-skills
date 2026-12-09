# Phoenix Docs Mirror

Local offline mirror of the Phoenix Framework docs (`phoenix.hexdocs.pm`) and
the hexdocs subsites its guides link to. Backs
`personal/docs-reference/references/phoenix.md`.

## Location

| Path | Pages |
|------|-------|
| `docs/tooling/phoenix/` | ~1,500 across 29 sites |

The docs are unversioned: each sync mirrors the latest release of every site.
The mirror is ~14mb. Re-run the sync to refresh it.

## Layout

| Path | Contents |
|------|----------|
| `INDEX.md` | Every mirrored site with version, page count, and purpose |
| `<site>/INDEX.md` | Navigation index for one site: guides, modules, Mix tasks |
| `<site>/<page>.md` | One file per page, flat. Guides, `Module.Name.md`, `Mix.Tasks.*.md` |

`<site>` is the hexdocs host without the domain: `phoenix`,
`phoenix-live-view`, `ecto`, `plug`, and so on.

## Convention

- Sources are `https://<site>.hexdocs.pm`. Sites built with a recent ExDoc
  publish `/llms.txt` and a native `.md` per page; these are downloaded as-is
  and `llms.txt` becomes the site `INDEX.md`. Sites built with an old ExDoc
  (`etso`, `telemetry-poller`, `comeonin`, `slipstream`, `absinthe`) are scraped
  from HTML with `ketch --select '#content'`; their page list comes from
  `sidebar_items-*.js`.
- The site list is the `SITES` variable in
  `personal/docs-reference/bin/sync-phoenix-docs`. It holds the subsites linked
  from the Phoenix guides.
- Absolute links between mirrored sites are rewritten to relative paths after
  each sync (`../phoenix-live-view/Phoenix.Component.md#attr/3`).
- Pages download in parallel (8 workers). Existing pages are skipped; `--force`
  re-downloads everything.
