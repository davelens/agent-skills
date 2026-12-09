# `Ash.Error.Unknown.InvalidStoredValue`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/unknown/invalid_stored_value.ex#L5)

Used when a stored value fails to be cast from the data layer

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Unknown.InvalidStoredValue{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  constraints: term(),
  error: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  value: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Unknown.InvalidStoredValue` without raising it.

## Keys

- :type
- :value
- :constraints
- :error

---

*Consult [api-reference.md](api-reference.md) for complete listing*
