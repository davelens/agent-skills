---
url: https://absinthe.hexdocs.pm/Mix.Tasks.Absinthe.Schema.Sdl.html
title: mix absinthe.schema.sdl — absinthe v1.14.1
words: 112
---
Search documentation of absinthe

Default

Default In-browser search

Settings

mix absinthe.schema.sdl (absinthe v1.14.1)

View Source

Generate a schema.graphql file.

[](#module-usage)Usage

```
mix absinthe.schema.sdl [OPTIONS] [FILENAME]
```

[](#module-options)Options

- --schema - The name of the Absinthe.Schema module defining the schema to be generated. Default: As configured for :absinthe :schema

[](#module-examples)Examples

Write to default path ./schema.graphql using the :schema configured for the :absinthe application:

```
mix absinthe.schema.sdl
```

Write to path /path/to/schema.graphql using the MySchema schema

```
mix absinthe.schema.sdl --schema MySchema /path/to/schema.graphql
```

[](#summary)Summary

Functions

generate\schema(options)

parse\options(argv)

[](#functions)Functions

[](#generate_schema/1)

generate\_schema(options)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/mix/tasks/absinthe.schema.sdl.ex#L63)

[](#parse_options/1)

parse\_options(argv)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/mix/tasks/absinthe.schema.sdl.ex#L86)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
