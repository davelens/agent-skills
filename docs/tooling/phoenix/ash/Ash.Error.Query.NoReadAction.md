# `Ash.Error.Query.NoReadAction`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_read_action.ex#L5)

Used when a resource would be read but has no read action

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.NoReadAction{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term(),
  when: term()
}
```

Create an `Elixir.Ash.Error.Query.NoReadAction` without raising it.

## Keys

- :resource
- :when

---

*Consult [api-reference.md](api-reference.md) for complete listing*
