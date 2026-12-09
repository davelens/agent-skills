---
url: https://etso.hexdocs.pm/Etso.Adapter.Supervisor.html
title: Etso.Adapter.Supervisor — Etso v1.1.0
words: 139
---
Etso v1.1.0 Etso.Adapter.Supervisor View Source

Repo-level Supervisor which supports the ETS Adapter. Within the Supervision Tree, a Dynamic Supervisor is used to hold the Table Servers, and a Registry is used to keep track of both the Table Servers, and their ETS Tables.

Link to this section Summary

Functions

child\spec(init\arg)

Returns a specification to start this module under a supervisor.

start\link(repo)

Starts the Supervisor for the given repo.

Link to this section Functions

Link to this function

child\spec(init\arg)

View Source

Returns a specification to start this module under a supervisor.

See Supervisor.

Link to this function

start\_link(repo)

View Source

```
start_link(Etso.repo()) :: Supervisor.on_start()
```

Starts the Supervisor for the given repo.

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
