# `Ash.Error.Query.NoComplexSortsWithKeysetPagination`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_complex_sorts_with_keyset_pagination.ex#L5)

Due to the filter-based implementation of keyset pagination, it cannot be used with sorts on calculations.

We could solve this problem by making the keyset only be the primary key of the record,
and then fetching that value loading the calculations/aggregates that we need. If we do this
we should either: 1.) make it a new pagination mode or 2.) add an option like `mode: :strict | :fetch`
to pagination options.

Let me know if you're reading this and want to help implement it.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) ::
  %Ash.Error.Query.NoComplexSortsWithKeysetPagination{
    __exception__: term(),
    bread_crumbs: term(),
    class: term(),
    path: term(),
    resource: term(),
    sort: term(),
    splode: term(),
    stacktrace: term(),
    vars: term()
  }
```

Create an `Elixir.Ash.Error.Query.NoComplexSortsWithKeysetPagination` without raising it.

## Keys

- :resource
- :sort

---

*Consult [api-reference.md](api-reference.md) for complete listing*
