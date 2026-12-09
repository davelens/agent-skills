# `Ash.Error.Query.NoSuchField`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_such_field.ex#L5)

Used when a field(attribute, calculation, aggregate or relationship) that doesn't exist is used in a query

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.NoSuchField{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.NoSuchField` without raising it.

## Keys

- :resource
- :field

---

*Consult [api-reference.md](api-reference.md) for complete listing*
