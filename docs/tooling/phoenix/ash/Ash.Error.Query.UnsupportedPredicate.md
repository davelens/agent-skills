# `Ash.Error.Query.UnsupportedPredicate`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/query/unsupported_predicate.ex#L5)

Used when the data_layer does not support a provided predicate

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Query.UnsupportedPredicate{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  predicate: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  type: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Query.UnsupportedPredicate` without raising it.

## Keys

- :resource
- :predicate
- :type

---

*Consult [api-reference.md](api-reference.md) for complete listing*
