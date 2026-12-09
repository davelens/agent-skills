---
url: https://absinthe.hexdocs.pm/Absinthe.Phase.Document.Context.html
title: Absinthe.Phase.Document.Context — absinthe v1.14.1
words: 138
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Phase.Document.Context (absinthe v1.14.1)

View Source

Pass on context and root value to document.

[](#summary)Summary

Functions

flag\invalid(node)

flag\invalid(node, flag)

flag\invalid(node, flag, reason)

inherit\invalid(node, children, add\flag)

put\flag(node, flag)

[run(blueprint, options \\\\ \[\])](#run/2)

Callback implementation for Absinthe.Phase.run/2.

[](#functions)Functions

[](#flag_invalid/1)

flag\_invalid(node)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L4)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t()) :: Absinthe.Blueprint.node_t()
```

[](#flag_invalid/2)

flag\_invalid(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L4)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t(), flag :: atom()) ::
  Absinthe.Blueprint.node_t()
```

[](#flag_invalid/3)

flag\_invalid(node, flag, reason)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L4)

```
@spec flag_invalid(
  node :: Absinthe.Blueprint.node_t(),
  flag :: atom(),
  reason :: String.t()
) ::
  Absinthe.Blueprint.node_t()
```

[](#inherit_invalid/3)

inherit\invalid(node, children, add\flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L4)

[](#put_flag/2)

put\_flag(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L4)

[](#run/2)

run(blueprint, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/context.ex#L8)

```
@spec run(Absinthe.Blueprint.t(), Keyword.t()) :: {:ok, Absinthe.Blueprint.t()}
```

Callback implementation for Absinthe.Phase.run/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
