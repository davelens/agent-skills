---
url: https://absinthe.hexdocs.pm/Absinthe.Phase.Document.Validation.ExecutableDefinitions.html
title: Absinthe.Phase.Document.Validation.ExecutableDefinitions — absinthe v1.14.1
words: 167
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Phase.Document.Validation.ExecutableDefinitions (absinthe v1.14.1)

View Source

Implements GraphQL spec §5.1.1 "Executable Definitions": a document submitted for execution must contain only OperationDefinition and FragmentDefinition. Any TypeSystemDefinition or TypeSystemExtension is invalid for execution and is rejected here.

Runs between Phase.Parse and Phase.Blueprint in the for_document pipeline.

[](#summary)Summary

Functions

flag\invalid(node)

flag\invalid(node, flag)

flag\invalid(node, flag, reason)

inherit\invalid(node, children, add\flag)

put\flag(node, flag)

[run(blueprint, options \\\\ \[\])](#run/2)

Callback implementation for Absinthe.Phase.run/2.

[](#functions)Functions

[](#flag_invalid/1)

flag\_invalid(node)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L10)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t()) :: Absinthe.Blueprint.node_t()
```

[](#flag_invalid/2)

flag\_invalid(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L10)

```
@spec flag_invalid(node :: Absinthe.Blueprint.node_t(), flag :: atom()) ::
  Absinthe.Blueprint.node_t()
```

[](#flag_invalid/3)

flag\_invalid(node, flag, reason)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L10)

```
@spec flag_invalid(
  node :: Absinthe.Blueprint.node_t(),
  flag :: atom(),
  reason :: String.t()
) ::
  Absinthe.Blueprint.node_t()
```

[](#inherit_invalid/3)

inherit\invalid(node, children, add\flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L10)

[](#put_flag/2)

put\_flag(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L10)

[](#run/2)

run(blueprint, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase/document/validation/executable_definitions.ex#L17)

```
@spec run(Absinthe.Blueprint.t(), Keyword.t()) :: Absinthe.Phase.result_t()
```

Callback implementation for Absinthe.Phase.run/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
