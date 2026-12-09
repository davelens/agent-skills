---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Interface.html
title: Absinthe.Type.Interface — absinthe v1.14.1
words: 365
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Interface (absinthe v1.14.1)

View Source

A defined interface type that represent a list of named fields and their arguments.

Fields on an interface have the same rules as fields on an Absinthe.Type.Object.

If an Absinthe.Type.Object lists an interface in its :interfaces entry, it guarantees that it defines the same fields and arguments that the interface does.

Because sometimes it's for the interface to determine the implementing type of a resolved object, you must either:

- Provide a :resolve_type function on the interface
- Provide a :istypeof function on each implementing type

```
interface :named_entity do
  field :name, :string
  resolve_type fn
    %{age: _}, _ -> :person
    %{employee_count: _}, _ -> :business
    _, _ -> nil
  end
end

object :person do
  field :name, :string
  field :age, :string

  interface :named_entity
end

object :business do
  field :name, :string
  field :employee_count, :integer

  interface :named_entity
end
```

[](#summary)Summary

Types

t()

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[resolve\type(type, obj, env, opts \\\\ \[lookup: true\])](#resolvetype/4)

type\resolvable?(schema, iface)

Whether the interface (or implementors) are correctly configured to resolve objects.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/interface.ex#L61)

```
@type t() :: %Absinthe.Type.Interface{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  fields: map(),
  identifier: atom(),
  interfaces: [t()],
  name: binary(),
  resolve_type: term()
}
```

- :name - The name of the interface type. Should be a TitleCased binary. Set automatically.
- :description - A nice description for introspection.
- :fields - A map of Absinthe.Type.Field structs. See Absinthe.Schema.Notation.field/4 and
- :args - A map of Absinthe.Type.Argument structs. See Absinthe.Schema.Notation.arg/2.
- :resolvetype - A function used to determine the implementing type of a resolved object. See also Absinthe.Type.Object's :istype_of.

The :resolve_type function will be passed two arguments; the object whose type needs to be identified, and the Absinthe.Resolution struct providing the full resolution context.

The private and :reference keys are for internal use.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/interface.ex#L45)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#resolve_type/4)

resolve\_type(type, obj, env, opts \\\\ \[lookup: true])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/interface.ex#L86)

[](#type_resolvable?/2)

type\_resolvable?(schema, iface)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/interface.ex#L121)

```
@spec type_resolvable?(Absinthe.Schema.t(), t()) :: boolean()
```

Whether the interface (or implementors) are correctly configured to resolve objects.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
