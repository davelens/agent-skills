# `Ash.Error.Query.NoSuchRelationship`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_such_relationship.ex#L5)

Used when an relationship that doesn't exist is used in a query

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.NoSuchRelationship{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  relationship: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.NoSuchRelationship` without raising it.

## Keys

- :resource
- :relationship

---

*Consult [api-reference.md](api-reference.md) for complete listing*
