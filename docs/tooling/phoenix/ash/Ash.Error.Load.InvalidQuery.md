# `Ash.Error.Load.InvalidQuery`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/load/invalid_query.ex#L5)

Used when an invalid query is provided in a load

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Load.InvalidQuery{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  load_path: term(),
  path: term(),
  query: term(),
  relationship: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Load.InvalidQuery` without raising it.

## Keys

- :resource
- :relationship
- :query
- :load_path

---

*Consult [api-reference.md](api-reference.md) for complete listing*
