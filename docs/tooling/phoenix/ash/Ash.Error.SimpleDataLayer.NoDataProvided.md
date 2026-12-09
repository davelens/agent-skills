# `Ash.Error.SimpleDataLayer.NoDataProvided`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/simple_data_layer/no_data_provided.ex#L5)

Used when no data was provided to the simple data layer

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.SimpleDataLayer.NoDataProvided{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  message: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.SimpleDataLayer.NoDataProvided` without raising it.

## Keys

- :resource
- :message

---

*Consult [api-reference.md](api-reference.md) for complete listing*
