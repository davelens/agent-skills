---
url: https://absinthe.hexdocs.pm/Absinthe.Complexity.html
title: Absinthe.Complexity — absinthe v1.14.1
words: 103
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Complexity (absinthe v1.14.1)

View Source

Extra metadata passed to aid complexity analysis functions, describing the current field's environment.

[](#summary)Summary

Types

t()

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/complexity.ex#L17)

```
@type t() :: %Absinthe.Complexity{
  context: map(),
  definition: Absinthe.Blueprint.node_t(),
  root_value: any(),
  schema: Absinthe.Schema.t()
}
```

- :definition - The Blueprint definition for this field.
- :context - The context passed to Absinthe.run.
- :root_value - The root value passed to Absinthe.run, if any.
- :schema - The current schema.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
