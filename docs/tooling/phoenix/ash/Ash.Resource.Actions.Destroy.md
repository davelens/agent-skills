# `Ash.Resource.Actions.Destroy`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/destroy.ex#L5)

Represents a destroy action on a resource.

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Destroy{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  accept: nil | [atom()],
  action_select: [atom()] | nil,
  allow_nil_input: [atom()],
  arguments: [Ash.Resource.Actions.Argument.t()],
  atomic_upgrade?: boolean(),
  atomic_upgrade_with: atom() | nil,
  changes: term(),
  delay_global_validations?: boolean(),
  description: String.t() | nil,
  emits: term(),
  error_handler: term(),
  manual: module() | nil,
  metadata: term(),
  minimum_bulk_strategy: :atomic | :atomic_batches | :stream | nil,
  multitenancy: atom(),
  name: atom(),
  notifiers: [module()],
  primary?: boolean(),
  public?: boolean(),
  reject: term(),
  require_atomic?: boolean(),
  require_attributes: [atom()],
  skip_global_validations?: boolean(),
  skip_unknown_inputs: [atom() | String.t()],
  soft?: term(),
  touches_resources: [atom()],
  transaction?: term(),
  type: :destroy
}
```

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
