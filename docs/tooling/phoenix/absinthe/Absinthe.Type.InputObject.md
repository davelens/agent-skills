---
url: https://absinthe.hexdocs.pm/Absinthe.Type.InputObject.html
title: Absinthe.Type.InputObject — absinthe v1.14.1
words: 199
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.InputObject (absinthe v1.14.1)

View Source

Defines a GraphQL input object

Input objects enable nested arguments to queries and mutations.

[](#module-example)Example

```
mutation do
  field :user, :user do
    arg :name, :string
    arg :contact, non_null(:contact)

    resolve &User.create/2
  end
end

input_object :contact do
  field :email, :string
end
```

This supports the following mutation:

```
mutation CreateUser {
  user(contact: {email: "foo@bar.com"}) {
    id
  }
}
```

[](#summary)Summary

Types

t()

Note new input object types should be defined using Absinthe.Schema.Notation.inputobject/3.

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/input_object.ex#L48)

```
@type t() :: %Absinthe.Type.InputObject{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  fields: map(),
  identifier: atom(),
  name: binary()
}
```

Note new input object types should be defined using Absinthe.Schema.Notation.inputobject/3.

- :name - The name of the input object type. Should be a TitleCased binary. Set automatically.
- :description - A nice description for introspection.
- :fields - A map of Absinthe.Type.Field structs. Usually built via Absinthe.Schema.Notation.field/4.

The private and :reference fields are for internal use.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/input_object.ex#L34)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
