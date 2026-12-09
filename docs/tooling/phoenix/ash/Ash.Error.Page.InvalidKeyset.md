# `Ash.Error.Page.InvalidKeyset`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/page/invalid_keyset.ex#L5)

Used when a value is provided for a keyset that cannot be Base64 decoded.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Page.InvalidKeyset{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  key: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  value: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Page.InvalidKeyset` without raising it.

## Keys

- :value
- :key

---

*Consult [api-reference.md](api-reference.md) for complete listing*
