---
url: https://etso.hexdocs.pm/Etso.ETS.TableStructure.html
title: Etso.ETS.TableStructure — Etso v1.1.0
words: 114
---
Etso v1.1.0 Etso.ETS.TableStructure View Source

The ETS Table Structure module contains various convenience functions to aid the transformation between Ecto Schemas (maps) and ETS entries (tuples). The primary key is moved to the head, in accordance with ETS conventions. Composite primary keys can not be accepted, however.

Link to this section Summary

Functions

entries\to\tuples(field\names, entries)

field\names(schema)

fields\to\tuple(field\names, fields)

Link to this section Functions

Link to this function

entries\to\tuples(field\_names, entries)

View Source

Link to this function

field\_names(schema)

View Source

Link to this function

fields\to\tuple(field\_names, fields)

View Source

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
