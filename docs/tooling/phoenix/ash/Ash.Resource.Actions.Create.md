# `Ash.Resource.Actions.Create`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/actions/create.ex#L5)

Represents a create action on a resource.

# `t`

```elixir
@type t() :: %Ash.Resource.Actions.Create{
  __spark_metadata__: Spark.Dsl.Entity.spark_meta(),
  accept: nil | [atom()],
  action_select: [atom()] | nil,
  allow_nil_input: [atom()],
  allow_post_action_authorization?: boolean(),
  arguments: [Ash.Resource.Actions.Argument.t()],
  changes: term(),
  delay_global_validations?: boolean(),
  description: String.t() | nil,
  emits: term(),
  error_handler: term(),
  manual: module() | nil,
  metadata: term(),
  multitenancy: atom(),
  name: atom(),
  notifiers: [module()],
  primary?: boolean(),
  public?: boolean(),
  reject: term(),
  require_attributes: [atom()],
  return_skipped_upsert?: boolean(),
  skip_global_validations?: boolean(),
  skip_unknown_inputs: [atom() | String.t()],
  touches_resources: [atom()],
  transaction?: term(),
  type: :create,
  upsert?: boolean(),
  upsert_condition: Ash.Expr.t() | nil,
  upsert_fields:
    nil
    | [atom()]
    | :replace_all
    | {:replace, [atom()]}
    | {:replace_all_except, [atom()]},
  upsert_identity: atom() | nil
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
