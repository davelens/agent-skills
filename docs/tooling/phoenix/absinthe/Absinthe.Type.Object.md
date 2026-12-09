---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Object.html
title: Absinthe.Type.Object — absinthe v1.14.1
words: 415
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Object (absinthe v1.14.1)

View Source

Represents a non-leaf node in a GraphQL tree of information.

Objects represent a list of named fields, each of which yield a value of a specific type. Object values are serialized as unordered maps, where the queried field names (or aliases) are the keys and the result of evaluating the field is the value.

Also see Absinthe.Type.Scalar.

[](#module-examples)Examples

Given a type defined as the following (see Absinthe.Schema.Notation.object/3):

```
@desc "A person"
object :person do
  field :name, :string
  field :age, :integer
  field :best_friend, :person
  field :pets, list_of(:pet)
end
```

The "Person" type (referred inside Absinthe as :person) is an object, with fields that use Absinthe.Type.Scalar types (namely :name and :age), and other Absinthe.Type.Object types (:best_friend and :pets, assuming :pet is an object).

Given we have a query that supports getting a person by name (see Absinthe.Schema), and a query document like the following:

```
{
  person(name: "Joe") {
    name
    best_friend {
      name
      age
    }
    pets {
      breed
    }
  }
}
```

We could get a result like this:

```
%{
  data: %{
    "person" => %{
      "best_friend" => %{
        "name" => "Jill",
        "age" => 29
      },
      "pets" => [
        %{"breed" => "Wyvern"},
        %{"breed" => "Royal Griffon"}
      ]
    }
  }
}
```

[](#summary)Summary

Types

t()

A defined object type.

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/object.ex#L86)

```
@type t() :: %Absinthe.Type.Object{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  fields: map(),
  identifier: atom(),
  interfaces: [Absinthe.Type.Interface.t()],
  is_type_of: term(),
  name: binary()
}
```

A defined object type.

Note new object types (with the exception of the root-level query, mutation, and subscription) should be defined using Absinthe.Schema.Notation.object/3.

- :name - The name of the object type. Should be a TitleCased binary. Set automatically.
- :description - A nice description for introspection.
- :fields - A map of Absinthe.Type.Field structs. Usually built via Absinthe.Schema.Notation.field/4.
- :interfaces - A list of interfaces that this type guarantees to implement. See Absinthe.Type.Interface.
- :istypeof - A function used to identify whether a resolved object belongs to this defined type. For use with :interfaces entry and Absinthe.Type.Interface. This function will be passed one argument; the object whose type needs to be identified, and should return true when the object matches this type.

The private and :reference keys are for internal use.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/object.ex#L70)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
