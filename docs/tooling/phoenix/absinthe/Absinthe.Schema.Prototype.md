---
url: https://absinthe.hexdocs.pm/Absinthe.Schema.Prototype.html
title: Absinthe.Schema.Prototype — absinthe v1.14.1
words: 173
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Schema.Prototype (absinthe v1.14.1)

View Source

Provides the directives available for SDL schema definitions.

By default, the only directive provided is @deprecated, which supports a reason argument (of GraphQL type String). This can be used to mark a field

To add additional schema directives, define your own prototype schema, e.g.:

```
defmodule MyAppWeb.SchemaPrototype do
  use Absinthe.Schema.Prototype

  directive :feature do
    arg :name, non_null(:string)
    on [:interface]
    # Define `expand`, etc.
  end

  # More directives...
end
```

Then, set it as the prototype for your schema:

```
defmodule MyAppWeb.Schema do
  use Absinthe.Schema

  @prototype_schema MyAppWeb.SchemaPrototype

  # Use `import_sdl`, etc...
end
```

[](#summary)Summary

Functions

expand\deprecate(arguments, node)

Add a deprecation (with an optional reason) to a node.

pipeline(pipeline)

[](#functions)Functions

[](#expand_deprecate/2)

expand\_deprecate(arguments, node)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/prototype.ex#L37)

```
@spec expand_deprecate(
  arguments :: %{optional(:reason) => String.t()},
  node :: Absinthe.Blueprint.node_t()
) :: Absinthe.Blueprint.node_t()
```

Add a deprecation (with an optional reason) to a node.

[](#pipeline/1)

pipeline(pipeline)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/prototype.ex#L37)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
