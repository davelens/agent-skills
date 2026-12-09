---
url: https://etso.hexdocs.pm/Etso.Adapter.TableServer.html
title: Etso.Adapter.TableServer — Etso v1.1.0
words: 168
---
Etso v1.1.0 Etso.Adapter.TableServer View Source

The Table Server is a simple GenServer tasked with starting and holding an ETS table, which is namespaced in the Table Registry by the Repo and the Schema. Once the Table Server starts, it will attempt to create the ETS table, and also register the ETS table with the Table Registry.

Link to this section Summary

Functions

child\spec(init\arg)

Returns a specification to start this module under a supervisor.

start\link(arg)

Starts the Table Server for the given repo and schema, with registration under name.

Link to this section Functions

Link to this function

child\spec(init\arg)

View Source

Returns a specification to start this module under a supervisor.

See Supervisor.

Link to this function

start\_link(arg)

View Source

```
start_link({Etso.repo(), Etso.schema(), atom()}) :: GenServer.on_start()
```

Starts the Table Server for the given repo and schema, with registration under name.

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
