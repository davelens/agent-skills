# `Ash.Resource.ManualUpdate`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/manual_actions/manual_update.ex#L5)

A module to implement manual update actions.

# `bulk_update`
*optional* 

```elixir
@callback bulk_update(
  changesets :: Enumerable.t(Ash.Changeset.t()),
  opts :: Keyword.t(),
  context :: Ash.Resource.ManualUpdate.Context.t()
) :: [
  :ok
  | {:ok, Ash.Resource.Record.t()}
  | {:ok, Ash.Resource.Record.t(),
     %{notifications: [Ash.Notifier.Notification.t()]}}
  | {:ok, Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | {:error, Ash.Error.t()}
  | {:notifications, [Ash.Notifier.Notification.t()]}
]
```

# `update`

```elixir
@callback update(
  changeset :: Ash.Changeset.t(),
  opts :: Keyword.t(),
  context :: Ash.Resource.ManualUpdate.Context.t()
) ::
  {:ok, Ash.Resource.Record.t()}
  | {:ok, Ash.Resource.Record.t(),
     %{notifications: [Ash.Notifier.Notification.t()]}}
  | {:error, term()}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
