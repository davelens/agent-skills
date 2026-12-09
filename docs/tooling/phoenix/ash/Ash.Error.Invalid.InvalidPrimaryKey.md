# `Ash.Error.Invalid.InvalidPrimaryKey`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/invalid_primary_key.ex#L5)

Used when an invalid primary key is given to `Ash.get/2`

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.InvalidPrimaryKey{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  value: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.InvalidPrimaryKey` without raising it.

## Keys

- :resource
- :value

---

*Consult [api-reference.md](api-reference.md) for complete listing*
