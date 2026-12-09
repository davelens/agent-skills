# Phoenix Framework

Build and verify Phoenix / Elixir work against a **local offline mirror** of the
Phoenix docs (`phoenix.hexdocs.pm`) and the hexdocs subsites it links to. Always
ground module names, function signatures, options, callbacks, and Mix task flags
in the mirror — do not guess API surface from memory.

## Mirror location

The mirror lives in **one** canonical place and is read from there **regardless
of which project you are working in** — projects never keep their own copy. Do
not hardcode its path; the helper script owns the location and resolves it
through its own symlinks, so it stays correct even if the repo moves.

The script is in **this skill's own `bin/` directory** — resolve
`bin/sync-phoenix-docs` against this skill's location (shown in the skill
header), e.g. `"$SKILL_DIR/bin/sync-phoenix-docs"`.

1. **Locate the mirror** (no network):
   ```
   MIRROR="$("$SKILL_DIR/bin/sync-phoenix-docs" --path)"
   ```
   Prints the mirror dir (`.../docs/tooling/phoenix`), or exits non-zero if
   nothing is mirrored yet.
2. **If that failed** (docs absent) **or you want a refresh**, run it with no
   args to sync (about a minute) — it downloads every site, writes each site's
   `INDEX.md`, and regenerates the top-level `INDEX.md` (idempotent; skips pages
   already present). Use `--force` to re-download everything. Then re-run
   `--path` to get `$MIRROR`.

The mirror holds one directory per hexdocs site, named after its host
(`phoenix/`, `phoenix-live-view/`, `ecto/`, ...). Each has its own `INDEX.md`
and one markdown file per page, flat: guides (`routing.md`), modules
(`Phoenix.Router.md`), and Mix tasks (`Mix.Tasks.Phx.Gen.Live.md`). Links
between mirrored sites are relative, so you can follow them.

**Start here:** read `$MIRROR/INDEX.md` — it lists every site with its version
and purpose. Then read that site's `INDEX.md` to find the one page you need.
All file paths below are relative to `$MIRROR`.

## Sites

| Directory | Package |
|-----------|---------|
| `phoenix/` | Phoenix: guides, channels, router, controllers, endpoint, `mix phx.*` tasks |
| `phoenix-live-view/` | LiveView, `Phoenix.Component`, HEEx, JS interop, uploads, forms |
| `phoenix-html/`, `phoenix-pubsub/`, `phoenix-pubsub-redis/`, `phoenix-live-dashboard/` | HTML helpers; PubSub and its Redis adapter; LiveDashboard |
| `plug/`, `plug-cowboy/`, `bandit/`, `tesla/` | Plug, Cowboy adapter, Bandit server, Tesla HTTP client |
| `elixir/`, `mix/`, `ex-unit/`, `eex/` | Elixir language and stdlib, Mix, ExUnit, EEx |
| `ecto/`, `ecto-sql/`, `etso/` | Ecto, SQL adapters and migrations, ETS adapter |
| `telemetry/`, `telemetry-metrics/`, `telemetry-poller/` | Telemetry |
| `gettext/`, `swoosh/`, `comeonin/` | i18n, email, password hashing |
| `oban/`, `broadway/`, `slipstream/`, `absinthe/`, `ash/`, `usage-rules/` | Jobs, pipelines, channels client, GraphQL, Ash, usage rules |

## Workflow

1. **Pick the site, then the page**, and read that one file.
   - "LiveView lifecycle / assigns / events / streams / forms" → `phoenix-live-view/`
   - "function components, `attr`, `slot`, HEEx" → `phoenix-live-view/Phoenix.Component.md`
   - "router, pipelines, scopes, verified routes" → `phoenix/routing.md`, `phoenix/Phoenix.Router.md`
   - "controllers, JSON APIs" → `phoenix/controllers.md`, `phoenix/json_and_apis.md`
   - "channels / presence" → `phoenix/channels.md`, `phoenix/Phoenix.Channel.md`
   - "generators" → `phoenix/Mix.Tasks.Phx.Gen.*.md`
   - "auth" → `phoenix/mix_phx_gen_auth.md`, `phoenix/scopes.md`
   - "schemas, changesets, queries, migrations" → `ecto/`, `ecto-sql/`
   - "testing" → `phoenix/testing*.md`, `ex-unit/`
2. **Copy real API surface** from the page: exact function names, arities,
   option keys, callback signatures.
3. **Verify** anything uncertain against the file before answering — never
   invent a function, option, or callback. If a page is missing, re-sync.

## Notes

- Sites cover the **latest** release at sync time; each `INDEX.md` header states
  the version. The mirror is unversioned, so check the version against the
  project's `mix.lock`.
- Five sites (`etso`, `telemetry-poller`, `comeonin`, `slipstream`, `absinthe`)
  are built with an old ExDoc without markdown output. They are scraped from
  HTML, so their pages carry frontmatter and some page chrome at the top.
- The Phoenix `js-documentation` page has no markdown version and is not mirrored.
- A page not in the mirror, or to confirm against the live site: fall back to
  `ketch scrape https://<site>.hexdocs.pm/<Page>.html --select '#content' --trim`,
  or fetch `https://<site>.hexdocs.pm/<Page>.md` where the site publishes it.
- The site list is a fixed array in the script. Add a host there to mirror
  another hexdocs package.
