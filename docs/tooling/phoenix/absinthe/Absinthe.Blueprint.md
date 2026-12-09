---
url: https://absinthe.hexdocs.pm/Absinthe.Blueprint.html
title: Absinthe.Blueprint — absinthe v1.14.1
words: 411
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Blueprint (absinthe v1.14.1)

View Source

Represents the graphql document to be executed.

Please see the code itself for more information on individual blueprint sub modules.

[](#summary)Summary

Types

flags\t()

node\t()

result\t()

t()

use\t()

Functions

add\field(blueprint, type\def\name, new\field)

current\operation(blueprint)

Get the currently selected operation.

extend\fields(blueprint, ext\blueprint)

Append the given field or fields to the given type

find(blueprint, fun)

find\field(map, name)

flagged?(node, flag)

Determine whether a flag has been set on a node.

fragment(blueprint, name)

postwalk(blueprint, fun)

See Absinthe.Blueprint.Transform.postwalk/2.

postwalk(blueprint, acc, fun)

See Absinthe.Blueprint.Transform.postwalk/3.

prewalk(blueprint, fun)

See Absinthe.Blueprint.Transform.prewalk/2.

prewalk(blueprint, acc, fun)

See Absinthe.Blueprint.Transform.prewalk/3.

put\flag(node, flag, mod)

Add a flag to a node.

types\by\name(blueprint)

Index the types by their name

update\current(blueprint, change)

Update the current operation.

[](#types)Types

[](#t:flags_t/0)

flags\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L67)

```
@type flags_t() :: %{required(atom()) => module()}
```

[](#t:node_t/0)

node\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L55)

```
@type node_t() ::
  t()
  | Absinthe.Blueprint.Directive.t()
  | Absinthe.Blueprint.Document.t()
  | Absinthe.Blueprint.Schema.t()
  | Absinthe.Blueprint.Input.t()
  | Absinthe.Blueprint.TypeReference.t()
```

[](#t:result_t/0)

result\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L49)

```
@type result_t() :: %{
  optional(:data) => term(),
  optional(:errors) => [term()],
  optional(:extensions) => term()
}
```

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L29)

```
@type t() :: %Absinthe.Blueprint{
  adapter: nil | Absinthe.Adapter.t(),
  directives: [Absinthe.Blueprint.Schema.DirectiveDefinition.t()],
  errors: [Absinthe.Phase.Error.t()],
  execution: Absinthe.Blueprint.Execution.t(),
  flags: flags_t(),
  fragments: [Absinthe.Blueprint.Document.Fragment.Named.t()],
  initial_phases: [Absinthe.Phase.t()] | {module(), atom(), list()},
  input: nil | Absinthe.Language.Document.t(),
  name: nil | String.t(),
  operations: [Absinthe.Blueprint.Document.Operation.t()],
  prototype_schema: nil | Absinthe.Schema.t(),
  result: result_t(),
  schema: nil | Absinthe.Schema.t(),
  schema_definitions: [Absinthe.Blueprint.Schema.SchemaDefinition.t()],
  source: nil | String.t() | Absinthe.Language.Source.t(),
  telemetry: map()
}
```

[](#t:use_t/0)

use\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L63)

```
@type use_t() ::
  Absinthe.Blueprint.Document.Fragment.Named.Use.t()
  | Absinthe.Blueprint.Input.Variable.Use.t()
```

[](#functions)Functions

[](#add_field/3)

add\field(blueprint, type\def\name, new\field)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L181)

[](#current_operation/1)

current\_operation(blueprint)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L130)

```
@spec current_operation(t()) :: nil | Absinthe.Blueprint.Document.Operation.t()
```

Get the currently selected operation.

[](#extend_fields/2)

extend\fields(blueprint, ext\blueprint)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L155)

Append the given field or fields to the given type

[](#find/2)

find(blueprint, fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L74)

[](#find_field/2)

find\_field(map, name)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L199)

[](#flagged?/2)

flagged?(node, flag)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L122)

```
@spec flagged?(node_t(), atom()) :: boolean()
```

Determine whether a flag has been set on a node.

[](#fragment/2)

fragment(blueprint, name)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L106)

```
@spec fragment(t(), String.t()) ::
  nil | Absinthe.Blueprint.Document.Fragment.Named.t()
```

[](#postwalk/2)

postwalk(blueprint, fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L71)

See Absinthe.Blueprint.Transform.postwalk/2.

[](#postwalk/3)

postwalk(blueprint, acc, fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L72)

See Absinthe.Blueprint.Transform.postwalk/3.

[](#prewalk/2)

prewalk(blueprint, fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L69)

See Absinthe.Blueprint.Transform.prewalk/2.

[](#prewalk/3)

prewalk(blueprint, acc, fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L70)

See Absinthe.Blueprint.Transform.prewalk/3.

[](#put_flag/3)

put\_flag(node, flag, mod)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L114)

```
@spec put_flag(node_t(), atom(), module()) :: node_t()
```

Add a flag to a node.

[](#typesbyname/1)

types\by\name(blueprint)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L206)

Index the types by their name

[](#update_current/2)

update\_current(blueprint, change)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/blueprint.ex#L139)

```
@spec update_current(t(), (Absinthe.Blueprint.Document.Operation.t() ->
                       Absinthe.Blueprint.Document.Operation.t())) :: t()
```

Update the current operation.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
