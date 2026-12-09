# `Ash.Error.Query.LockNotSupported`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/lock_not_supported.ex#L5)

Used when the data_layer does not support a given lock type

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.LockNotSupported{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  lock_type: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.LockNotSupported` without raising it.

## Keys

- :resource
- :lock_type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
