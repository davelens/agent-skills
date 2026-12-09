# `Ash.Resource.ManualCreate.BulkContext`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/manual_actions/manual_create.ex#L44)

The context passed into manual bulk_create action functions

# `t`

```elixir
@type t() :: %Ash.Resource.ManualCreate.BulkContext{
  actor: any(),
  authorize?: boolean(),
  batch_size: pos_integer(),
  domain: Ash.Domain.t(),
  identity: Ash.Resource.Identity.t() | nil,
  return_errors?: boolean(),
  return_notifications?: boolean(),
  return_records?: boolean(),
  select: [atom()],
  source_context: map(),
  tenant: any(),
  tracer: [module()],
  upsert?: boolean(),
  upsert_fields: [atom()],
  upsert_keys: [atom()]
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
