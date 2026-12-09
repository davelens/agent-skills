# `Ash.Error.Changes.PeriodOutOfBounds`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/changes/period_out_of_bounds.ex#L5)

Used when a write names a period reaching beyond the version it supersedes

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Changes.PeriodOutOfBounds{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  path: term(),
  period: term(),
  resource: term(),
  splode: term(),
  stacktrace: term(),
  vars: term(),
  within: term()
}
```

Create an `Elixir.Ash.Error.Changes.PeriodOutOfBounds` without raising it.

## Keys

- :resource
- :field
- :period
- :within

---

*Consult [api-reference.md](api-reference.md) for complete listing*
