# `Ash.Error.Framework.OptionAlreadySet`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/option_already_set.ex#L5)

Used when an option is given for a changeset already validated for an action with a different value

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.OptionAlreadySet{
  __exception__: term(),
  action: term(),
  bread_crumbs: term(),
  class: term(),
  given: term(),
  option: term(),
  path: term(),
  resource: term(),
  set: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.OptionAlreadySet` without raising it.

## Keys

- :resource
- :action
- :option
- :given
- :set

---

*Consult [api-reference.md](api-reference.md) for complete listing*
