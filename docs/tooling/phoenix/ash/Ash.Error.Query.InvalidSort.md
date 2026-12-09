# `Ash.Error.Query.InvalidSort`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_sort.ex#L5)

Used when an invalid sort is provided

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidSort{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  sort: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidSort` without raising it.

## Keys

- :sort

---

*Consult [api-reference.md](api-reference.md) for complete listing*
