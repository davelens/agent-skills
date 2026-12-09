# `Ash.Error.Query.CalculationsNotSupported`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/calculations_not_supported.ex#L5)

Used when the data_layer does not support calculations, or filtering/sorting them

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.CalculationsNotSupported{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  feature: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.CalculationsNotSupported` without raising it.

## Keys

- :resource
- :feature

---

*Consult [api-reference.md](api-reference.md) for complete listing*
