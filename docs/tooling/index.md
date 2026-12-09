# Docs Tooling

Offline third-party documentation mirrors used by the personal
`docs-reference` skill. Mirror content lives here instead of `docs/memory/`,
which is reserved for
concise project-wide facts and conventions.

## Mirrors

- [Adyen](adyen.md) — unversioned rolling payment documentation.
- [Bootstrap](bootstrap.md) — versioned; current mirror: 5.3.8.
- [Phoenix Framework](phoenix.md) — unversioned (latest) Phoenix, LiveView, and 27 other hexdocs sites.
- [Quill](quill.md) — versioned; current mirror: 2.0.3.
- [Quickshell](quickshell.md) — versioned; current mirror: 0.3.0.
- [Teamleader Focus API](teamleader.md) — unversioned API docs.
- [Void Linux Handbook](void.md) — unversioned rolling handbook.

Each `personal/docs-reference/bin/sync-<product>-docs` script owns discovery,
fetching, and `INDEX.md` generation. Shared helpers live in
`lib/docs-mirror.sh`.

This repo includes downloaded versions of all docs. Adyen (58mb) and Phoenix
(~14mb) are the largest.

