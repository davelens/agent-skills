---
url: https://absinthe.hexdocs.pm/Absinthe.Schema.Hydrator.html
title: Absinthe.Schema.Hydrator — absinthe v1.14.1
words: 69
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Schema.Hydrator behaviour (absinthe v1.14.1)

View Source

[](#summary)Summary

Types

hydration()

Callbacks

apply\hydration(node, hydration)

[](#types)Types

[](#t:hydration/0)

hydration()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/hydrator.ex#L2)

```
@type hydration() :: any()
```

[](#callbacks)Callbacks

[](#c:apply_hydration/2)

apply\_hydration(node, hydration)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/hydrator.ex#L4)

```
@callback apply_hydration(
  node :: Absinthe.Blueprint.Schema.t(),
  hydration :: hydration()
) :: Absinthe.Blueprint.Schema.t()
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
