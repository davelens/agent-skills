# `Ash.Error.Invalid.TimeoutNotSupported`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/timeout_not_supported.ex#L5)

Used when timeouts are not supported by the data layer, but one is set

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.TimeoutNotSupported{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.TimeoutNotSupported` without raising it.

## Keys

- :resource

---

*Consult [api-reference.md](api-reference.md) for complete listing*
