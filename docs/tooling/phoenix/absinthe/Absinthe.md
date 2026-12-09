---
url: https://absinthe.hexdocs.pm/Absinthe.html
title: Absinthe — absinthe v1.14.1
words: 457
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe (absinthe v1.14.1)

View Source

Documentation for the Absinthe package, a toolkit for building GraphQL APIs with Elixir.

For usage information, see the documentation, which includes guides, API information for important modules, and links to useful resources.

[](#summary)Summary

Types

pipeline\modifier\fun()

result\error\t()

result\selection\t()

result\t()

run\opts()

run\result()

Functions

[run(document, schema, options \\\\ \[\])](#run/3)

Evaluates a query document against a schema, with options.

[run!(input, schema, options \\\\ \[\])](#run!/3)

Evaluates a query document against a schema, without options.

[](#types)Types

[](#t:pipelinemodifierfun/0)

pipeline\modifier\fun()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L52)

```
@type pipeline_modifier_fun() :: (Absinthe.Pipeline.t(), Keyword.t() ->
                              Absinthe.Pipeline.t())
```

[](#t:resulterrort/0)

result\error\t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L43)

```
@type result_error_t() ::
  %{message: String.t()}
  | %{
      message: String.t(),
      locations: [%{line: pos_integer(), column: integer()}]
    }
```

[](#t:resultselectiont/0)

result\selection\t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L31)

```
@type result_selection_t() :: %{
  required(String.t()) =>
    nil
    | integer()
    | float()
    | boolean()
    | binary()
    | atom()
    | result_selection_t()
    | [result_selection_t()]
}
```

[](#t:result_t/0)

result\_t()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L47)

```
@type result_t() ::
  %{data: nil | result_selection_t()}
  | %{data: nil | result_selection_t(), errors: [result_error_t()]}
  | %{errors: [result_error_t()]}
```

[](#t:run_opts/0)

run\_opts()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L90)

```
@type run_opts() :: [
  context: %{},
  adapter: Absinthe.Adapter.t(),
  root_value: term(),
  operation_name: String.t(),
  analyze_complexity: boolean(),
  variables: %{optional(String.t()) => any()},
  max_complexity: non_neg_integer() | :infinity,
  pipeline_modifier: pipeline_modifier_fun()
]
```

[](#t:run_result/0)

run\_result()

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L101)

```
@type run_result() :: {:ok, result_t()} | {:error, String.t()}
```

[](#functions)Functions

[](#run/3)

run(document, schema, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L108)

```
@spec run(
  binary() | Absinthe.Language.Source.t() | Absinthe.Language.Document.t(),
  Absinthe.Schema.t(),
  run_opts()
) :: run_result()
```

Evaluates a query document against a schema, with options.

[](#run/3-options)Options

- :adapter - The name of the adapter to use. See the Absinthe.Adapter behaviour and the Absinthe.Adapter.Passthrough and Absinthe.Adapter.LanguageConventions modules that implement it. (Absinthe.Adapter.LanguageConventions is the default value for this option.)
- :operation_name - If more than one operation is present in the provided query document, this must be provided to select which operation to execute.
- :variables - A map of provided variable values to be used when filling in arguments in the provided query document.
- :context -&gt; A map of the execution context.
- :root_value -&gt; A root value to use as the source for toplevel fields.
- :analyze_complexity -&gt; Whether to analyze the complexity before executing an operation.
- :max_complexity -&gt; An integer (or :infinity) for the maximum allowed complexity for the operation being executed.

[](#run/3-examples)Examples

```
"""
query GetItemById($id: ID) {
  item(id: $id) {
    name
  }
}
"""
|> Absinthe.run(App.Schema, variables: %{"id" => params[:item_id]})
```

See the Absinthe module documentation for more examples.

[](#run!/3)

run!(input, schema, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe.ex#L137)

```
@spec run!(
  binary() | Absinthe.Language.Source.t() | Absinthe.Language.Document.t(),
  Absinthe.Schema.t(),
  run_opts()
) :: result_t() | no_return()
```

Evaluates a query document against a schema, without options.

[](#run!/3-options)Options

See run/3 for the available options.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
