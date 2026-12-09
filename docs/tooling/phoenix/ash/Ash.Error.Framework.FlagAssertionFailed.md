# `Ash.Error.Framework.FlagAssertionFailed`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/flag_assertion_failed.ex#L5)

Used when unreachable code/conditions are reached in the framework

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.FlagAssertionFailed{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  flag: term(),
  heading: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.FlagAssertionFailed` without raising it.

## Keys

- :flag
- :heading

---

*Consult [api-reference.md](api-reference.md) for complete listing*
