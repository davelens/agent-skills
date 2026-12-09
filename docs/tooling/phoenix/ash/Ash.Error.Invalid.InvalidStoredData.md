# `Ash.Error.Invalid.InvalidStoredData`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/invalid_stored_data.ex#L5)

Used when stored data cannot be cast to its expected type when loading from the data layer.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.InvalidStoredData{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.InvalidStoredData` without raising it.

## Keys

- :resource
- :field

---

*Consult [api-reference.md](api-reference.md) for complete listing*
