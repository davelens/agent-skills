---
url: https://slipstream.hexdocs.pm/Slipstream.ConnectionSupervisor.html
title: Slipstream.ConnectionSupervisor — Slipstream v1.3.0
words: 121
---
Search documentation of Slipstream

Settings

View Source Slipstream.ConnectionSupervisor (Slipstream v1.3.0)

A supervisor for connection processes

Slipstream.ConnectionSupervisor is a simple module-based DynamicSupervisor which is used to supervise connection processes. As such, you may track the number of connection processes with DynamicSupervisor.countchildren/1. Slipstream.ConnectionSupervisor uses its module name as the DynamicSupervisor name, so you may pass Slipstream.ConnectionSupervisor into any DynamicSupervisor function.

[](#module-examples)Examples

```
iex> Slipstream.ConnectionSupervisor |> DynamicSupervisor.count_children()
%{active: 15, specs: 15, supervisors: 0, workers: 15}
```

[](#summary)Summary

Functions

child\spec(arg)

Returns a specification to start this module under a supervisor.

[](#functions)Functions

Link to this function

child\_spec(arg)

View Source

Returns a specification to start this module under a supervisor.

See Supervisor.

Hex Package Hex Preview Search HexDocs

Built using ExDoc (v0.34.2) for the Elixir programming language
