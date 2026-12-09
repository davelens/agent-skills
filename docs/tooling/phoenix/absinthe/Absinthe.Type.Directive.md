---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Directive.html
title: Absinthe.Type.Directive — absinthe v1.14.1
words: 185
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Directive (absinthe v1.14.1)

View Source

Used by the GraphQL runtime as a way of modifying execution behavior.

Type system creators will usually not create these directly.

[](#summary)Summary

Types

location()

t()

A defined directive.

[](#types)Types

[](#t:location/0)

location()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/directive.ex#L36)

```
@type location() ::
  :query
  | :mutation
  | :field
  | :fragment_definition
  | :fragment_spread
  | :inline_fragment
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/directive.ex#L23)

```
@type t() :: %{
  name: binary(),
  description: binary(),
  identifier: atom(),
  args: map(),
  locations: [location()],
  expand: (map(), Absinthe.Blueprint.node_t() -> atom()),
  definition: module(),
  repeatable: boolean(),
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t()
}
```

A defined directive.

- :name - The name of the directive. Should be a lowercase binary. Set automatically.
- :description - A nice description for introspection.
- :args - A map of Absinthe.Type.Argument structs. See Absinthe.Schema.Notation.arg/2.
- :locations - A list of places the directives can be used.
- :repeatable - A directive may be defined as repeatable by including the “repeatable” keyword

The :reference key is for internal use.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
