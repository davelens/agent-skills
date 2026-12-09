---
url: https://absinthe.hexdocs.pm/Absinthe.Test.html
title: Absinthe.Test — absinthe v1.14.1
words: 150
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Test (absinthe v1.14.1)

View Source

[](#summary)Summary

Functions

prime(schema\_name)

Run the introspection query on a schema.

[](#functions)Functions

[](#prime/1)

prime(schema\_name)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/test.ex#L21)

Run the introspection query on a schema.

In your test_helper.exs file add

```
Absinthe.Test.prime(MyApp.Schema)
```

[](#prime/1-explanation)Explanation

In the test environment mix loads code lazily, which means that it isn't until the first GraphQL query in your test suite runs that Absinthe's code base is actually loaded. Absinthe is a lot of code, and so this can take several milliseconds. This can be a problem for tests using message passing that expect messages to happen within a certain amount of time.

By running the introspection query on your schema this function will cause mix to load the majority of the Absinthe code base.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
