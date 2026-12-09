# `Ash.Error.Forbidden.MustPassStrictCheck`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/forbidden/must_pass_strict_check.ex#L5)

Used when unreachable code/conditions are reached in the framework

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Forbidden.MustPassStrictCheck{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Forbidden.MustPassStrictCheck` without raising it.

## Keys

---

*Consult [api-reference.md](api-reference.md) for complete listing*
