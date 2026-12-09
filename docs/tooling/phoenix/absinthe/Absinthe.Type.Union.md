---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Union.html
title: Absinthe.Type.Union — absinthe v1.14.1
words: 267
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Union (absinthe v1.14.1)

View Source

A unions is an abstract type made up of multiple possible concrete types.

No common fields are declared in a union. Compare to Absinthe.Type.Interface.

Because it's necessary for the union to determine the concrete type of a resolved object, you must either:

- Provide a :resolve_type function on the union
- Provide a :istypeof function on each possible concrete type

```
union :search_result do
  description "A search result"

  types [:person, :business]
  resolve_type fn
    %Person{}, _ -> :person
    %Business{}, _ -> :business
  end
end
```

[](#summary)Summary

Types

t()

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/union.ex#L41)

```
@type t() :: %Absinthe.Type.Union{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  fields: map(),
  identifier: atom(),
  name: binary(),
  resolve_type: term(),
  types: [Absinthe.Type.identifier_t()]
}
```

- :name - The name of the union type. Should be a TitleCased binary. Set automatically.
- :description - A nice description for introspection.
- :types - The list of possible types.
- :resolvetype - A function used to determine the concrete type of a resolved object. See also Absinthe.Type.Object's :istypeof. Either resolvetype is specified in the union type, or every object type in the union must specify istypeof

The :resolve_type function will be passed two arguments; the object whose type needs to be identified, and the Absinthe.Resolution struct providing the full resolution context.

The private and :reference keys are for internal use.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/union.ex#L26)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
