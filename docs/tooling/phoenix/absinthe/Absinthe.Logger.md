---
url: https://absinthe.hexdocs.pm/Absinthe.Logger.html
title: Absinthe.Logger — absinthe v1.14.1
words: 226
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Logger (absinthe v1.14.1)

View Source

Handles logging of Absinthe-specific events.

[](#module-variable-filtering)Variable filtering

Absinthe can filter out sensitive information like tokens and passwords during logging. They are replaced by "[FILTERED]".

Use the :filter_variables configuration setting for this module. For example:

```
config :absinthe, Absinthe.Logger,
  filter_variables: ["token", "password", "secret"]
```

With the configuration above, Absinthe will filter any variable whose name includes the terms token, password, or secret. The match is case sensitive.

Note that filtering only applies to GraphQL variables - the query itself is logged before any parsing happens.

The default is ["token", "password"].

[](#module-pipeline-display)Pipeline display

Absinthe can optionally display the list of pipeline phases for each processed document when logging. To enable this feature, set the :pipeline configuration option for this module:

```
config :absinthe, Absinthe.Logger,
  pipeline: true
```

The default is false.

[](#module-disabling)Disabling

To disable Absinthe logging, set the :log configuration option to false:

```
config :absinthe,
  log: false
```

The default is true.

[](#summary)Summary

Functions

log\run(level, arg)

Log a document being processed.

[](#functions)Functions

[](#log_run/2)

log\_run(level, arg)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/logger.ex#L60)

```
@spec log_run(
  level :: Logger.level(),
  {doc :: Absinthe.Pipeline.data_t(), schema :: Absinthe.Schema.t(),
   pipeline :: Absinthe.Pipeline.t(), opts :: Keyword.t()}
) :: :ok
```

Log a document being processed.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
