---
url: https://absinthe.hexdocs.pm/Absinthe.Schema.Provider.html
title: Absinthe.Schema.Provider — absinthe v1.14.1
words: 89
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Schema.Provider behaviour (absinthe v1.14.1)

View Source

Experimental: Behaviour for providing schema data

This behaviour is experimental and may change significantly in patch releases.

[](#summary)Summary

Types

schema\identifier()

type\group()

Callbacks

pipeline(t)

[](#types)Types

[](#t:schema_identifier/0)

schema\_identifier()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/provider.ex#L8)

```
@type schema_identifier() :: term()
```

[](#t:type_group/0)

type\_group()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/provider.ex#L9)

```
@type type_group() :: :all | :referenced
```

[](#callbacks)Callbacks

[](#c:pipeline/1)

pipeline(t)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/provider.ex#L11)

```
@callback pipeline(Absinthe.Pipeline.t()) :: Absinthe.Pipeline.t()
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
