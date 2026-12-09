# `Ash.Error.Invalid.NoSuchAction`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/no_such_action.ex#L5)

Used when an action name is provided that doesn't exist

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.NoSuchAction{
  __exception__: term(),
  action: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.NoSuchAction` without raising it.

## Keys

- :resource
- :action
- :type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
