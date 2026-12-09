# `Ash.Error.Invalid.MultipleResults`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/multiple_results.ex#L5)

Used when multiple results are returned in a case where only one result was expected

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.MultipleResults{
  __exception__: term(),
  at_least?: term(),
  bread_crumbs: term(),
  class: term(),
  count: term(),
  path: term(),
  query: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.MultipleResults` without raising it.

## Keys

- :count
- :at_least?
- :query

---

*Consult [api-reference.md](api-reference.md) for complete listing*
