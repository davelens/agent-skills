---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Enum.Value.html
title: Absinthe.Type.Enum.Value — absinthe v1.14.1
words: 169
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Enum.Value (absinthe v1.14.1)

View Source

A possible value for an enum.

See Absinthe.Type.Enum and Absinthe.Schema.Notation.value/1.

[](#summary)Summary

Types

t()

A defined enum value entry.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/enum/value.ex#L27)

```
@type t() :: %{
  name: binary(),
  description: binary(),
  value: any(),
  enum_identifier: atom(),
  deprecation: Absinthe.Type.Deprecation.t() | nil,
  __reference__: Absinthe.Type.Reference.t(),
  __private__: Keyword.t()
}
```

A defined enum value entry.

Generally defined using Absinthe.Schema.Notation.value/2 as part of a schema.

- :name - The name of the value. This is also the incoming, external value that will be provided by query documents.
- :description - A nice description for introspection.
- :value - The raw, internal value that :name map to. This will be provided as the argument value to resolve functions.
- :deprecation - Deprecation information for a value, usually set-up using the Absinthe.Schema.Notation.deprecate/1 convenience function.

The private and reference fields are for internal use.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
