# `Ash.NotLoaded`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/not_loaded.ex#L5)

Used when a field hasn't been loaded or selected.

# `t`

```elixir
@type t() :: %Ash.NotLoaded{
  field: atom(),
  resource: module() | nil,
  type: :relationship | :calculation | :aggregate | :attribute
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
