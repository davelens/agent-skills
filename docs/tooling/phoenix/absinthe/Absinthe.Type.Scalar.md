---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Scalar.html
title: Absinthe.Type.Scalar — absinthe v1.14.1
words: 462
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Scalar (absinthe v1.14.1)

View Source

Represents a primitive value.

GraphQL responses take the form of a hierarchical tree; the leaves on these trees are scalars.

Also see Absinthe.Type.Object.

[](#module-built-in-scalars)Built-In Scalars

The following built-in scalar types are defined:

- :boolean - Represents true or false. See the GraphQL Specification.
- :float - Represents signed double-precision fractional values as specified by IEEE 754. See the GraphQL Specification.
- :id - Represents a unique identifier, often used to refetch an object or as key for a cache. The ID type is serialized in the same way as a String; however, it is not intended to be human-readable. See the GraphQL Specification.
- :integer - Represents non-fractional signed whole numeric value. By default it is not compliant with the GraphQl Specification, it can represent values between -(2^53 - 1) and 2^53 - 1 as specified by IEEE 754. To use the GraphQl compliant Int, representing values between -2^31 and 2^31 - 1, in your schema use Absinthe.Schema, usespeccompliantint_scalar: true.
- :string - Represents textual data, represented as UTF-8 character sequences. The String type is most often used by GraphQL to represent free-form human-readable text. See the GraphQL Specification.

[](#module-built-in-custom-types)Built-in custom types

Note that absinthe includes a few generic extra scalar types in Absinthe.Type.Custom, these are not part of the GraphQL spec thus they must be explicitly imported. Consider using them before implementing a custom type.

[](#module-example)Example

Supporting ISO8601 week date format, using Timex:

```
scalar :iso_week_date do
  description "ISO8601 week date (ex: 2022-W42-2)"
  parse &Timex.parse(&1, "{YYYY}-W{Wiso}-{WDmon}")
  serialize &Timex.format!(&1, "{YYYY}-W{Wiso}-{WDmon}")
end
```

[](#summary)Summary

Types

t()

A defined scalar type.

value\t()

The internal, canonical representation of a scalar value

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

parse(type, value, context \\\\ %{})

serialize(type, value)

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/scalar.ex#L74)

```
@type t() :: %Absinthe.Type.Scalar{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  identifier: atom(),
  name: binary(),
  open_ended: term(),
  parse: term(),
  serialize: term()
}
```

A defined scalar type.

Note new scalars should be defined using Absinthe.Schema.Notation.scalar.

- :name - The name of scalar. Should be a TitleCased binary. Set Automatically by Absinthe.Schema.Notation.scalar.
- :description - A nice description for introspection.
- :serialize - A function used to convert a value to a form suitable for JSON serialization
- :parse - A function used to convert the raw, incoming form of a scalar to the canonical internal format.

The :private and :reference keys are for internal use.

[](#t:value_t/0)

value\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/scalar.ex#L94)

```
@type value_t() :: any()
```

The internal, canonical representation of a scalar value

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/scalar.ex#L41)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#parse/3)

parse(type, value, context \\\\ %{})

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/scalar.ex#L52)

[](#serialize/2)

serialize(type, value)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/scalar.ex#L48)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
