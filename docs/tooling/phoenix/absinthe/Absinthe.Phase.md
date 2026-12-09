---
url: https://absinthe.hexdocs.pm/Absinthe.Phase.html
title: Absinthe.Phase — absinthe v1.14.1
words: 176
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Phase behaviour (absinthe v1.14.1)

View Source

Behaviour for Absinthe Phases.

A phase takes an Absinthe.Blueprint document and returns another blueprint document. All validation, resolution, and result building happens via phases. See Absinthe.Pipeline for information on how to run phases. See the code under this namespace for information on individual phases.

[](#summary)Summary

Types

config\t()

result\t()

t()

Callbacks

run(any, any)

Functions

any\invalid?(nodes)

put\error(node, error)

[](#types)Types

[](#t:config_t/0)

config\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L12)

```
@type config_t() :: t() | {t(), list()}
```

[](#t:result_t/0)

result\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L13)

```
@type result_t() ::
  {:ok, any()}
  | {:jump, any(), t()}
  | {:insert, any(), config_t() | [config_t()]}
  | {:replace, any(), config_t() | [config_t()]}
  | {:error, any()}
  | {:record_phases, any(), (any(), any() -> any())}
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L11)

```
@type t() :: module()
```

[](#callbacks)Callbacks

[](#c:run/2)

run(any, any)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L72)

```
@callback run(any(), any()) :: result_t()
```

[](#functions)Functions

[](#any_invalid?/1)

any\_invalid?(nodes)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L68)

[](#put_error/2)

put\_error(node, error)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/phase.ex#L64)

```
@spec put_error(Absinthe.Blueprint.node_t(), Absinthe.Phase.Error.t()) ::
  Absinthe.Blueprint.node_t()
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
