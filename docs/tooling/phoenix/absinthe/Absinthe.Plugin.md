---
url: https://absinthe.hexdocs.pm/Absinthe.Plugin.html
title: Absinthe.Plugin — absinthe v1.14.1
words: 271
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Plugin behaviour (absinthe v1.14.1)

View Source

Plugin Behaviour

Plugins are an additional set of callbacks that can be used by module based middleware to run actions before and after resolution, as well as add additional phases to run after resolution

[](#summary)Summary

Types

t()

Callbacks

after\resolution(execution)

callback to do something with the resolution accumulator after resolution.

before\resolution(execution)

callback to setup the resolution accumulator prior to resolution.

pipeline(next\_pipeline, execution)

callback used to specify additional phases to run.

Functions

defaults()

Returns the list of default plugins.

[](#types)Types

[](#t:t/0)

t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/plugin.ex#L10)

```
@type t() :: module()
```

[](#callbacks)Callbacks

[](#c:after_resolution/1)

after\_resolution(execution)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/plugin.ex#L28)

```
@callback after_resolution(execution :: Absinthe.Blueprint.Execution.t()) ::
  Absinthe.Blueprint.Execution.t()
```

callback to do something with the resolution accumulator after resolution.

NOTE: This function is given the full accumulator. Namespacing is suggested to avoid conflicts.

[](#c:before_resolution/1)

before\_resolution(execution)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/plugin.ex#L18)

```
@callback before_resolution(execution :: Absinthe.Blueprint.Execution.t()) ::
  Absinthe.Blueprint.Execution.t()
```

callback to setup the resolution accumulator prior to resolution.

NOTE: This function is given the full accumulator. Namespacing is suggested to avoid conflicts.

[](#c:pipeline/2)

pipeline(next\_pipeline, execution)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/plugin.ex#L41)

```
@callback pipeline(
  next_pipeline :: Absinthe.Pipeline.t(),
  execution :: Absinthe.Blueprint.Execution.t()
) :: Absinthe.Pipeline.t()
```

callback used to specify additional phases to run.

Plugins may require additional resolution phases to be run. This function should use values set in the resolution accumulator to determine whether or not additional phases are required.

NOTE: This function is given the whole pipeline to be inserted after the current phase completes.

[](#functions)Functions

[](#defaults/0)

defaults()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/plugin.ex#L50)

Returns the list of default plugins.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
