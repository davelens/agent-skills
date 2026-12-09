# `Ash.Error.Query.AggregatesNotSupported`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/aggregates_not_supported.ex#L5)

Used when the data_layer does not support aggregates, or filtering/sorting them

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.AggregatesNotSupported{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  feature: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.AggregatesNotSupported` without raising it.

## Keys

- :resource
- :feature
- :type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
