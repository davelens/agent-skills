# `Ash.Error.Query.Required`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/required.ex#L5)

Used when a filter or argument is required in a query

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.Required{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  path: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.Required` without raising it.

## Keys

- :field
- :type
- :resource

---

*Consult [api-reference.md](api-reference.md) for complete listing*
