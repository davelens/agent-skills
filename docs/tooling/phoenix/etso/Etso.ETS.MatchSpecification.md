---
url: https://etso.hexdocs.pm/Etso.ETS.MatchSpecification.html
title: Etso.ETS.MatchSpecification — Etso v1.1.0
words: 143
---
Etso v1.1.0 Etso.ETS.MatchSpecification View Source

The ETS Match Specifications module contains various functions which convert Ecto queries to ETS Match Specifications in order to execute the given queries with ETS with as much pushed down to ETS as possible.

The basic shape of the match head is [$1, $2, $3, …] where each field is a named variable, the ordering of the fields is determined by Etso.ETS.TableStructure.

Conditions are compiled according to the wheres in the underlying Ecto query, while the body is compiled based on the selected fields in the underlying Ecto query.

Link to this section Summary

Functions

build(query, params)

Link to this section Functions

Link to this function

build(query, params)

View Source

Built using ExDoc (v0.21.2), designed by Friedel Ziegelmayer for the Elixir programming language.

Toggle night mode Disable tooltips Enable tooltips Display keyboard shortcuts Go to a HexDocs package
