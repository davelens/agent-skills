# `Ash.Error.Query.NoSuchOperator`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_such_operator.ex#L5)

Used when an operator that doesn't exist is used in a query

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.NoSuchOperator{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  operator: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.NoSuchOperator` without raising it.

## Keys

- :operator

---

*Consult [api-reference.md](api-reference.md) for complete listing*
