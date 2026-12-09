# `Ash.Error.Invalid.AtomicsNotSupported`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/atomics_not_supported.ex#L5)

Used when atomics for the given action type are not supported by the data layer, but one is used.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.AtomicsNotSupported{
  __exception__: term(),
  action_type: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.AtomicsNotSupported` without raising it.

## Keys

- :resource
- :action_type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
