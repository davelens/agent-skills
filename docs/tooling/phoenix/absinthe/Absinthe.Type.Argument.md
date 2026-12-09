---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Argument.html
title: Absinthe.Type.Argument — absinthe v1.14.1
words: 140
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Argument (absinthe v1.14.1)

View Source

Used to define an argument.

Usually these are defined using Absinthe.Schema.Notation.arg/2

[](#summary)Summary

Types

t()

Argument configuration

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/argument.ex#L21)

```
@type t() :: %Absinthe.Type.Argument{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  default_value: any(),
  definition: module(),
  deprecation: Absinthe.Type.Deprecation.t() | nil,
  description: binary() | nil,
  identifier: term(),
  name: binary(),
  type: Absinthe.Type.identifier_t()
}
```

Argument configuration

- :name - The name of the argument, usually assigned automatically using Absinthe.Schema.Notation.arg/2.
- :type - The type values the argument accepts/will coerce to.
- :deprecation - Deprecation information for an argument, usually set-up using Absinthe.Schema.Notation.deprecate/1.
- :description - Description of an argument, useful for introspection.

The private and reference fields are for internal use.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
