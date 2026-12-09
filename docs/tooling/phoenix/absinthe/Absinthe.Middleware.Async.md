---
url: https://absinthe.hexdocs.pm/Absinthe.Middleware.Async.html
title: Absinthe.Middleware.Async — absinthe v1.14.1
words: 197
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Middleware.Async (absinthe v1.14.1)

View Source

This plugin enables asynchronous execution of a field.

See also Absinthe.Resolution.Helpers.async/1

Example Usage:

Using the Absinthe.Resolution.Helpers.async/1 helper function:

```
field :time_consuming, :thing do
  resolve fn _, _, _ ->
    async(fn ->
      {:ok, long_time_consuming_function()}
    end)
  end
end
```

Using the bare plugin API

```
field :time_consuming, :thing do
  resolve fn _, _, _ ->
    task = Task.async(fn ->
      {:ok, long_time_consuming_function()}
    end)
    {:middleware, Elixir.Absinthe.Middleware.Async, task}
  end
end
```

This module also serves as an example for how to build middleware that uses the resolution callbacks.

See the source code and associated comments for further details.

[](#summary)Summary

Functions

after\resolution(exec)

Callback implementation for Absinthe.Plugin.afterresolution/1.

async(fun)

See OpentelemetryProcessPropagator.Task.async/1.

before\resolution(exec)

Callback implementation for Absinthe.Plugin.beforeresolution/1.

call(res, task)

Callback implementation for Absinthe.Middleware.call/2.

pipeline(pipeline, exec)

Callback implementation for Absinthe.Plugin.pipeline/2.

[](#functions)Functions

[](#after_resolution/1)

after\_resolution(exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/async.ex#L100)

Callback implementation for Absinthe.Plugin.afterresolution/1.

[](#async/1)

async(fun)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/async.ex#L117)

```
@spec async((-> any())) :: Task.t()
```

See OpentelemetryProcessPropagator.Task.async/1.

[](#before_resolution/1)

before\_resolution(exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/async.ex#L95)

Callback implementation for Absinthe.Plugin.beforeresolution/1.

[](#call/2)

call(res, task)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/async.ex#L53)

Callback implementation for Absinthe.Middleware.call/2.

[](#pipeline/2)

pipeline(pipeline, exec)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/async.ex#L104)

Callback implementation for Absinthe.Plugin.pipeline/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
