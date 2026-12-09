# `Ash.Error.Query.InvalidOffset`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_offset.ex#L5)

Used when an invalid offset is provided

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidOffset{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  offset: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidOffset` without raising it.

## Keys

- :offset

---

*Consult [api-reference.md](api-reference.md) for complete listing*
