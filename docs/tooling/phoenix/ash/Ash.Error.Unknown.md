# `Ash.Error.Unknown`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/unknown.ex#L5)

The top level unknown error container

# `t`

```elixir
@type t() :: %Ash.Error.Unknown{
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
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Unknown{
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
@spec exception(Keyword.t()) :: t()
```

Construction an exception using the arguments passed in. You can see
Elixir's doc on `Exception/1` for more information.

# `message`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
