---
url: https://absinthe.hexdocs.pm/variables.html
title: Using Document Variables — absinthe v1.14.1
words: 172
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Using Document Variables

View Source

GraphQL supports query documents that declare variables that can be accepted to fill-in values. This is a useful mechanism for reusing GraphQL documents---instead of attempting to interpolate values yourself.

- To support variables, simply define them for your query document as the specification expects, and pass in a variables option to Absinthe.run.
- If you're using absinthe\plug, variables are passed in for you automatically after being parsed from the query parameters or POST body.

Here's an example of defining a non-nullable variable, id, in a document and then executing the document with a value for the variable:

```
"""
query GetItem($id: ID!) {
  item(id: $id) {
    name
  }
}
"""
|> Absinthe.run(MyAppWeb.Schema, variables: %{"id" => "bar"})

# Result
{:ok, %{data: %{"item" => %{"name" => "Bar"}}}}
```

← Previous Page Importing Fields

Next Page → Schema Introspection

Hex Package Hex Preview (current file) Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
