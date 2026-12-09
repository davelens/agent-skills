# `Ash.Error.Query.InvalidSortOrder`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_sort_order.ex#L5)

Used when an invalid sort order is provided

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidSortOrder{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  order: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidSortOrder` without raising it.

## Keys

- :order

---

*Consult [api-reference.md](api-reference.md) for complete listing*
