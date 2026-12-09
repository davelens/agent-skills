---
url: https://absinthe.hexdocs.pm/Absinthe.Formatter.html
title: Absinthe.Formatter — absinthe v1.14.1
words: 118
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Formatter (absinthe v1.14.1)

View Source

Formatter task for graphql

Will format files with the extensions .graphql or .gql

[](#module-example)Example

```
Absinthe.Formatter.format("{ version }")
"{
  version
}
"
```

From Elixir 1.13 onwards the Absinthe.Formatter can be added to the formatter as a plugin:

```
# .formatter.exs
[
  # Define the desired plugins
  plugins: [Absinthe.Formatter],
  # Remember to update the inputs list to include the new extensions
  inputs: ["{mix,.formatter}.exs", "{config,lib,test}/**/*.{ex,exs}", "{lib,priv}/**/*.{gql,graphql}"]
]
```

[](#summary)Summary

Functions

features(opts)

[format(contents, opts \\\\ \[\])](#format/2)

[](#functions)Functions

[](#features/1)

features(opts)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/formatter.ex#L28)

[](#format/2)

format(contents, opts \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/formatter.ex#L32)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
