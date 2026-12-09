---
url: https://absinthe.hexdocs.pm/Absinthe.Phase.Telemetry.html
title: Absinthe.Phase.Telemetry — absinthe v1.14.1
words: 213
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Phase.Telemetry (absinthe v1.14.1)

View Source

Gather and report telemetry about an operation.

[](#summary)Summary

Functions

flag\invalid(node)

flag\invalid(node, flag)

flag\invalid(node, flag, reason)

handle\pipeline\exception(blueprint, kind, reason, stacktrace)

Emit an operation :exception telemetry event when a phase raises, throws, or exits while an operation span is active.

inherit\invalid(node, children, add\flag)

put\flag(node, flag)

run(blueprint, options)

Callback implementation for Absinthe.Phase.run/2.

[](#functions)Functions

[](#flag_invalid/1)

flag\_invalid(node)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L12)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t()) :: Absinthe.Blueprint.node_t()
```

[](#flag_invalid/2)

flag\_invalid(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L12)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t(), flag :: atom()) ::
  Absinthe.Blueprint.node_t()
```

[](#flag_invalid/3)

flag\_invalid(node, flag, reason)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L12)

```
@spec flag_invalid(
  node :: Absinthe.Blueprint.node_t(),
  flag :: atom(),
  reason :: String.t()
) ::
  Absinthe.Blueprint.node_t()
```

[](#handlepipelineexception/4)

handle\pipeline\exception(blueprint, kind, reason, stacktrace)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L98)

Emit an operation :exception telemetry event when a phase raises, throws, or exits while an operation span is active.

This is called by Absinthe.Pipeline for any phase that fails after the [:execute, :operation, :start] event has been emitted, so exceptions raised anywhere in the document pipeline (for example, in a resolver) surface as a [:absinthe, :execute, :operation, :exception] event.

[](#inherit_invalid/3)

inherit\invalid(node, children, add\flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L12)

[](#put_flag/2)

put\_flag(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L12)

[](#run/2)

run(blueprint, options)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/telemetry.ex#L14)

Callback implementation for Absinthe.Phase.run/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
