# `Ash.Error.Changes.ActionRequiresActor`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/changes/action_requires_actor.ex#L5)

Used when an actor is referenced in a filter template, but no actor exists

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Changes.ActionRequiresActor{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Changes.ActionRequiresActor` without raising it.

## Keys

---

*Consult [api-reference.md](api-reference.md) for complete listing*
