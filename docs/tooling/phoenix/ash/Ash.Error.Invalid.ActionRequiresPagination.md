# `Ash.Error.Invalid.ActionRequiresPagination`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/action_requires_pagination.ex#L5)

Used when page option is passed but pagination is not enabled.

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.ActionRequiresPagination{
  __exception__: term(),
  action: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.ActionRequiresPagination` without raising it.

## Keys

- :resource
- :action

---

*Consult [api-reference.md](api-reference.md) for complete listing*
