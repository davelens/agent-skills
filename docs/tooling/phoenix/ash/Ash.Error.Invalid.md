# `Ash.Error.Invalid`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid.ex#L5)

The top level invalid error

# `t`

```elixir
@type t() :: %Ash.Error.Invalid{
  __exception__: term(),
  action_input: Ash.ActionInput.t() | nil,
  bread_crumbs: term(),
  changeset: Ash.Changeset.t() | nil,
  class: term(),
  error_class?: term(),
  errors: term(),
  path: term(),
  query: Ash.Query.t() | nil,
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid{
  __exception__: term(),
  action_input: term(),
  bread_crumbs: term(),
  changeset: term(),
  class: term(),
  error_class?: term(),
  errors: term(),
  path: term(),
  query: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid` without raising it.

## Keys

- :error_class?
- :changeset
- :query
- :action_input
- :errors

# `message`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
