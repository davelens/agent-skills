# `Ash.Resource.ManualDestroy.BulkContext`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/manual_actions/manual_destroy.ex#L40)

The context passed into manual bulk_update action functions

# `t`

```elixir
@type t() :: %Ash.Resource.ManualDestroy.BulkContext{
  actor: any(),
  authorize?: boolean(),
  batch_size: pos_integer(),
  domain: Ash.Domain.t(),
  return_errors?: boolean(),
  return_notifications?: boolean(),
  return_records?: boolean(),
  select: [atom()],
  source_context: map(),
  tenant: any(),
  tracer: [module()]
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
