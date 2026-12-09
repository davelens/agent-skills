# `Ash.Error.Query.InvalidFilterReference`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/invalid_filter_reference.ex#L5)

Used when an invalid reference is used in a filter

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.InvalidFilterReference{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  path: term(),
  simple_equality?: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.InvalidFilterReference` without raising it.

## Keys

- :field
- :simple_equality?

---

*Consult [api-reference.md](api-reference.md) for complete listing*
