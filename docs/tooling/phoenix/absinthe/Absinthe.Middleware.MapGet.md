---
url: https://absinthe.hexdocs.pm/Absinthe.Middleware.MapGet.html
title: Absinthe.Middleware.MapGet — absinthe v1.14.1
words: 102
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Middleware.MapGet (absinthe v1.14.1)

View Source

This is the default middleware. It assumes the the object it receives is a map and uses Map.get/2 to get the value for this field. If this field is already marked as resolved, then this middleware does not touch it.

If you want to replace this middleware you should use Absinthe.Schema.replacedefault/4

[](#summary)Summary

Functions

call(res, key)

Callback implementation for Absinthe.Middleware.call/2.

[](#functions)Functions

[](#call/2)

call(res, key)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/middleware/map_get.ex#L13)

Callback implementation for Absinthe.Middleware.call/2.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
