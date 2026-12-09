---
url: https://absinthe.hexdocs.pm/Absinthe.Adapter.StrictLanguageConventions.html
title: Absinthe.Adapter.StrictLanguageConventions — absinthe v1.14.1
words: 147
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Adapter.StrictLanguageConventions (absinthe v1.14.1)

View Source

Strict version of Absinthe.Adapter.LanguageConventions that will reject improperly formatted external names.

For example, this document:

```
{
  create_user(user_id: 2) {
    first_name
    last_name
  }
}
```

Would result in name-mismatch errors returned to the client.

The client should instead send the camelcase variant of the names:

```
{
  createUser(userId: 2) {
    firstName
    lastName
  }
}
```

See Absinthe.Adapter.LanguageConventions for more information.

[](#summary)Summary

Functions

to\external\name(internal\name, role)

Converts a snake\_case to camelCase

to\internal\name(external\name, role)

Converts a camelCase to snake\_case

[](#functions)Functions

[](#toexternalname/2)

to\external\name(internal\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/strictlanguageconventions.ex#L59)

Converts a snake\_case to camelCase

See Absinthe.Adapter.LanguageConventions.toexternalname/2

[](#tointernalname/2)

to\internal\name(external\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/strictlanguageconventions.ex#L43)

Converts a camelCase to snake\_case

Returns nil if the converted internal name does not match the converted external name.

See Absinthe.Adapter.LanguageConventions.tointernalname/2

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
