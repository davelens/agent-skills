# `Ash.Error.Invalid.LimitRequired`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/limit_required.ex#L5)

Used when no limit is provided, pagination is required, and no default page size is configured

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.LimitRequired{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.LimitRequired` without raising it.

## Keys

---

*Consult [api-reference.md](api-reference.md) for complete listing*
