---
url: https://absinthe.hexdocs.pm/Absinthe.Type.NonNull.html
title: Absinthe.Type.NonNull — absinthe v1.14.1
words: 212
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.NonNull (absinthe v1.14.1)

View Source

A type that wraps an underlying type, acting identically to that type but adding a non-null constraint.

By default, all types in GraphQL are nullable. To declare a type that disallows null, wrap it in a Absinthe.Type.NonNull struct.

Adding non\null/1 to a type is a breaking change, removing it is not. Client documents that specify non null on a variable eg query ($id: ID!) are allowed to be passed to arguments which allow null. If the argument however is non\null, then the variable type MUST be non null as well.

[](#module-examples)Examples

Given a type, :item, to declare it as non-null, you could do the following:

```
type: %Absinthe.Type.NonNull{of_type: :item}
```

But normally this would be done using Absinthe.Schema.Notation.nonnull/1.

```
type: non_null(:item)
```

[](#summary)Summary

Types

t()

A defined non-null type.

t(x)

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/non_null.ex#L39)

```
@type t() :: %Absinthe.Type.NonNull{of_type: Absinthe.Type.nullable_t()}
```

A defined non-null type.

[](#t:t/0-options)Options

- :of_type -- the underlying type to wrap

[](#t:t/1)

t(x)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/non_null.ex#L40)

```
@type t(x) :: %Absinthe.Type.NonNull{of_type: x}
```

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/non_null.ex#L28)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
