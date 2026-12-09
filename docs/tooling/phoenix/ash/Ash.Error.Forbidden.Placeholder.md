# `Ash.Error.Forbidden.Placeholder`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/forbidden/placeholder.ex#L5)

A placeholder exception that the user should never see

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Forbidden.Placeholder{
  __exception__: term(),
  authorizer: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Forbidden.Placeholder` without raising it.

## Keys

- :authorizer

---

*Consult [api-reference.md](api-reference.md) for complete listing*
