---
url: https://absinthe.hexdocs.pm/Absinthe.Utils.html
title: Absinthe.Utils — absinthe v1.14.1
words: 125
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Utils (absinthe v1.14.1)

View Source

[](#summary)Summary

Functions

[camelize(word, opts \\\\ \[\])](#camelize/2)

Camelize a word, respecting underscore prefixes.

placement\docs(list)

[](#functions)Functions

[](#camelize/2)

camelize(word, opts \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/utils.ex#L38)

```
@spec camelize(binary(), Keyword.t()) :: binary()
```

Camelize a word, respecting underscore prefixes.

[](#camelize/2-examples)Examples

With an uppercase first letter:

```
iex> camelize("foo_bar")
"FooBar"
iex> camelize("foo")
"Foo"
iex> camelize("__foo_bar")
"__FooBar"
iex> camelize("__foo")
"__Foo"
iex> camelize("_foo")
"_Foo"
```

With a lowercase first letter:

```
iex> camelize("foo_bar", lower: true)
"fooBar"
iex> camelize("foo", lower: true)
"foo"
iex> camelize("__foo_bar", lower: true)
"__fooBar"
iex> camelize("__foo", lower: true)
"__foo"
iex> camelize("_foo", lower: true)
"_foo"
```

[](#placement_docs/1)

placement\_docs(list)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/utils.ex#L149)

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
