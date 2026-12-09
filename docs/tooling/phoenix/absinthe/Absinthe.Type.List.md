---
url: https://absinthe.hexdocs.pm/Absinthe.Type.List.html
title: Absinthe.Type.List — absinthe v1.14.1
words: 130
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.List (absinthe v1.14.1)

View Source

A wrapping type which declares the type of each item in the list.

[](#module-examples)Examples

Given a type, :item, to declare the type of a field/argument as a list of :item-typed values, you could do:

```
type: %Absinthe.Type.List{of_type: :item}
```

But normally this would be done using Absinthe.Schema.Notation.listof/1.

```
type: list_of(:item)
```

[](#summary)Summary

Types

t()

A defined list type.

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/list.ex#L30)

```
@type t() :: %Absinthe.Type.List{of_type: Absinthe.Type.t()}
```

A defined list type.

\## Options

- :of_type - The underlying, wrapped type.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/list.ex#L21)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
