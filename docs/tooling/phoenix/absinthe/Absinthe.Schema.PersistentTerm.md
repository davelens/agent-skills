---
url: https://absinthe.hexdocs.pm/Absinthe.Schema.PersistentTerm.html
title: Absinthe.Schema.PersistentTerm — absinthe v1.14.1
words: 198
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Schema.PersistentTerm (absinthe v1.14.1)

View Source

Experimental: Persistent Term based Schema Backend

By default, Absinthe schemas are stored in a generated module. If your schema is called MyAppWeb.Schema, Absinthe creates a MyAppWeb.Schema.Compiled module containing the structs and other data that Absinthe needs at runtime to execute GraphQL operations against that schema.

OTP introduced the :persistent_term module to provide many of the same performance benefits of using compiled modules, without the downsides associated with manipulating complex structures at compile time.

This module is an experimental effort at using the :persistent_term module as an Absinthe schema backend. This module has been tested against against the entire Absinthe test suite and shown to perform perhaps even better than the compiled module.

To use:

In your schema module:

```
use Absinthe.Schema
@schema_provider Absinthe.Schema.PersistentTerm
```

In your application's supervision tree, prior to anywhere where you'd use the schema:

```
{Absinthe.Schema, MyAppWeb.Schema}
```

where MyAppWeb.Schema is the name of your schema.

[](#summary)Summary

Functions

pipeline(pipeline)

Callback implementation for Absinthe.Schema.Provider.pipeline/1.

[](#functions)Functions

[](#pipeline/1)

pipeline(pipeline)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/schema/persistent_term.ex#L39)

Callback implementation for Absinthe.Schema.Provider.pipeline/1.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
