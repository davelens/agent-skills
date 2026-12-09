---
url: https://etso.hexdocs.pm/Etso.Adapter.TableRegistry.html
title: Etso.Adapter.TableRegistry — Etso v1.1.0
words: 227
---
Etso v1.1.0 Etso.Adapter.TableRegistry View Source

Provides convenience function to spin up a Registry, which is used to hold the Table Servers (registered by GenServer when starting up), alongside their ETS tables (registered when the Table Server starts).

Link to this section Summary

Functions

child\spec(repo)

Returns Child Specification for the Table Registry that will be associated with the repo.

get\table(repo, schema)

Returns the ETS table associated with the given repo which is used to hold data for schema.

register\table(repo, schema, table\reference)

Registers the ETS table associated with the given repo which is used to hold data for schema.

Link to this section Functions

Link to this function

child\_spec(repo)

View Source

```
child_spec(Etso.repo()) :: Supervisor.child_spec()
```

Returns Child Specification for the Table Registry that will be associated with the repo.

Link to this function

get\_table(repo, schema)

View Source

```
get_table(Etso.repo(), Etso.schema()) :: {:ok, Etso.table()} | {:error, term()}
```

Returns the ETS table associated with the given repo which is used to hold data for schema.

Link to this function

register\table(repo, schema, table\reference)

View Source

```
register_table(Etso.repo(), Etso.schema(), Etso.table()) ::
  :ok | {:error, term()}
```

Registers the ETS table associated with the given repo which is used to hold data for schema.

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
