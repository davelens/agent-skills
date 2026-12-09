# `Ash.Error.Query.ReadActionRequired`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/read_action_required.ex#L5)

Used when a relationship is filtered and the destination does not have a default read action

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.ReadActionRequired{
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

Create an `Elixir.Ash.Error.Query.ReadActionRequired` without raising it.

## Keys

- :resource

---

*Consult [api-reference.md](api-reference.md) for complete listing*
