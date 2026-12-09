---
url: https://etso.hexdocs.pm/Etso.Adapter.TableSupervisor.html
title: Etso.Adapter.TableSupervisor — Etso v1.1.0
words: 141
---
Etso v1.1.0 Etso.Adapter.TableSupervisor View Source

Provides convenience function to spin up a Dynamic Supervisor, which is used to hold the Table Servers.

Link to this section Summary

Functions

child\spec(repo)

Returns Child Specification for the Table Supervisor that will be associated with the repo.

start\child(repo, child\spec)

Starts the Child under the Table Supervisor associated with the repo.

Link to this section Functions

Link to this function

child\_spec(repo)

View Source

```
child_spec(Etso.repo()) :: Supervisor.child_spec()
```

Returns Child Specification for the Table Supervisor that will be associated with the repo.

Link to this function

start\child(repo, child\spec)

View Source

```
start_child(Etso.repo(), {module(), term()}) ::
  DynamicSupervisor.on_start_child()
```

Starts the Child under the Table Supervisor associated with the repo.

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
