# `Ash.Error.Invalid.Timeout`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/timeout.ex#L5)

Used when a request to a domain times out.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.Timeout{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  name: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  timeout: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.Timeout` without raising it.

## Keys

- :name
- :timeout

---

*Consult [api-reference.md](api-reference.md) for complete listing*
