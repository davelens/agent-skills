---
url: https://absinthe.hexdocs.pm/Absinthe.Adapter.LanguageConventions.html
title: Absinthe.Adapter.LanguageConventions — absinthe v1.14.1
words: 226
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Adapter.LanguageConventions (absinthe v1.14.1)

View Source

This defines an adapter that supports GraphQL query documents in their conventional (in JS) camelcase notation, while allowing the schema to be defined using conventional (in Elixir) underscore (snakecase) notation, and transforming the names as needed for lookups, results, and error messages.

For example, this document:

```
{
  myUser: createUser(userId: 2) {
    firstName
    lastName
  }
}
```

Would map to an internal schema that used the following names:

- create_user instead of createUser
- user_id instead of userId
- first_name instead of firstName
- last_name instead of lastName

Likewise, the result of executing this (camelcase) query document against our (snakecase) schema would have its names transformed back into camelcase on the way out:

```
%{
  data: %{
    "myUser" => %{
      "firstName" => "Joe",
      "lastName" => "Black"
    }
  }
}
```

Note variables are a client-facing concern (they may be provided as parameters), so variable names should match the convention of the query document (eg, camelCase).

[](#summary)Summary

Functions

to\external\name(internal\name, role)

Converts a snake\_case name to camelCase

to\internal\name(external\name, role)

Converts a camelCase to snake\_case

[](#functions)Functions

[](#toexternalname/2)

to\external\name(internal\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/language_conventions.ex#L67)

Converts a snake\_case name to camelCase

[](#tointernalname/2)

to\internal\name(external\_name, role)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/adapter/language_conventions.ex#L51)

Converts a camelCase to snake\_case

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
