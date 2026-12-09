# `Ash.Error.Query.InvalidExpression`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_expression.ex#L5)

Used when an invalid expression is used in a filter

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidExpression{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  expression: term(),
  message: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidExpression` without raising it.

## Keys

- :expression
- :message

---

*Consult [api-reference.md](api-reference.md) for complete listing*
