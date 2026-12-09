# `Ash.Error.Query.NoSuchAttribute`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/no_such_attribute.ex#L5)

Used when an attribute that doesn't exist is used in a query

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.NoSuchAttribute{
  __exception__: term(),
  attribute: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.NoSuchAttribute` without raising it.

## Keys

- :resource
- :attribute

---

*Consult [api-reference.md](api-reference.md) for complete listing*
