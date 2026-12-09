---
url: https://absinthe.hexdocs.pm/Absinthe.Type.Enum.html
title: Absinthe.Type.Enum — absinthe v1.14.1
words: 393
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Type.Enum (absinthe v1.14.1)

View Source

Used to define an enum type, a special scalar that can only have a defined set of values.

See the t type below for details and examples.

[](#module-examples)Examples

Given a type defined as the following (see Absinthe.Schema.Notation):

```
@desc "The selected color channel"
enum :color_channel do
  value :red, as: :r, description: "Color Red"
  value :green, as: :g, description: "Color Green"
  value :blue, as: :b, description: "Color Blue"
  value :alpha, as: :a, deprecate: "We no longer support opacity settings", description: "Alpha Channel"
end
```

The "ColorChannel" type (referred inside Absinthe as :color_channel) is an Enum type, with values with names "red", "green", "blue", and "alpha" that map to internal, raw values :r, :g, :b, and :a. The alpha color channel is deprecated, just as fields and arguments can be.

You can omit the raw value if you'd like it to be the same as the identifier. For instance, in this example the value is automatically set to :red:

```
enum :color_channel do
  description "The selected color channel"

  value :red, description: "Color Red"
  value :green, description: "Color Green"
  value :blue, description: "Color Blue"
  value :alpha, deprecate: "We no longer support opacity settings", description: "Alpha Channel"
end
```

If you really want to use a shorthand, skipping support for descriptions, custom raw values, and deprecation, you can just provide a list of atoms:

```
enum :color_channel, values: [:red, :green, :blue, :alpha]
```

Keep in mind that writing a terse definition that skips descriptions and deprecations today may hamper tooling that relies on introspection tomorrow.

[](#summary)Summary

Types

t()

A defined enum type.

Functions

kind()

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/enum.ex#L70)

```
@type t() :: %Absinthe.Type.Enum{
  __private__: Keyword.t(),
  __reference__: Absinthe.Type.Reference.t(),
  definition: module(),
  description: binary(),
  identifier: atom(),
  name: binary(),
  values: %{required(binary()) => Absinthe.Type.Enum.Value.t()},
  values_by_internal_value: term(),
  values_by_name: term()
}
```

A defined enum type.

Should be defined using Absinthe.Schema.Notation.enum/2.

- :name - The name of the enum type. Should be a TitleCased binary. Set automatically.
- :description - A nice description for introspection.
- :values - The enum values, usually provided using the Absinthe.Schema.Notation.values/1 or Absinthe.Schema.Notation.value/1 macro.

The private and :reference fields are for internal use.

[](#functions)Functions

[](#kind/0)

kind()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/type/enum.ex#L54)

Callback implementation for c:Absinthe.Introspection.TypeKind.kind/0.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
