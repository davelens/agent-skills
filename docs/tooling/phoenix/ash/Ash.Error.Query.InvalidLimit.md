# `Ash.Error.Query.InvalidLimit`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_limit.ex#L5)

Used when an invalid limit is provided

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidLimit{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  limit: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidLimit` without raising it.

## Keys

- :limit

---

*Consult [api-reference.md](api-reference.md) for complete listing*
