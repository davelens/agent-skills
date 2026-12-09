---
url: https://absinthe.hexdocs.pm/Absinthe.Blueprint.Execution.html
title: Absinthe.Blueprint.Execution — absinthe v1.14.1
words: 271
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Blueprint.Execution (absinthe v1.14.1)

View Source

Blueprint Execution Data

The %Absinthe.Blueprint.Execution{} struct holds on to the core values that drive a document's execution.

Here's how the execution flow works. Given a document like:

```
{
  posts {
    title
    author { name }
  }
}
```

After all the validation happens, and we're actually going to execute this document, an %Execution{} struct is created. This struct is passed to each plugin's before_resolution callback, so that plugins can set initial values in the accumulator or context.

Then the resolution phase walks the document until it hits the posts field. To resolve the posts field, an %Absinthe.Resolution{} struct is created from the %Execution{} struct. This resolution struct powers the normal middleware resolution process. When a field has resolved, the :acc, :context, and :field_cache values within the resolution struct are pulled out and used to update the execution.

[](#summary)Summary

Types

acc()

node\t()

t()

Functions

get(bp\_root, operation)

get\result(execution, operation)

get\result(map, \, \)

update(resolution, result, context, acc)

[](#types)Types

[](#t:acc/0)

acc()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L33)

```
@type acc() :: map()
```

[](#t:node_t/0)

node\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L57)

```
@type node_t() ::
  Absinthe.Blueprint.Result.Object
  | Absinthe.Blueprint.Result.List
  | Absinthe.Blueprint.Result.Leaf
  | Absinthe.Blueprint.Result.Pending
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L49)

```
@type t() :: %Absinthe.Blueprint.Execution{
  acc: acc(),
  adapter: term(),
  context: term(),
  fields_cache: term(),
  fragments: term(),
  pending: [{reference(), Absinthe.Resolution.t()}],
  resolved: %{optional(reference()) => node_t()},
  result: nil | Absinthe.Blueprint.Result.Object.t(),
  root_value: term(),
  schema: term(),
  validation_errors: [Absinthe.Phase.Error.t()]
}
```

[](#functions)Functions

[](#get/2)

get(bp\_root, operation)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L63)

[](#get_result/2)

get\_result(execution, operation)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L82)

[](#get_result/3)

get\result(map, \, \_)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L89)

[](#update/4)

update(resolution, result, context, acc)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint/execution.ex#L93)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
