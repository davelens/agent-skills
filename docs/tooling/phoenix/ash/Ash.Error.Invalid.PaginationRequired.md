# `Ash.Error.Invalid.PaginationRequired`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/pagination_required.ex#L5)

Used when `page: false` is provided but pagination is required

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.PaginationRequired{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.PaginationRequired` without raising it.

## Keys

---

*Consult [api-reference.md](api-reference.md) for complete listing*
