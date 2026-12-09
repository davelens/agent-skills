---
url: https://absinthe.hexdocs.pm/Absinthe.Adapter.Underscore.html
title: Absinthe.Adapter.Underscore — absinthe v1.14.1
words: 93
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Adapter.Underscore (absinthe v1.14.1)

View Source

Underscores external input and leaves external input alone. Unlike the Absinthe.Adapter.Passthrough this does not break introspection (because introspection relies on underscoring incoming introspection queries which we still do).

[](#summary)Summary

Functions

to\external\name(internal\name, role)

Callback implementation for Absinthe.Adapter.toexternalname/2.

to\internal\name(external\name, role)

Callback implementation for Absinthe.Adapter.tointernalname/2.

[](#functions)Functions

[](#toexternalname/2)

to\external\name(internal\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/underscore.ex#L25)

Callback implementation for Absinthe.Adapter.toexternalname/2.

[](#tointernalname/2)

to\internal\name(external\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/underscore.ex#L11)

Callback implementation for Absinthe.Adapter.tointernalname/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
