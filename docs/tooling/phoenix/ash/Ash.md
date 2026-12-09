# `Ash`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash.ex#L5)

The primary interface to call actions and interact with resources.

# `actor`

```elixir
@type actor() :: any()
```

The actor performing the action - can be any term.

# `aggregate`

```elixir
@type aggregate() ::
  Ash.Query.Aggregate.t()
  | {name :: atom(), kind :: atom()}
  | {name :: atom(), kind :: atom(), opts :: Keyword.t()}
```

Aggregate specification for queries.

Can be an `Ash.Query.Aggregate` struct, a `{name, kind}` tuple, or a `{name, kind, opts}` tuple with options.

# `data_layer_query`

```elixir
@type data_layer_query() :: %{
  query: Ash.DataLayer.data_layer_query(),
  ash_query: Ash.Query.t(),
  count: (-&gt; {:ok, integer() | nil} | {:error, Ash.Error.t()}),
  run: (Ash.DataLayer.data_layer_query() -&gt;
          {:ok, [Ash.Resource.Record.t()] | Ash.Page.page() | no_return()}
          | {:error, Ash.Error.t()}),
  load: (Ash.Query.t(), [Ash.Resource.Record.t()] | Ash.Page.page() -&gt;
           {:ok, [Ash.Resource.Record.t()] | Ash.Page.page()}
           | {:error, Ash.Error.t()})
}
```

A data layer query structure with execution and counting functions.

Contains the query that would be executed along with functions for counting,
running the query, and loading any runtime data needed for the operation.

# `load_statement`

```elixir
@type load_statement() ::
  Ash.Query.t()
  | [atom()]
  | atom()
  | Keyword.t()
  | [atom() | {atom(), atom() | Keyword.t()}]
```

Load statement for relationships and calculations.

Can be a query, a list of atoms, a single atom, keywords, or a list of atoms and tuples with options.

# `page_request`

```elixir
@type page_request() :: :next | :prev | :first | :last | :self | integer()
```

Page request options for paginated queries.

Can be atoms for navigation (`:next`, `:prev`, `:first`, `:last`, `:self`) or an integer for specific page numbers.

# `record_or_records`

```elixir
@type record_or_records() :: Ash.Resource.Record.t() | [Ash.Resource.Record.t()]
```

A single record or a list of records.

# `aggregate`

```elixir
@spec aggregate(
  Ash.Query.t() | Ash.Resource.t(),
  aggregates :: aggregate() | [aggregate()],
  opts :: Keyword.t()
) :: {:ok, term()} | {:error, Ash.Error.t()}
```

Runs an aggregate or aggregates over a resource query

If you pass an `%Ash.Query.Aggregate{}`, gotten from `Ash.Query.Aggregate.new()`,
the query provided as the first argument to this function will not apply. For this
reason, it is preferred that you pass in the tuple format, i.e

Prefer this:
`Api.aggregate(query, {:count_of_things, :count})`

Over this:
`Api.aggregate(query, Ash.Query.Aggregate.new(...))`

## Examples

    iex> MyApp.Post |> Ash.aggregate({:count, :count})
    {:ok, %{count: 42}}

    iex> query |> Ash.aggregate([{:avg_likes, :avg, field: :likes}, {:count, :count}])
    {:ok, %{avg_likes: 10.5, count: 42}}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.aggregate({:sum_views, :sum, field: :view_count})
    {:ok, %{sum_views: 1542}}

## See also

- `aggregate!/3` for the raising version
- `count/2` for counting records specifically
- `sum/3` for summing field values
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

## Options

* `:authorize_fields?` (`t:boolean/0`) - Apply field policies to the field each aggregate reads. Only takes effect when `authorize?: true`.  
  Aggregates return raw values rather than records, so field-policy redaction (which
  replaces forbidden fields with `%Ash.ForbiddenField{}` on returned records) does not
  apply to them. With this option, aggregating over a field the actor may not see under
  the resource's field policies is refused (for a static policy) or scoped to the rows
  where the field is visible (for a filter policy). The referenced field's own policy is
  checked, so an aggregate over another aggregate/calculation is governed by that
  field's policy.  
  Defaults to `false` to preserve existing behavior. Enable it when exposing ad-hoc
  aggregates over arbitrary fields to end users (for example `AshLua`/`AshAi`), where a
  `list`/`min`/`max`/`first`/`sum`/`avg` could otherwise reveal a field-policy-protected
  value. The default value is `false`.

* `:as_of` - A point in time to aggregate "as of" (time travel). See `Ash.Query.as_of/2`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `aggregate!`

```elixir
@spec aggregate!(
  Ash.Query.t() | Ash.Resource.t(),
  aggregate() | [aggregate()],
  opts :: Keyword.t()
) ::
  term() | no_return()
```

Runs an aggregate or aggregates over a resource query, returning the result or raising an error.

This is the bang version of `aggregate/3` that raises an error if the operation fails.

## Examples

    iex> MyApp.Post |> Ash.aggregate!({:count, :count})
    42

    iex> query |> Ash.aggregate!([{:avg_likes, :avg, field: :likes}, {:count, :count}])
    %{avg_likes: 10.5, count: 42}

## See also

- `aggregate/3` for the non-raising version
- `count!/2` for counting records specifically
- `sum!/3` for summing field values
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `avg`

```elixir
@spec avg(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, number()} | {:error, Ash.Error.t()}
```

Fetches the average of all values of a given field.

## Examples

    iex> MyApp.Post |> Ash.avg(:view_count)
    {:ok, 42.5}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.avg(:likes)
    {:ok, 15.8}

## See also

- `avg!/3` for the raising version
- `sum/3` for getting the total sum
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `avg!`

```elixir
@spec avg!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  number() | no_return()
```

Fetches the average of all values of a given field or raises an error.

## Examples

    iex> MyApp.Post |> Ash.avg!(:view_count)
    42.5

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.avg!(:likes)
    15.8

## See also

- `avg/3` for the non-raising version
- `sum!/3` for getting the total sum
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `bulk_create`

```elixir
@spec bulk_create(
  Enumerable.t(map()),
  resource :: Ash.Resource.t(),
  action :: atom(),
  opts :: Keyword.t()
) ::
  Ash.BulkResult.t()
  | Enumerable.t(
      {:ok, Ash.Resource.Record.t()}
      | {:error, Ash.Changeset.t() | Ash.Error.t()}
      | {:notification, Ash.Notifier.Notification.t()}
    )
```

Creates many records.

## Assumptions

We assume that the input is a list of changesets all for the same action, or a list of input maps for the
same action with the `:resource` and `:action` option provided to illustrate which action it is for.

## Performance/Feasibility

The performance of this operation depends on the data layer in question.
Data layers like AshPostgres will choose reasonable batch sizes in an attempt
to handle large bulk actions, but that does not mean that you can pass a list of
500k inputs and expect things to go off without a hitch (although it might).
If you need to do large data processing, you should look into projects like
GenStage and Broadway. With that said, if you want to do things like support CSV upload
and you place some reasonable limits on the size this is a great tool. You'll need to
test it yourself, YMMV.

Passing `return_records?: true` can significantly increase the time it takes to perform the operation,
and can also make the operation completely unreasonable due to the memory requirement. If you want to
do very large bulk creates and display all of the results, the suggestion is to annotate them with a
"bulk_create_id" in the data layer, and then read the records with that `bulk_create_id` so that they can
be retrieved later if necessary.

## Changes/Validations

Changes will be applied in the order they are given on the actions as normal. Any change that exposes
the `bulk_change` callbacks will be applied on the entire list.

## After Action Hooks

The following requirements must be met for `after_action` hooks to function properly. If they are not met,
and an after_action hook being applied to a changeset in a `change`.

1. `return_records?` must be set to `true`.
2. The changeset must be setting the primary key as part of its changes, so that we know which result applies to which
   changeset.

It is possible to use `after_action` hooks with `bulk_change/3`, but you need to return the hooks along with the changesets.
This allows for setting up `after_action` hooks that don't need access to the returned record,
or `after_action` hooks that can operate on the entire list at once.  See the documentation for that callback for more on
how to do accomplish that.

## See also

- `bulk_create!/4` for the raising version
- `create/3` for creating single records
- [Create Actions Guide](/documentation/topics/actions/create-actions.md) for understanding create operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:upsert?` (`t:boolean/0`) - If a conflict is found based on the primary key, the record is updated in the database (requires upsert support) The default value is `false`.

* `:upsert_identity` (`t:atom/0`) - The identity to use when detecting conflicts for `upsert?`, e.g. `upsert_identity: :full_name`. By default, the primary key is used. Has no effect if `upsert?: true` is not provided

* `:upsert_fields` - The fields to upsert. If not set, the action's `upsert_fields` is used. Unlike singular `create`, `bulk_create` with `upsert?` requires that `upsert_fields` be specified explicitly in one of these two locations.

* `:after_action` (function of arity 2) - An after_action hook to be added to each processed changeset

* `:upsert_condition` (`t:term/0`) - An expression to check if the record should be updated when there's a conflict.

* `:touch_update_defaults?` (`t:boolean/0`) - Whether or not to apply update defaults (like `updated_at` timestamps) on upsert. Only relevant when `upsert?: true` is set. Set to `false` to skip touching update_default fields when an upsert results in an update. The default value is `true`.

* `:transform_changeset` (function of arity 1) - A function that takes and returns a changeset, applied to each changeset after it is built but before validation. Used internally by managed relationships to set foreign keys and context.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

* `:read_action` (`t:atom/0`) - The action to use when building the read query.

* `:assume_casted?` (`t:boolean/0`) - Whether or not to cast attributes and arguments as input. This is an optimization for cases where the input is already casted and/or not in need of casting The default value is `false`.

* `:load` (`t:term/0`) - A load statement to apply to records. Ignored if `return_records?` is not true.

* `:select` (list of `t:atom/0`) - A select statement to apply to records. Ignored if `return_records?` is not true.

* `:authorize_query_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_changeset_with` - If set to `:error`, instead of filtering unauthorized changes, unauthorized changes will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Valid values are :filter, :error The default value is `:filter`.

* `:context` (`t:map/0`) - Context to set on each changeset

* `:private_arguments` (`t:map/0`) - Private argument values to set on each changeset before validations and changes are run. The default value is `%{}`.

* `:sorted?` (`t:boolean/0`) - Whether or not to sort results by their input position, in cases where `return_records?: true` was provided. The default value is `false`.

* `:return_records?` (`t:boolean/0`) - Whether or not to return all of the records that were inserted. Defaults to false to account for large inserts. The default value is `false`.

* `:return_errors?` (`t:boolean/0`) - Whether to return all errors that occur during the operation. Defaults to the value of `:bulk_actions_default_to_errors?` in your config, or `false` if not set. Returning all errors may be expensive for large inserts. The default value is `true`.

* `:batch_size` (`t:pos_integer/0`) - The number of records to include in each batch. Defaults to the `default_limit`
  or `max_page_size` of the action, or 100.

* `:return_stream?` (`t:boolean/0`) - If set to `true`, instead of an `Ash.BulkResult`, a mixed stream is returned.  
  Potential elements:  
  `{:notification, notification}` - if `return_notifications?` is set to `true`
  `{:ok, record}` - if `return_records?` is set to `true`
  `{:error, error}` - an error that occurred. May be changeset or an individual error. The default value is `false`.

* `:return_nothing?` (`t:boolean/0`) - Mutes warnings about returning nothing.  
  Only relevant if `return_stream?` is set to `true` and all other
  `return_*?` options are set to `false`. The default value is `false`.

* `:stop_on_error?` (`t:boolean/0`) - If true, the first encountered error will stop the action and be returned. Otherwise, errors
  will be skipped. The default value is `true`.

* `:notify?` (`t:boolean/0`) - Whether or not to generate any notifications. If this is set to `true` then the data layer must return
  the results from each batch. This may be intensive for large bulk actions.  
  Notifications will be automatically sent unless `return_notifications?` is set to `true`. The default value is `false`.

* `:transaction` - Whether or not to wrap the entire execution in a transaction, each batch, or not at all.  
  Keep in mind:  
  `before_transaction` and `after_transaction` hooks attached to changesets will have to be run
  *inside* the transaction if you choose `transaction: :all`.
   Valid values are :all, :batch, false The default value is `:batch`.

* `:max_concurrency` (`t:non_neg_integer/0`) - If set to a value greater than 0, up to that many tasks will be started to run batches asynchronously The default value is `0`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

# `bulk_create!`

```elixir
@spec bulk_create!(Enumerable.t(map()), Ash.Resource.t(), atom(), Keyword.t()) ::
  Ash.BulkResult.t() | no_return()
```

Creates many records, raising any errors that are returned. See `bulk_create/4` for more.

# `bulk_destroy`

```elixir
@spec bulk_destroy(
  Enumerable.t(Ash.Resource.Record.t()) | Ash.Query.t(),
  atom(),
  input :: map(),
  Keyword.t()
) :: Ash.BulkResult.t()
```

Destroys all items in the provided enumerable or query with the provided input.

The input is a map of valid inputs for the action. The input will be applied to all records in the enumerable/query.

If the data layer supports destroying from a query, and the destroy action can be done fully atomically,
it will be updated in a single pass using the data layer.

Otherwise, this will stream each record and update it.

## Options

* `:resource` (`Ash.Resource`) - The resource being destroyed. This must be provided if the input given is a stream, so we know ahead of time what the resource being updated is.

* `:stream_batch_size` (`t:integer/0`) - Batch size to use if provided a query and the query must be streamed

* `:authorize_query?` (`t:boolean/0`) - If a query is given, determines whether or not authorization is run on that query. The default value is `true`.

* `:strategy` - The strategy or strategies to enable. :stream is used in all cases if the data layer does not support atomics. Valid values are :atomic, :atomic_batches, :stream The default value is `:atomic`.

* `:filter` (`t:term/0`) - A filter to apply to records. This is also applied to a stream of inputs.

* `:transform_changeset` (function of arity 1) - A function that takes and returns a changeset, applied to each changeset after it is built but before validation. Used internally by managed relationships to set foreign keys and context.

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:allow_stream_with` - The 'worst' strategy allowed to be used to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read The default value is `:keyset`.

* `:stream_with` - The specific strategy to use to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

* `:read_action` (`t:atom/0`) - The action to use when building the read query.

* `:assume_casted?` (`t:boolean/0`) - Whether or not to cast attributes and arguments as input. This is an optimization for cases where the input is already casted and/or not in need of casting The default value is `false`.

* `:load` (`t:term/0`) - A load statement to apply to records. Ignored if `return_records?` is not true.

* `:select` (list of `t:atom/0`) - A select statement to apply to records. Ignored if `return_records?` is not true.

* `:authorize_query_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_changeset_with` - If set to `:error`, instead of filtering unauthorized changes, unauthorized changes will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Valid values are :filter, :error The default value is `:filter`.

* `:context` (`t:map/0`) - Context to set on each changeset

* `:private_arguments` (`t:map/0`) - Private argument values to set on each changeset before validations and changes are run. The default value is `%{}`.

* `:sorted?` (`t:boolean/0`) - Whether or not to sort results by their input position, in cases where `return_records?: true` was provided. The default value is `false`.

* `:return_records?` (`t:boolean/0`) - Whether or not to return all of the records that were inserted. Defaults to false to account for large inserts. The default value is `false`.

* `:return_errors?` (`t:boolean/0`) - Whether to return all errors that occur during the operation. Defaults to the value of `:bulk_actions_default_to_errors?` in your config, or `false` if not set. Returning all errors may be expensive for large inserts. The default value is `true`.

* `:batch_size` (`t:pos_integer/0`) - The number of records to include in each batch. Defaults to the `default_limit`
  or `max_page_size` of the action, or 100.

* `:return_stream?` (`t:boolean/0`) - If set to `true`, instead of an `Ash.BulkResult`, a mixed stream is returned.  
  Potential elements:  
  `{:notification, notification}` - if `return_notifications?` is set to `true`
  `{:ok, record}` - if `return_records?` is set to `true`
  `{:error, error}` - an error that occurred. May be changeset or an individual error. The default value is `false`.

* `:return_nothing?` (`t:boolean/0`) - Mutes warnings about returning nothing.  
  Only relevant if `return_stream?` is set to `true` and all other
  `return_*?` options are set to `false`. The default value is `false`.

* `:stop_on_error?` (`t:boolean/0`) - If true, the first encountered error will stop the action and be returned. Otherwise, errors
  will be skipped. The default value is `true`.

* `:notify?` (`t:boolean/0`) - Whether or not to generate any notifications. If this is set to `true` then the data layer must return
  the results from each batch. This may be intensive for large bulk actions.  
  Notifications will be automatically sent unless `return_notifications?` is set to `true`. The default value is `false`.

* `:transaction` - Whether or not to wrap the entire execution in a transaction, each batch, or not at all.  
  Keep in mind:  
  `before_transaction` and `after_transaction` hooks attached to changesets will have to be run
  *inside* the transaction if you choose `transaction: :all`.
   Valid values are :all, :batch, false The default value is `:batch`.

* `:max_concurrency` (`t:non_neg_integer/0`) - If set to a value greater than 0, up to that many tasks will be started to run batches asynchronously The default value is `0`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

# `bulk_destroy!`

```elixir
@spec bulk_destroy!(
  Enumerable.t(Ash.Resource.Record.t()) | Ash.Query.t(),
  action :: atom(),
  input :: map(),
  opts :: Keyword.t()
) :: Ash.BulkResult.t() | no_return()
```

Destroys all items in the provided enumerable or query with the provided input.

See `bulk_destroy/4` for more.

# `bulk_update`

```elixir
@spec bulk_update(
  Enumerable.t(Ash.Resource.Record.t()) | Ash.Query.t(),
  atom(),
  input :: map(),
  Keyword.t()
) :: Ash.BulkResult.t()
```

Updates all items in the provided enumerable or query with the provided input.

The input is a map of valid inputs for the action. The input will be applied to all records in the enumerable/query.

If the data layer supports updating from a query, and the update action can be done fully atomically,
it will be updated in a single pass using the data layer.

Otherwise, this will stream each record and update it.

## Options

* `:resource` (`Ash.Resource`) - The resource being updated. This must be provided if the input given is a stream, so we know ahead of time what the resource being updated is.

* `:atomic_update` (`t:map/0`) - A map of atomic updates to apply. See `Ash.Changeset.atomic_update/3` for more.

* `:stream_batch_size` (`t:integer/0`) - Batch size to use if provided a query and the query must be streamed

* `:authorize_query?` (`t:boolean/0`) - If a query is given, determines whether or not authorization is run on that query. The default value is `true`.

* `:filter` (`t:term/0`) - A filter to apply to records. This is also applied to a stream of inputs.

* `:strategy` - The strategy or strategies to enable. :stream is used in all cases if the data layer does not support atomics. Valid values are :atomic, :atomic_batches, :stream The default value is `[:atomic]`.

* `:transform_changeset` (function of arity 1) - A function that takes and returns a changeset, applied to each changeset after it is built but before validation. Used internally by managed relationships to set foreign keys and context.

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:allow_stream_with` - The 'worst' strategy allowed to be used to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read The default value is `:keyset`.

* `:stream_with` - The specific strategy to use to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

* `:read_action` (`t:atom/0`) - The action to use when building the read query.

* `:assume_casted?` (`t:boolean/0`) - Whether or not to cast attributes and arguments as input. This is an optimization for cases where the input is already casted and/or not in need of casting The default value is `false`.

* `:load` (`t:term/0`) - A load statement to apply to records. Ignored if `return_records?` is not true.

* `:select` (list of `t:atom/0`) - A select statement to apply to records. Ignored if `return_records?` is not true.

* `:authorize_query_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_changeset_with` - If set to `:error`, instead of filtering unauthorized changes, unauthorized changes will raise an appropriate forbidden error. Uses `authorize_with` if not set. Valid values are :filter, :error

* `:authorize_with` - If set to `:error`, instead of filtering unauthorized query results, unauthorized query results will raise an appropriate forbidden error. Valid values are :filter, :error The default value is `:filter`.

* `:context` (`t:map/0`) - Context to set on each changeset

* `:private_arguments` (`t:map/0`) - Private argument values to set on each changeset before validations and changes are run. The default value is `%{}`.

* `:sorted?` (`t:boolean/0`) - Whether or not to sort results by their input position, in cases where `return_records?: true` was provided. The default value is `false`.

* `:return_records?` (`t:boolean/0`) - Whether or not to return all of the records that were inserted. Defaults to false to account for large inserts. The default value is `false`.

* `:return_errors?` (`t:boolean/0`) - Whether to return all errors that occur during the operation. Defaults to the value of `:bulk_actions_default_to_errors?` in your config, or `false` if not set. Returning all errors may be expensive for large inserts. The default value is `true`.

* `:batch_size` (`t:pos_integer/0`) - The number of records to include in each batch. Defaults to the `default_limit`
  or `max_page_size` of the action, or 100.

* `:return_stream?` (`t:boolean/0`) - If set to `true`, instead of an `Ash.BulkResult`, a mixed stream is returned.  
  Potential elements:  
  `{:notification, notification}` - if `return_notifications?` is set to `true`
  `{:ok, record}` - if `return_records?` is set to `true`
  `{:error, error}` - an error that occurred. May be changeset or an individual error. The default value is `false`.

* `:return_nothing?` (`t:boolean/0`) - Mutes warnings about returning nothing.  
  Only relevant if `return_stream?` is set to `true` and all other
  `return_*?` options are set to `false`. The default value is `false`.

* `:stop_on_error?` (`t:boolean/0`) - If true, the first encountered error will stop the action and be returned. Otherwise, errors
  will be skipped. The default value is `true`.

* `:notify?` (`t:boolean/0`) - Whether or not to generate any notifications. If this is set to `true` then the data layer must return
  the results from each batch. This may be intensive for large bulk actions.  
  Notifications will be automatically sent unless `return_notifications?` is set to `true`. The default value is `false`.

* `:transaction` - Whether or not to wrap the entire execution in a transaction, each batch, or not at all.  
  Keep in mind:  
  `before_transaction` and `after_transaction` hooks attached to changesets will have to be run
  *inside* the transaction if you choose `transaction: :all`.
   Valid values are :all, :batch, false The default value is `:batch`.

* `:max_concurrency` (`t:non_neg_integer/0`) - If set to a value greater than 0, up to that many tasks will be started to run batches asynchronously The default value is `0`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

# `bulk_update!`

```elixir
@spec bulk_update!(
  Enumerable.t(Ash.Resource.Record.t()) | Ash.Query.t(),
  action :: atom(),
  input :: map(),
  opts :: Keyword.t()
) :: Ash.BulkResult.t() | no_return()
```

Updates all items in the provided enumerable or query with the provided input.

See `bulk_update/4` for more.

# `calculate`

```elixir
@spec calculate(
  resource_or_record :: Ash.Resource.t() | Ash.Resource.Record.t(),
  calculation :: atom(),
  opts :: Keyword.t()
) :: {:ok, term()} | {:error, term()}
```

Evaluates the calculation on the resource.

If a record is provided, its field values will be used to evaluate the calculation.

## Examples

    iex> Ash.calculate(post, :word_count)
    {:ok, 142}

    iex> Ash.calculate(MyApp.User, :age, args: %{birth_date: ~D[1990-01-01]})
    {:ok, 34}

## See also

- `calculate!/3` for the raising version
- `d:Ash.Resource.Dsl.calculations` for defining calculations on resources
- [Calculations Guide](/documentation/topics/resources/calculations.md) for understanding calculations

## Options

* `:args` (`t:map/0`) - Values for arguments referenced by the calculation. The default value is `%{}`.

* `:refs` (`t:map/0`) - Values for references used by the calculation. The default value is `%{}`.

* `:actor` (`t:term/0`) - The actor for handling `^actor/1` templates, supplied to calculation context.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Will overwrite any actor, tenant or context provided. See `Ash.Context` for more.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant, supplied to calculation context.

* `:as_of` - A point in time to run "as of" (time travel). See `Ash.Query.as_of/2`.

* `:context` (`t:map/0`) - Context to set on the calculation input.

* `:authorize?` (`t:boolean/0`) - Whether or not the request is being authorized, provided to calculation context. The default value is `true`.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer, provided to the calculation context.

* `:record` (`t:term/0`) - A record to use as the base of the calculation

* `:data_layer?` (`t:boolean/0`) - Set to `true` to require that the value be computed within the data layer. Only works for calculations that define an expression.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:domain` (`Ash.Domain`) - The domain to use for the action

# `calculate!`

```elixir
@spec calculate!(
  resource_or_record :: Ash.Resource.t() | Ash.Resource.Record.t(),
  calculation :: atom(),
  opts :: Keyword.t()
) :: term() | no_return()
```

Evaluates the calculation on the resource or raises an error. See `calculate/3` for more.

## Examples

    iex> Ash.calculate!(post, :word_count)
    142

    iex> Ash.calculate!(MyApp.User, :age, args: %{birth_date: ~D[1990-01-01]})
    34

## See also

- `calculate/3` for the non-raising version
- `d:Ash.Resource.Dsl.calculations` for defining calculations on resources
- [Calculations Guide](/documentation/topics/resources/calculations.md) for understanding calculations

# `can`

```elixir
@spec can(Ash.Can.subject(), actor() | Ash.Scope.t(), Keyword.t()) ::
  {:ok, boolean() | :maybe}
  | {:ok, true, Ash.Changeset.t() | Ash.Query.t()}
  | {:ok, true, Ash.Changeset.t(), Ash.Query.t()}
  | {:ok, false, Exception.t()}
  | {:error, term()}
```

Returns whether or not the user can perform the action, or `:maybe`, returning any errors.

In cases with "runtime" checks (checks after the action), we may not be able to determine
an answer, and so the value `:maybe` will be returned from `can/2`. The `can?` function assumes that
`:maybe` means `true`. Keep in mind, this is just for doing things like "can they do this" in a UI,
so assuming `:maybe` is `true` is fine. The actual action invocation will be properly checked regardless.
If you have runtime checks, you may need to use `can` instead of `can?`, or configure what `:maybe` means.

### Accepted inputs

You can pass many different inputs as the subject to `can/3`.

```elixir
# Can this user run this query.
Ash.Query.t()

# Can this user run this changeset.
Ash.Changeset.t()

# Can this user run this action.
Ash.ActionInput.t()

# Can this user run this action.
{Ash.Resource.t(), :action}

# Can this user run this action.
{Ash.Resource.t(), %Action{}}

# Can this user run this action with this input.
{Ash.Resource.t(), :atom, %{...input}}

# Can this user run this action with this input.
{Ash.Resource.t(), %Action{}, %{...input}}
```

### Examples

```elixir
# no actor
Ash.can?({MyApp.Accounts.Organization, :create}, nil)
# => false

# admin user actor
Ash.can?({MyApp.Accounts.Organization, :create}, %MyApp.Accounts.User{role: :admin})
# => true

# check for permission to update a specific thing
user = MyApp.Accounts.get_post_by_id!(«uuid»)
Ash.can?({user, :update}, %{role: :user})
# => false

# read actions
# no logged in user. Will say `true` because the action
# is allowed, but will just be filtered
Ash.can?({MyApp.Accounts.Organization, :read}, nil)
# => true

# check for permission to read a specific thing
Ash.can?({organization, :read}, nil)
# => false
```

### Code Interfaces

When you define code interfaces, they provide `can_*` functions, which can be used like so:

```elixir
# no actor
MyApp.Accounts.can_create_organization?(nil)
# => false

# admin user actor
MyApp.Accounts.can_create_organization?(%MyApp.Accounts.User{role: :admin})
# => true

# check for permission to update a specific thing
user = MyApp.Accounts.get_post_by_id!(«uuid»)
MyApp.Accounts.can_update_user(user, %{role: :user})
# => false

# read actions
# no logged in user. Will say `true` because the action
# is allowed, but will just be filtered
MyApp.Accounts.can_read_organizations?(nil)
# => true

# check for permission to read a specific thing
MyApp.Accounts.can_read_organizations?(nil, data: organization)
# => false
```

## See also

- `can?/3` for the raising version that returns true/false
- `d:Ash.Policy.Authorizer.policies` for defining authorization policies
- [Actors and Authorization Guide](/documentation/topics/security/actors-and-authorization.md) for understanding authorization
- [Policies Guide](/documentation/topics/security/policies.md) for defining authorization policies

## Options

* `:maybe_is` (`t:term/0`) - If the actor *may* be able to perform the action, what value should be returned. The default value is `:maybe`.

* `:filter_with` - If set to `:error`, the query will raise an error on a match. If set to `:filter` the query will filter out unauthorized access. Valid values are :filter, :error The default value is `:filter`.

* `:validate?` (`t:boolean/0`) - Whether or not to treat an invalid action as a non-allowed action. The default value is `false`.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:pre_flight?` (`t:boolean/0`) - Whether or not this is a pre_flight check (which may perform optimized in-memory checks) or the final proper check. The default value is `true`.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument to `can/3`. See `Ash.Scope` for more.

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input being authorized

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries. If set to `true`, `:maybe` will not be returned. The default value is `true`.

* `:data` - The record or records specifically attempting to be acted upon.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:as_of` - A point in time to authorize "as of" (time travel). See `Ash.Query.as_of/2`.

* `:alter_source?` (`t:boolean/0`) - If set to `true`, the source being authorized is returned so it can be run. The default value is `false`.

* `:base_query` (`t:term/0`) - A base query on which to apply an generated filters

* `:no_check?` (`t:boolean/0`) - Whether or not authorization must pass at the strict/filter step, or if post-checks are allowed to be run The default value is `false`.

* `:on_must_pass_strict_check` (`t:term/0`) - Override the value returned when `no_check?` is `true` but a check must be run.

* `:atomic_changeset` (`t:term/0`) - A base query on which to apply an generated filters

* `:return_forbidden_error?` (`t:boolean/0`) - Whether or not to return a forbidden error in cases of not being authorized. The default value is `false`.

* `:log?` (`t:boolean/0`) - Whether or not to log the authorization result. The default value is `false`.

* `:log_policy_breakdown?` (`t:boolean/0`) - If set to `false`, suppresses policy breakdown logs, overriding the global `show_policy_breakdowns?` configuration.

* `:short_circuit?` (`t:boolean/0`) - For `can_do_all/3` and `can_do_all?/3`, whether to stop checking after the first failing check. Defaults to `false` for `can_do_all/3` and `true` for `can_do_all?/3`. The default value is `false`.

# `can?`

```elixir
@spec can?(Ash.Can.subject(), actor() | Ash.Scope.t(), Keyword.t()) ::
  boolean() | no_return()
```

Returns whether or not the user can perform the action, or raises on errors.

Calls `can/3` with a `maybe_is: true`. See `can/3` for more info.

## Examples

    iex> Ash.can?({MyApp.Post, :create}, actor)
    true

    iex> Ash.can?({MyApp.Post, :read}, nil)
    true

    iex> Ash.can?({post, :update}, actor)
    false

## See also

- `can/3` for the non-raising version that returns detailed results
- `d:Ash.Policy.Authorizer.policies` for defining authorization policies
- [Actors and Authorization Guide](/documentation/topics/security/actors-and-authorization.md) for understanding authorization
- [Policies Guide](/documentation/topics/security/policies.md) for defining authorization policies

### Options

* `:maybe_is` (`t:term/0`) - If the actor *may* be able to perform the action, what value should be returned. The default value is `true`.

* `:filter_with` - If set to `:error`, the query will raise an error on a match. If set to `:filter` the query will filter out unauthorized access. Valid values are :filter, :error The default value is `:filter`.

* `:validate?` (`t:boolean/0`) - Whether or not to treat an invalid action as a non-allowed action. The default value is `false`.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:pre_flight?` (`t:boolean/0`) - Whether or not this is a pre_flight check (which may perform optimized in-memory checks) or the final proper check. The default value is `true`.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument to `can/3`. See `Ash.Scope` for more.

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input being authorized

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries. If set to `true`, `:maybe` will not be returned. The default value is `true`.

* `:data` - The record or records specifically attempting to be acted upon.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:as_of` - A point in time to authorize "as of" (time travel). See `Ash.Query.as_of/2`.

* `:alter_source?` (`t:boolean/0`) - If set to `true`, the source being authorized is returned so it can be run. The default value is `false`.

* `:base_query` (`t:term/0`) - A base query on which to apply an generated filters

* `:no_check?` (`t:boolean/0`) - Whether or not authorization must pass at the strict/filter step, or if post-checks are allowed to be run The default value is `false`.

* `:on_must_pass_strict_check` (`t:term/0`) - Override the value returned when `no_check?` is `true` but a check must be run.

* `:atomic_changeset` (`t:term/0`) - A base query on which to apply an generated filters

* `:return_forbidden_error?` (`t:boolean/0`) - Whether or not to return a forbidden error in cases of not being authorized. The default value is `false`.

* `:log?` (`t:boolean/0`) - Whether or not to log the authorization result. The default value is `false`.

* `:log_policy_breakdown?` (`t:boolean/0`) - If set to `false`, suppresses policy breakdown logs, overriding the global `show_policy_breakdowns?` configuration.

* `:short_circuit?` (`t:boolean/0`) - For `can_do_all/3` and `can_do_all?/3`, whether to stop checking after the first failing check. Defaults to `false` for `can_do_all/3` and `true` for `can_do_all?/3`. The default value is `false`.

# `can_do_all`

```elixir
@spec can_do_all(Ash.Can.checks(), actor() | Ash.Scope.t(), Keyword.t()) ::
  {:ok, [boolean() | :maybe] | map()} | {:error, term()}
```

Returns whether an actor can perform each of the given actions.

In cases with "runtime" checks (checks after the action), we may not be able to determine
an answer for a given check, and so the value `:maybe` will be returned. See `can/3` for more.

Returns `{:ok, results}` where `results` is a list (when `checks` is a list) or a map keyed by
the provided names (when `checks` is a keyword list). Each value is `true`, `false`, or `:maybe`.

Each entry in `checks` is the same shape accepted by `can/3`, or `{subject, opts}` to provide
per-check options. Shared options like `tenant`, `context`, and `scope` are applied to every check.

## Examples

    iex> Ash.can_do_all([{MyApp.Post, :read}, {MyApp.Post, :create}], actor)
    {:ok, [true, true]}

    iex> Ash.can_do_all([read: {MyApp.Post, :read}, update: {post, :update}], actor)
    {:ok, %{read: true, update: false}}

## See also

- `can_do_all?/3` for the boolean version that requires all checks to pass
- `can/3` for checking a single action
- [Actors and Authorization Guide](/documentation/topics/security/actors-and-authorization.md)

## Options

* `:maybe_is` (`t:term/0`) - If the actor *may* be able to perform the action, what value should be returned. The default value is `:maybe`.

* `:filter_with` - If set to `:error`, the query will raise an error on a match. If set to `:filter` the query will filter out unauthorized access. Valid values are :filter, :error The default value is `:filter`.

* `:validate?` (`t:boolean/0`) - Whether or not to treat an invalid action as a non-allowed action. The default value is `false`.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:pre_flight?` (`t:boolean/0`) - Whether or not this is a pre_flight check (which may perform optimized in-memory checks) or the final proper check. The default value is `true`.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument to `can/3`. See `Ash.Scope` for more.

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input being authorized

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries. If set to `true`, `:maybe` will not be returned. The default value is `true`.

* `:data` - The record or records specifically attempting to be acted upon.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:as_of` - A point in time to authorize "as of" (time travel). See `Ash.Query.as_of/2`.

* `:alter_source?` (`t:boolean/0`) - If set to `true`, the source being authorized is returned so it can be run. The default value is `false`.

* `:base_query` (`t:term/0`) - A base query on which to apply an generated filters

* `:no_check?` (`t:boolean/0`) - Whether or not authorization must pass at the strict/filter step, or if post-checks are allowed to be run The default value is `false`.

* `:on_must_pass_strict_check` (`t:term/0`) - Override the value returned when `no_check?` is `true` but a check must be run.

* `:atomic_changeset` (`t:term/0`) - A base query on which to apply an generated filters

* `:return_forbidden_error?` (`t:boolean/0`) - Whether or not to return a forbidden error in cases of not being authorized. The default value is `false`.

* `:log?` (`t:boolean/0`) - Whether or not to log the authorization result. The default value is `false`.

* `:log_policy_breakdown?` (`t:boolean/0`) - If set to `false`, suppresses policy breakdown logs, overriding the global `show_policy_breakdowns?` configuration.

* `:short_circuit?` (`t:boolean/0`) - For `can_do_all/3` and `can_do_all?/3`, whether to stop checking after the first failing check. Defaults to `false` for `can_do_all/3` and `true` for `can_do_all?/3`. The default value is `false`.

# `can_do_all?`

```elixir
@spec can_do_all?(Ash.Can.checks(), actor() | Ash.Scope.t(), Keyword.t()) ::
  boolean() | no_return()
```

Returns whether an actor can perform all of the given actions.

Calls `can_do_all/3` with `maybe_is: true` and `short_circuit?: true`. See `can_do_all/3` for more info.

Each entry in `checks` is the same shape accepted by `can?/3`, or `{subject, opts}` to provide
per-check options. Shared options like `tenant`, `context`, and `scope` are applied to every check.

## Examples

    iex> Ash.can_do_all?([{MyApp.Post, :read}, {MyApp.Post, :create}], actor)
    true

    iex> Ash.can_do_all?([read: {MyApp.Post, :read}, create: {MyApp.Post, :create}], actor)
    true

    iex> Ash.can_do_all?([{post, :read}, {post, :update}], user)
    false

## See also

- `can_do_all/3` for individual results for each check
- `can?/3` for checking a single action
- [Actors and Authorization Guide](/documentation/topics/security/actors-and-authorization.md)

### Options

* `:maybe_is` (`t:term/0`) - If the actor *may* be able to perform the action, what value should be returned. The default value is `true`.

* `:filter_with` - If set to `:error`, the query will raise an error on a match. If set to `:filter` the query will filter out unauthorized access. Valid values are :filter, :error The default value is `:filter`.

* `:validate?` (`t:boolean/0`) - Whether or not to treat an invalid action as a non-allowed action. The default value is `false`.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:pre_flight?` (`t:boolean/0`) - Whether or not this is a pre_flight check (which may perform optimized in-memory checks) or the final proper check. The default value is `true`.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument to `can/3`. See `Ash.Scope` for more.

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input being authorized

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries. If set to `true`, `:maybe` will not be returned. The default value is `true`.

* `:data` - The record or records specifically attempting to be acted upon.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:as_of` - A point in time to authorize "as of" (time travel). See `Ash.Query.as_of/2`.

* `:alter_source?` (`t:boolean/0`) - If set to `true`, the source being authorized is returned so it can be run. The default value is `false`.

* `:base_query` (`t:term/0`) - A base query on which to apply an generated filters

* `:no_check?` (`t:boolean/0`) - Whether or not authorization must pass at the strict/filter step, or if post-checks are allowed to be run The default value is `false`.

* `:on_must_pass_strict_check` (`t:term/0`) - Override the value returned when `no_check?` is `true` but a check must be run.

* `:atomic_changeset` (`t:term/0`) - A base query on which to apply an generated filters

* `:return_forbidden_error?` (`t:boolean/0`) - Whether or not to return a forbidden error in cases of not being authorized. The default value is `false`.

* `:log?` (`t:boolean/0`) - Whether or not to log the authorization result. The default value is `false`.

* `:log_policy_breakdown?` (`t:boolean/0`) - If set to `false`, suppresses policy breakdown logs, overriding the global `show_policy_breakdowns?` configuration.

* `:short_circuit?` (`t:boolean/0`) - For `can_do_all/3` and `can_do_all?/3`, whether to stop checking after the first failing check. Defaults to `false` for `can_do_all/3` and `true` for `can_do_all?/3`. The default value is `false`.

# `can_see_fields`

```elixir
@spec can_see_fields(
  Ash.Can.subject() | Ash.Resource.t(),
  actor() | Ash.Scope.t(),
  atom() | [atom()],
  Keyword.t()
) :: {:ok, %{required(atom()) =&gt; boolean()}} | {:error, term()}
```

Returns whether or not the actor can see each of the given fields.

Returns `{:ok, results}` where `results` maps each requested field to a
boolean. See `can_see_fields?/4` for the semantics, accepted subjects, and
options.

## Examples

    iex> Ash.can_see_fields(MyApp.Ticket, user, [:name, :internal_status])
    {:ok, %{name: true, internal_status: false}}

## See also

- `can_see_fields?/4` for the raising version returning a single boolean
- `Ash.Can.evaluate_field_policies/5` for raw results, where record-dependent fields are `{:filter, expr}` instead of collapsed via `:filter_is`

### Options

* `:filter_is` (`t:boolean/0`) - The result to use for fields whose visibility depends on the record they are read from, i.e their field policies resolved to a filter. The default `true` means "the actor can see this field, though not necessarily on every record". Set to `false` to only count fields the actor can see on every record. When `data` is provided, this only applies to fields whose filters could not be resolved against the record (only possible with `run_queries?: false`). The default value is `true`.

* `:data` (struct) - The record to evaluate record-dependent field policies against. When provided, fields whose visibility depends on the record are resolved by actually evaluating their filters against this record. For visibility across multiple records, read them and check for `%Ash.ForbiddenField{}` instead.

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries when resolving record-dependent fields against `data`. If `false`, filters are only evaluated against the record's in-memory values, and fields that cannot be resolved that way (e.g filters over unloaded relationships) fall back to `filter_is`. The default value is `true`.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input the field policies are evaluated against

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument. See `Ash.Scope` for more.

# `can_see_fields?`

```elixir
@spec can_see_fields?(
  Ash.Can.subject() | Ash.Resource.t(),
  actor() | Ash.Scope.t(),
  atom() | [atom()],
  Keyword.t()
) :: boolean() | no_return()
```

Returns whether or not the actor can see all of the given fields, or raises on errors.

Evaluates the field policies of each authorizer on the resource for the given
fields, in the context of the given action, query or changeset, without
needing any records in hand. Use this to shape a page or form up front, e.g
deciding whether to render a column at all.

Fields whose field policies are filter checks depend on the record they are
read from, and count as visible by default: "the actor can see this field,
though not necessarily on every record". Pass `filter_is: false` to only
count fields the actor can see on every record, or provide the record in
question via the `data` option (or a `{record, :action}` subject) to
actually evaluate those filters against it. Resolving against a record may
query the data layer for anything not evaluable from the record's loaded
values; pass `run_queries?: false` to prevent that, in which case
unresolvable fields fall back to `filter_is`. Primary keys are always
visible.

When you already have records read with authorization in hand, you
typically don't need this: their forbidden fields are already replaced with
`%Ash.ForbiddenField{}`. See `Ash.Authorizer.apply_field_level_auth/3` for
applying field policies to records built in memory.

## Accepted subjects

Accepts a resource (using its primary read action), an `{Resource, :action}`
tuple, or a query/changeset/action input, the same as `can?/3`. A
`{record, :read_action}` subject evaluates against that record, as if it
were passed as `data`.

## Examples

    iex> Ash.can_see_fields?(MyApp.Ticket, user, [:internal_status])
    false

    iex> Ash.can_see_fields?({MyApp.Ticket, :read}, admin, [:internal_status, :status])
    true

    # only count fields visible on *every* record
    iex> Ash.can_see_fields?(MyApp.Ticket, user, [:status], filter_is: false)
    false

    # evaluate record-dependent fields against a specific record
    iex> Ash.can_see_fields?({my_ticket, :read}, user, [:status])
    true

## See also

- `can_see_fields/4` for the non-raising version with per-field results
- `can?/3` for checking actions
- `d:Ash.Policy.Authorizer.field_policies` for defining field policies
- [Policies Guide](/documentation/topics/security/policies.md) for defining authorization policies

### Options

* `:filter_is` (`t:boolean/0`) - The result to use for fields whose visibility depends on the record they are read from, i.e their field policies resolved to a filter. The default `true` means "the actor can see this field, though not necessarily on every record". Set to `false` to only count fields the actor can see on every record. When `data` is provided, this only applies to fields whose filters could not be resolved against the record (only possible with `run_queries?: false`). The default value is `true`.

* `:data` (struct) - The record to evaluate record-dependent field policies against. When provided, fields whose visibility depends on the record are resolved by actually evaluating their filters against this record. For visibility across multiple records, read them and check for `%Ash.ForbiddenField{}` instead.

* `:run_queries?` (`t:boolean/0`) - Whether or not to run queries when resolving record-dependent fields against `data`. If `false`, filters are only evaluated against the record's in-memory values, and fields that cannot be resolved that way (e.g filters over unloaded relationships) fall back to `filter_is`. The default value is `true`.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant to use for authorization

* `:context` (`t:map/0`) - Context to set on the query/changeset/action_input the field policies are evaluated against

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Provides a default tenant and deep merges context (explicit opts take precedence). The actor is always taken from the second argument. See `Ash.Scope` for more.

# `context_to_opts`

> This function is deprecated. Converts a context map to opts to be passed into an action.
.

# `count`

```elixir
@spec count(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  {:ok, non_neg_integer()} | {:error, Ash.Error.t()}
```

Fetches the count of results that would be returned from a given query.

## Examples

    iex> MyApp.Post |> Ash.count()
    {:ok, 42}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.count()
    {:ok, 15}

## See also

- `count!/2` for the raising version
- `aggregate/3` for running multiple aggregates
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `count!`

```elixir
@spec count!(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  non_neg_integer() | no_return()
```

Fetches the count of results that would be returned from a given query, or raises an error.

## Examples

    iex> MyApp.Post |> Ash.count!()
    42

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.count!()
    15

## See also

- `count/2` for the non-raising version
- `aggregate!/3` for running multiple aggregates
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `create`

```elixir
@spec create(
  changeset_or_resource :: Ash.Changeset.t() | Ash.Resource.t(),
  params_or_opts :: map() | Keyword.t(),
  opts :: Keyword.t()
) ::
  {:ok, Ash.Resource.Record.t()}
  | {:ok, Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | {:error, term()}
```

Create a record.

## Examples

    iex> Ash.create(MyApp.Post, %{title: "Hello World", content: "..."})
    {:ok, %MyApp.Post{id: 1, title: "Hello World", content: "..."}}

    iex> changeset = Ash.Changeset.for_create(MyApp.User, :create, %{name: "John"})
    iex> Ash.create(changeset)
    {:ok, %MyApp.User{id: 1, name: "John"}}

    iex> Ash.create(MyApp.Post, %{title: "New Post"}, return_notifications?: true)
    {:ok, %MyApp.Post{id: 2, title: "New Post"}, [%Ash.Notifier.Notification{}]}

## See also

- `create!/3` for the raising version
- `d:Ash.Resource.Dsl.actions.create` for defining create actions
- `d:Ash.Resource.Dsl.attributes` for defining attributes
- [Create Actions Guide](/documentation/topics/actions/create-actions.md) for understanding create operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:upsert?` (`t:boolean/0`) - If a conflict is found based on the primary key, the record is updated in the database (requires upsert support) The default value is `false`.

* `:return_skipped_upsert?` (`t:boolean/0`) - If `true`, and a record was *not* upserted because its filter prevented the upsert, the original record (which was *not* upserted) will be returned. The default value is `false`.

* `:upsert_identity` (`t:atom/0`) - The identity to use when detecting conflicts for `upsert?`, e.g. `upsert_identity: :full_name`. By default, the primary key is used. Has no effect if `upsert?: true` is not provided

* `:upsert_fields` - The fields to upsert. If not set, the action's upsert_fields is used, and if that is not set, then any fields not being set to defaults are written.

* `:upsert_condition` (`t:term/0`) - An expression to check if the record should be updated when there's a conflict.

* `:touch_update_defaults?` (`t:boolean/0`) - Whether or not to apply update defaults (like `updated_at` timestamps) on upsert. Only relevant when `upsert?: true` is set. Set to `false` to skip touching update_default fields when an upsert results in an update. The default value is `true`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:load` (`t:term/0`) - A load statement to add onto the changeset

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

# `create!`

```elixir
@spec create!(
  changeset_or_resource :: Ash.Changeset.t() | Ash.Resource.t(),
  params_or_opts :: map() | Keyword.t(),
  opts :: Keyword.t()
) ::
  Ash.Resource.Record.t()
  | {Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | no_return()
```

Create a record. See `create/2` for more information.

## Examples

    iex> Ash.create!(MyApp.Post, %{title: "Hello World", content: "..."})
    %MyApp.Post{id: 1, title: "Hello World", content: "..."}

    iex> changeset = Ash.Changeset.for_create(MyApp.User, :create, %{name: "John"})
    iex> Ash.create!(changeset)
    %MyApp.User{id: 1, name: "John"}

    iex> Ash.create!(MyApp.Post, %{title: "New Post"}, return_notifications?: true)
    {%MyApp.Post{id: 2, title: "New Post"}, [%Ash.Notifier.Notification{}]}

## See also

- `create/3` for the non-raising version
- [Create Actions Guide](/documentation/topics/actions/create-actions.md) for understanding create operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

# `data_layer_query`

```elixir
@spec data_layer_query(Ash.Query.t(), opts :: Keyword.t()) ::
  {:ok, data_layer_query()} | {:error, Ash.Error.t()}
```

Gets the full query and any runtime calculations that would be loaded

## Pagination

When the query is paginated, `run` returns an `Ash.Page.Offset` or
`Ash.Page.Keyset` rather than a list, otherwise a list of records.

Pass whatever `run` returned to `load`, which loads relationships,
calculations and load-through attributes on the records and returns the same
shape it was given. `load` also accepts the raw rows of a data layer query
you executed yourself and builds the page from them. Passing `page.results`
instead of the page loses `more?`.

## Examples

    iex> query = MyApp.Post |> Ash.Query.filter(published: true)
    iex> Ash.data_layer_query(query)
    {:ok, %{query: #Ecto.Query<...>, ash_query: %Ash.Query{}, count: #Function<...>, run: #Function<...>, load: #Function<...>}}

    iex> MyApp.Post |> Ash.Query.limit(10) |> Ash.data_layer_query()
    {:ok, %{query: #Ecto.Query<...>, ...}}

## See also

- `data_layer_query!/2` for the raising version

# `data_layer_query!`

Gets the full query and any runtime calculations that would be loaded, raising any errors.

## Examples

    iex> query = MyApp.Post |> Ash.Query.filter(published: true)
    iex> Ash.data_layer_query!(query)
    %{query: #Ecto.Query<...>, ash_query: %Ash.Query{}, count: #Function<...>, run: #Function<...>, load: #Function<...>}

    iex> MyApp.Post |> Ash.Query.limit(10) |> Ash.data_layer_query!()
    %{query: #Ecto.Query<...>, ...}

## See also

- `data_layer_query/2` for the non-raising version

See `data_layer_query/2` for more.

# `destroy`

```elixir
@spec destroy(Ash.Changeset.t() | Ash.Resource.Record.t(), opts :: Keyword.t()) ::
  :ok
  | {:ok, Ash.Resource.Record.t()}
  | {:ok, [Ash.Notifier.Notification.t()]}
  | {:ok, Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | {:error, term()}
```

Destroy a record.

## Examples

    iex> Ash.destroy(post)
    :ok

    iex> changeset = Ash.Changeset.for_destroy(user, :archive)
    iex> Ash.destroy(changeset)
    {:ok, :ok}

    iex> Ash.destroy(post, return_destroyed?: true)
    {:ok, %MyApp.Post{id: 1, title: "Deleted Post"}}

    iex> Ash.destroy(user, return_notifications?: true)
    {:ok, [%Ash.Notifier.Notification{}]}

## See also

- `destroy!/2` for the raising version
- `d:Ash.Resource.Dsl.actions.destroy` for defining destroy actions
- [Destroy Actions Guide](/documentation/topics/actions/destroy-actions.md) for understanding destroy operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:return_destroyed?` (`t:boolean/0`) - If true, the destroyed record is included in the return result, e.g `{:ok, destroyed}` or `{:ok, destroyed, notifications}` The default value is `false`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:load` (`t:term/0`) - A load statement to add onto the changeset

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

# `destroy!`

```elixir
@spec destroy!(Ash.Changeset.t() | Ash.Resource.Record.t(), opts :: Keyword.t()) ::
  :ok
  | Ash.Resource.Record.t()
  | [Ash.Notifier.Notification.t()]
  | {Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | no_return()
```

Destroy a record. See `destroy/2` for more information.

## Examples

    iex> Ash.destroy!(post)
    :ok

    iex> changeset = Ash.Changeset.for_destroy(user, :archive)
    iex> Ash.destroy!(changeset)
    :ok

    iex> Ash.destroy!(post, return_destroyed?: true)
    %MyApp.Post{id: 1, title: "Deleted Post"}

    iex> Ash.destroy!(user, return_notifications?: true)
    [%Ash.Notifier.Notification{}]

## See also

- `destroy/2` for the non-raising version
- `d:Ash.Resource.Dsl.actions.destroy` for defining destroy actions
- [Destroy Actions Guide](/documentation/topics/actions/destroy-actions.md) for understanding destroy operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

# `exists`

```elixir
@spec exists(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  {:ok, boolean()} | {:error, Ash.Error.t()}
```

Returns whether or not the query would return any results.

## Examples

    iex> MyApp.Post |> Ash.exists()
    {:ok, true}

    iex> MyApp.Post |> Ash.Query.filter(published: false) |> Ash.exists()
    {:ok, false}

## See also

- `exists?/2` for the raising version
- `count/2` for getting the actual count
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations

# `exists?`

```elixir
@spec exists?(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  boolean() | no_return()
```

Returns whether or not the query would return any results, or raises an error.

## Examples

    iex> MyApp.Post |> Ash.exists?()
    true

    iex> MyApp.Post |> Ash.Query.filter(published: false) |> Ash.exists?()
    false

## See also

- `exists/2` for the non-raising version
- `count!/2` for getting the actual count
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations

# `first`

```elixir
@spec first(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, term()} | {:error, Ash.Error.t()}
```

Fetches the first value for a given field.

## Examples

    iex> MyApp.Post |> Ash.first(:title)
    {:ok, "Hello World"}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.first(:view_count)
    {:ok, 42}

## See also

- `first!/3` for the raising version
- `list/3` for getting all values of a field
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `first!`

```elixir
@spec first!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  term() | no_return()
```

Fetches the first value for a given field, or raises an error.

## Examples

    iex> MyApp.Post |> Ash.first!(:title)
    "Hello World"

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.first!(:view_count)
    42

## See also

- `first/3` for the non-raising version
- `list!/3` for getting all values of a field
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `get`

```elixir
@spec get(Ash.Resource.t(), term(), Keyword.t()) ::
  {:ok, Ash.Resource.Record.t() | nil} | {:error, term()}
```

Get a record by an identifier.

For a resource with a composite primary key, pass a keyword list or map, e.g
`Ash.get(MyResource, %{first_key: 1, second_key: 2})`

Additionally, a keyword list or map of keys matching an identity can be provided.

## Examples

    iex> Ash.get(MyApp.Post, 1)
    {:ok, %MyApp.Post{id: 1, title: "Hello World"}}

    iex> Ash.get(MyApp.User, %{email: "user@example.com"})
    {:ok, %MyApp.User{id: 5, email: "user@example.com"}}

    iex> Ash.get(MyApp.Post, %{first_key: 1, second_key: 2})
    {:ok, %MyApp.Post{first_key: 1, second_key: 2}}

## See also

- `get!/3` for the raising version
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations

## Options

* `:error?` (`t:boolean/0`) - Deprecated: Use not_found_error? instead. Whether or not an error should be returned or raised when the record is not found. If set to false, `nil` will be returned. Deprecated: This will be removed in 4.0. The default value is `true`.

* `:not_found_error?` (`t:boolean/0`) - Whether or not an error should be returned or raised when the record is not found. If set to false, `nil` will be returned. The default value is `true`.

* `:load` (`t:term/0`) - Fields or relationships to load in the query. See `Ash.Query.load/2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `get!`

```elixir
@spec get!(Ash.Resource.t(), term(), Keyword.t()) ::
  Ash.Resource.Record.t() | nil | no_return()
```

Get a record by an identifier, or raises an error. See `get/3` for more.

## Examples

    iex> Ash.get!(MyApp.Post, 1)
    %MyApp.Post{id: 1, title: "Hello World"}

    iex> Ash.get!(MyApp.User, %{email: "user@example.com"})
    %MyApp.User{id: 5, email: "user@example.com"}

    iex> Ash.get!(MyApp.Post, %{first_key: 1, second_key: 2})
    %MyApp.Post{first_key: 1, second_key: 2}

## See also

- `get/3` for the non-raising version
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations

# `list`

```elixir
@spec list(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, [term()]} | {:error, Ash.Error.t()}
```

Fetches a list of all values of a given field.

## Examples

    iex> MyApp.Post |> Ash.list(:title)
    {:ok, ["Hello World", "Another Post", "Final Post"]}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.list(:view_count)
    {:ok, [42, 15, 89]}

## See also

- `list!/3` for the raising version
- `first/3` for getting just the first value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `list!`

```elixir
@spec list!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  [term()] | no_return()
```

Fetches a list of all values of a given field or raises an error.

## Examples

    iex> MyApp.Post |> Ash.list!(:title)
    ["Hello World", "Another Post", "Final Post"]

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.list!(:view_count)
    [42, 15, 89]

## See also

- `list/3` for the non-raising version
- `first!/3` for getting just the first value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `load`

```elixir
@spec load(
  record_or_records ::
    record_or_records()
    | Ash.Page.page()
    | {:ok, record_or_records()}
    | {:ok, Ash.Page.page()}
    | {:error, term()}
    | :ok
    | nil,
  query :: load_statement(),
  opts :: Keyword.t()
) ::
  {:ok, Ash.Resource.Record.t() | [Ash.Resource.Record.t()] | :ok | nil}
  | {:error, term()}
```

Load fields or relationships on already fetched records.

Accepts a list of non-loaded fields and loads them on the provided records or a query, in
which case the loaded fields of the query are used. Relationship loads can be nested, for
example: `Ash.load(record, [posts: [:comments]])`.

## Examples

    iex> Ash.load(post, :comments)
    {:ok, %MyApp.Post{comments: [%MyApp.Comment{}, ...]}}

    iex> Ash.load(posts, [:author, :comments])
    {:ok, [%MyApp.Post{author: %MyApp.User{}, comments: [...]}, ...]}

    iex> Ash.load(user, [posts: [:comments]])
    {:ok, %MyApp.User{posts: [%MyApp.Post{comments: [...]}]}}

## See also

- `load!/3` for the raising version
- `d:Ash.Resource.Dsl.relationships` for defining relationships to load
- `d:Ash.Resource.Dsl.calculations` for defining calculations to load

## Options

* `:lazy?` (`t:boolean/0`) - If `true`, skip re-fetching a **relationship** that is already loaded on the
  record. Does not skip loading calculations, aggregates, or relationships that
  are `%Ash.NotLoaded{}`. Default `false`.  
      Ash.load!(author, posts: :author, lazy?: true) The default value is `false`.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `load!`

```elixir
@spec load!(
  record_or_records ::
    record_or_records()
    | Ash.Page.page()
    | {:ok, record_or_records()}
    | {:ok, Ash.Page.page()}
    | {:error, term()}
    | :ok
    | nil,
  query :: load_statement(),
  opts :: Keyword.t()
) :: Ash.Resource.Record.t() | [Ash.Resource.Record.t()] | nil | no_return()
```

Load fields or relationships on already fetched records. See `load/3` for more information.

## Examples

    iex> Ash.load!(post, :comments)
    %MyApp.Post{comments: [%MyApp.Comment{}, ...]}

    iex> Ash.load!(posts, [:author, :comments])
    [%MyApp.Post{author: %MyApp.User{}, comments: [...]}, ...]

    iex> Ash.load!(user, [posts: [:comments]])
    %MyApp.User{posts: [%MyApp.Post{comments: [...]}]}

## See also

- `load/3` for the non-raising version
- `d:Ash.Resource.Dsl.relationships` for defining relationships to load
- `d:Ash.Resource.Dsl.calculations` for defining calculations to load
- [Relationships Guide](/documentation/topics/resources/relationships.md) for understanding relationships
- [Calculations Guide](/documentation/topics/resources/calculations.md) for understanding calculations

# `max`

```elixir
@spec max(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, term()} | {:error, Ash.Error.t()}
```

Fetches the greatest of all values of a given field.

## Examples

    iex> MyApp.Post |> Ash.max(:view_count)
    {:ok, 1542}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.max(:created_at)
    {:ok, ~U[2023-12-25 10:30:00Z]}

## See also

- `max!/3` for the raising version
- `min/3` for getting the minimum value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `max!`

```elixir
@spec max!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  term() | no_return()
```

Fetches the greatest of all values of a given field or raises an error.

## Examples

    iex> MyApp.Post |> Ash.max!(:view_count)
    1542

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.max!(:created_at)
    ~U[2023-12-25 10:30:00Z]

## See also

- `max/3` for the non-raising version
- `min!/3` for getting the minimum value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `min`

```elixir
@spec min(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, term()} | {:error, Ash.Error.t()}
```

Fetches the least of all values of a given field.

## Examples

    iex> MyApp.Post |> Ash.min(:view_count)
    {:ok, 5}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.min(:created_at)
    {:ok, ~U[2023-01-01 08:00:00Z]}

## See also

- `min!/3` for the raising version
- `max/3` for getting the maximum value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `min!`

```elixir
@spec min!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  term() | no_return()
```

Fetches the least of all values of a given field or raises an error.

## Examples

    iex> MyApp.Post |> Ash.min!(:view_count)
    5

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.min!(:created_at)
    ~U[2023-01-01 08:00:00Z]

## See also

- `min/3` for the non-raising version
- `max!/3` for getting the maximum value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `page`

```elixir
@spec page(Ash.Page.page(), page_request()) ::
  {:ok, Ash.Page.page()}
  | {:ok, Ash.Page.page(), Ash.Query.t()}
  | {:error, Ash.Error.t() | String.t()}
```

Fetch a page relative to the provided page.

## Examples

    iex> Ash.page(page, :next)
    {:ok, %Ash.Page.Offset{results: [...], more?: true}}

    iex> Ash.page(page, :prev)
    {:ok, %Ash.Page.Offset{results: [...], more?: false}}

    iex> Ash.page(page, 3)
    {:ok, %Ash.Page.Offset{results: [...], offset: 40}}

## See also

- `page!/2` for the raising version

# `page!`

```elixir
@spec page!(Ash.Page.page(), page_request()) :: Ash.Page.page() | no_return()
```

Fetch a page relative to the provided page or raises an error

## Examples

    iex> Ash.page!(page, :next)
    %Ash.Page.Offset{results: [...], more?: true}

    iex> Ash.page!(page, :prev)
    %Ash.Page.Offset{results: [...], more?: false}

    iex> Ash.page!(page, 3)
    %Ash.Page.Offset{results: [...], offset: 40}

## See also

- `page/2` for the non-raising version

# `read`

```elixir
@spec read(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  {:ok, [Ash.Resource.Record.t()] | Ash.Page.page()}
  | {:ok, [Ash.Resource.Record.t()] | Ash.Page.page(), Ash.Query.t()}
  | {:error, term()}
```

Runs an `Ash.Query`.

For more information on building a query, see `Ash.Query`.

## Examples

    iex> Ash.read(MyApp.Post)
    {:ok, [%MyApp.Post{id: 1, title: "Hello"}, %MyApp.Post{id: 2, title: "World"}]}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.read()
    {:ok, [%MyApp.Post{id: 1, title: "Hello", published: true}]}

    iex> MyApp.Post |> Ash.Query.limit(5) |> Ash.read()
    {:ok, [%MyApp.Post{}, %MyApp.Post{}, ...]}

## See also

- `read!/2` for the raising version
- `d:Ash.Resource.Dsl.actions.read` for defining read actions
- `d:Ash.Resource.Dsl.actions.read.pagination` for pagination configuration
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:as_of` - A point in time to read "as of" (time travel). See `Ash.Query.as_of/2`.

* `:page` - Pagination options, see `Ash.read/2` for more.

* `:load` (`t:term/0`) - A load statement to add onto the query

* `:max_concurrency` (`t:non_neg_integer/0`) - The maximum number of processes allowed to be started for parallel loading of relationships and calculations. Defaults to `System.schedulers_online() * 2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:return_query?` (`t:boolean/0`) - If `true`, the query that was ultimately used is returned as a third tuple element.  
  The query goes through many potential changes during a request, potentially adding
  authorization filters, or replacing relationships for other data layers with their
  corresponding ids. This option can be used to get the true query that was sent to
  the data layer. The default value is `false`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

## Pagination

#### Limit/offset pagination
* `:offset` (`t:non_neg_integer/0`) - The number of records to skip from the beginning of the query

* `:limit` (`t:pos_integer/0`) - The number of records to include in the page

* `:filter` (`t:term/0`) - A filter to apply for pagination purposes, that should not be considered in the full count.  
  This is used by the liveview paginator to only fetch the records that were *already* on the
  page when refreshing data, to avoid pages jittering.

* `:count` (`t:boolean/0`) - Whether or not to return the page with a full count of all records

#### Keyset pagination
* `:before` (`t:String.t/0`) - Get records that appear before the provided keyset (mutually exclusive with `after`)

* `:after` (`t:String.t/0`) - Get records that appear after the provided keyset (mutually exclusive with `before`)

* `:limit` (`t:pos_integer/0`) - How many records to include in the page

* `:filter` (`t:term/0`) - See the `filter` option for offset pagination, this behaves the same.

* `:count` (`t:boolean/0`) - Whether or not to return the page with a full count of all records

# `read!`

```elixir
@spec read!(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  [Ash.Resource.Record.t()] | Ash.Page.page() | no_return()
```

Run an `Ash.Query`. See `read/2` for more.

## Examples

    iex> Ash.read!(MyApp.Post)
    [%MyApp.Post{id: 1, title: "Hello"}, %MyApp.Post{id: 2, title: "World"}]

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.read!()
    [%MyApp.Post{id: 1, title: "Hello", published: true}]

    iex> MyApp.Post |> Ash.Query.limit(5) |> Ash.read!()
    [%MyApp.Post{}, %MyApp.Post{}, ...]

## See also

- `read/2` for the non-raising version
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations

# `read_first`

```elixir
@spec read_first(
  resource_or_query :: Ash.Query.t() | Ash.Resource.t(),
  opts :: Keyword.t()
) ::
  {:ok, Ash.Resource.Record.t() | nil}
  | {:ok, Ash.Resource.Record.t() | nil, Ash.Query.t()}
  | {:error, Ash.Error.t()}
```

Runs a query on a resource, returning a first result, nil, or an error.

Query is automatically limited to only return one result, unlike `read_one/3`

## Examples

    iex> Ash.read_first(MyApp.Post)
    {:ok, %MyApp.Post{id: 1, title: "First Post"}}

    iex> MyApp.Post |> Ash.Query.sort(:created_at) |> Ash.read_first()
    {:ok, %MyApp.Post{id: 1, created_at: ~U[2023-01-01 00:00:00Z]}}

    iex> MyApp.Post |> Ash.Query.filter(published: false) |> Ash.read_first()
    {:ok, nil}

## See also

- `read_first!/2` for the raising version

## Options

* `:not_found_error?` (`t:boolean/0`) - Whether or not to return an `Ash.Error.Query.NotFound` if no record is found. The default value is `false`.

* `:as_of` - A point in time to read "as of" (time travel). See `Ash.Query.as_of/2`.

* `:page` - Pagination options, see `Ash.read/2` for more.

* `:load` (`t:term/0`) - A load statement to add onto the query

* `:max_concurrency` (`t:non_neg_integer/0`) - The maximum number of processes allowed to be started for parallel loading of relationships and calculations. Defaults to `System.schedulers_online() * 2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:return_query?` (`t:boolean/0`) - If `true`, the query that was ultimately used is returned as a third tuple element.  
  The query goes through many potential changes during a request, potentially adding
  authorization filters, or replacing relationships for other data layers with their
  corresponding ids. This option can be used to get the true query that was sent to
  the data layer. The default value is `false`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `read_first!`

```elixir
@spec read_first!(
  resource_or_query :: Ash.Query.t() | Ash.Resource.t(),
  opts :: Keyword.t()
) ::
  Ash.Resource.Record.t() | nil
```

Runs an Ash query, returning the first result or nil, or raising an error. See `read_first/2` for more.

## Examples

    iex> Ash.read_first!(MyApp.Post)
    %MyApp.Post{id: 1, title: "First Post"}

    iex> MyApp.Post |> Ash.Query.sort(:created_at) |> Ash.read_first!()
    %MyApp.Post{id: 1, created_at: ~U[2023-01-01 00:00:00Z]}

    iex> MyApp.Post |> Ash.Query.filter(published: false) |> Ash.read_first!()
    nil

## See also

- `read_first/2` for the non-raising version

# `read_one`

```elixir
@spec read_one(
  resource_or_query :: Ash.Query.t() | Ash.Resource.t(),
  opts :: Keyword.t()
) ::
  {:ok, Ash.Resource.Record.t() | nil}
  | {:ok, Ash.Resource.Record.t() | nil, Ash.Query.t()}
  | {:error, Ash.Error.t()}
```

Runs a query on a resource, returning a single result, nil, or an error.

If more than one result would be returned, an error is returned instead.

## Examples

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.read_one()
    {:ok, %MyApp.Post{id: 1, published: true}}

    iex> MyApp.User |> Ash.Query.filter(email: "nonexistent@example.com") |> Ash.read_one()
    {:ok, nil}

## See also

- `read_one!/2` for the raising version

## Options

* `:not_found_error?` (`t:boolean/0`) - Whether or not to return an `Ash.Error.Query.NotFound` if no record is found. The default value is `false`.

* `:as_of` - A point in time to read "as of" (time travel). See `Ash.Query.as_of/2`.

* `:page` - Pagination options, see `Ash.read/2` for more.

* `:load` (`t:term/0`) - A load statement to add onto the query

* `:max_concurrency` (`t:non_neg_integer/0`) - The maximum number of processes allowed to be started for parallel loading of relationships and calculations. Defaults to `System.schedulers_online() * 2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:return_query?` (`t:boolean/0`) - If `true`, the query that was ultimately used is returned as a third tuple element.  
  The query goes through many potential changes during a request, potentially adding
  authorization filters, or replacing relationships for other data layers with their
  corresponding ids. This option can be used to get the true query that was sent to
  the data layer. The default value is `false`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `read_one!`

```elixir
@spec read_one!(
  resource_or_query :: Ash.Query.t() | Ash.Resource.t(),
  opts :: Keyword.t()
) ::
  Ash.Resource.Record.t() | nil
```

Runs an ash query, returning a single result or raise an error. See `read_one/2` for more.

## Examples

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.read_one!()
    %MyApp.Post{id: 1, published: true}

    iex> MyApp.User |> Ash.Query.filter(email: "nonexistent@example.com") |> Ash.read_one!()
    nil

## See also

- `read_one/2` for the non-raising version

# `reload`

```elixir
@spec reload(record :: Ash.Resource.Record.t(), opts :: Keyword.t()) ::
  {:ok, Ash.Resource.Record.t()} | {:error, Ash.Error.t()}
```

Refetches a record by primary key. See `get/2` for more.

## Examples

    iex> Ash.reload(post)
    {:ok, %MyApp.Post{id: 1, title: "Updated Title", updated_at: ~U[2023-12-25 10:30:00Z]}}

    iex> Ash.reload(user, load: [:posts])
    {:ok, %MyApp.User{id: 1, posts: [%MyApp.Post{}, ...]}}

## See also

- `reload!/2` for the raising version

# `reload!`

```elixir
@spec reload!(record :: Ash.Resource.Record.t(), opts :: Keyword.t()) ::
  Ash.Resource.Record.t() | no_return()
```

Refetches a record by primary key or raises an error. See `reload/2` for more.

## Examples

    iex> Ash.reload!(post)
    %MyApp.Post{id: 1, title: "Updated Title", updated_at: ~U[2023-12-25 10:30:00Z]}

    iex> Ash.reload!(user, load: [:posts])
    %MyApp.User{id: 1, posts: [%MyApp.Post{}, ...]}

## See also

- `reload/2` for the non-raising version
- `d:Ash.Resource.Dsl.relationships` for defining relationships to load

# `run_action`

```elixir
@spec run_action(input :: Ash.ActionInput.t(), opts :: Keyword.t()) ::
  :ok | {:ok, term()} | {:error, Ash.Error.t()}
```

Runs a generic action.

## Examples

    iex> input = Ash.ActionInput.for_action(MyApp.Post, :send_email, %{email: "test@example.com"})
    iex> Ash.run_action(input)
    {:ok, :ok}

    iex> input = Ash.ActionInput.for_action(MyApp.Calculator, :calculate_tax, %{amount: 100})
    iex> Ash.run_action(input)
    {:ok, 8.25}

## See also

- `run_action!/2` for the raising version
- `d:Ash.Resource.Dsl.actions.action` for defining generic actions
- [Generic Actions Guide](/documentation/topics/actions/generic-actions.md) for understanding generic actions
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:actor` (`t:term/0`) - The actor for handling `^actor/1` templates, supplied to calculation context.

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol. Will overwrite any actor, tenant or context provided. See `Ash.Context` for more.

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant, supplied to calculation context.

* `:as_of` - A point in time to run "as of" (time travel). See `Ash.Query.as_of/2`.

* `:authorize?` (`t:boolean/0`) - Whether or not the request should be authorized.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer, provided to the calculation context.

* `:domain` (`Ash.Domain`) - The domain to use for the action

* `:context` (`t:map/0`) - Context to set on the action input

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:load` (`t:term/0`) - A load statement to apply on the resulting records after the action is invoked.

# `run_action!`

```elixir
@spec run_action!(input :: Ash.ActionInput.t(), opts :: Keyword.t()) ::
  term() | no_return()
```

Runs a generic action or raises an error. See `run_action/2` for more

## Examples

    iex> input = Ash.ActionInput.for_action(MyApp.Post, :send_email, %{email: "test@example.com"})
    iex> Ash.run_action!(input)
    :ok

    iex> input = Ash.ActionInput.for_action(MyApp.Calculator, :calculate_tax, %{amount: 100})
    iex> Ash.run_action!(input)
    8.25

## See also

- `run_action/2` for the non-raising version
- `d:Ash.Resource.Dsl.actions.action` for defining generic actions
- [Generic Actions Guide](/documentation/topics/actions/generic-actions.md) for understanding generic actions
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

# `stream!`

```elixir
@spec stream!(query :: Ash.Query.t() | Ash.Resource.t(), opts :: Keyword.t()) ::
  Enumerable.t(Ash.Resource.Record.t())
```

Streams the results of a query.

## Strategies

There are three strategies supported, and the best one available is always chosen. They are,
in order from best to worst:

- `:keyset`
- `:offset`
- `:full_read`

By default, only `:keyset` is supported. If you want to allow worse strategies to be used, pass
the worst one you wish to allow as the `allow_stream_with` option, i.e `allow_stream_with: :full_read`.
If you wish to specify a specific strategy to use, pass `stream_with: :strategy_name`.

### Keyset

This utilizes keyset pagination to accomplish this stream. The action must support keyset pagination.
This is the most efficient way to stream a query, because it works by using filters which can benefit
from indexes in the data layer.

### Offset

This utilizes offset/limit to accomplish this stream. If the action supports offset pagination, that will
be used. Otherwise, if the data layer supports limit/offset, then explicit limits/offsets will be used.
This is a much less efficient way of streaming a resource than `keyset`. To use limit/offset to reliably
stream, a sort must always be applied, and limit/offset in the data layer will generally require sorting
the entire table to figure out what is in each batch.

### Full Read

This reads the entire table into memory with no limit. This is, generally speaking, the least efficient.

## Examples

    iex> MyApp.Post |> Ash.stream!() |> Enum.take(10)
    [%MyApp.Post{}, %MyApp.Post{}, ...]

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.stream!(strategy: :keyset) |> Enum.map(& &1.title)
    ["Hello World", "Another Post", ...]

    iex> MyApp.Post |> Ash.stream!(strategy: :offset, batch_size: 50) |> Stream.filter(& &1.likes > 10) |> Enum.to_list()
    [%MyApp.Post{likes: 15}, ...]

## See also

- `read/2` for non-streaming reads
- `d:Ash.Resource.Dsl.actions.read` for defining read actions
- `d:Ash.Resource.Dsl.actions.read.pagination` for pagination configuration

## Options

* `:batch_size` (`t:integer/0`) - How many records to request in each query run. Defaults to the pagination limits on the resource, or 250.

* `:allow_stream_with` - The 'worst' strategy allowed to be used to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read The default value is `:keyset`.

* `:stream_with` - The specific strategy to use to fetch records. See `Ash.stream!/2` docs for more. Valid values are :keyset, :offset, :full_read

* `:as_of` - A point in time to read "as of" (time travel). See `Ash.Query.as_of/2`.

* `:load` (`t:term/0`) - A load statement to add onto the query

* `:max_concurrency` (`t:non_neg_integer/0`) - The maximum number of processes allowed to be started for parallel loading of relationships and calculations. Defaults to `System.schedulers_online() * 2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `sum`

```elixir
@spec sum(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  {:ok, number()} | {:error, Ash.Error.t()}
```

Fetches the sum of a given field.

## Examples

    iex> MyApp.Post |> Ash.sum(:view_count)
    {:ok, 1542}

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.sum(:likes)
    {:ok, 238}

## See also

- `sum!/3` for the raising version
- `avg/3` for getting the average value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources
- [Read Actions Guide](/documentation/topics/actions/read-actions.md) for understanding read operations
- [Aggregates Guide](/documentation/topics/resources/aggregates.md) for resource-level aggregates

# `sum!`

```elixir
@spec sum!(Ash.Query.t() | Ash.Resource.t(), atom(), Keyword.t()) ::
  number() | no_return()
```

Fetches the sum of a given field or raises an error.

## Examples

    iex> MyApp.Post |> Ash.sum!(:view_count)
    1542

    iex> MyApp.Post |> Ash.Query.filter(published: true) |> Ash.sum!(:likes)
    238

## See also

- `sum/3` for the non-raising version
- `avg!/3` for getting the average value
- `d:Ash.Resource.Dsl.aggregates` for defining aggregates on resources

# `transact`

```elixir
@spec transact(
  resource_or_resources :: Ash.Resource.t() | [Ash.Resource.t()],
  func :: (-&gt; term()),
  opts :: Keyword.t()
) ::
  {:ok, term()}
  | {:ok, term(), [Ash.Notifier.Notification.t()]}
  | {:error, term()}
```

Wraps the execution of the function in a transaction with the resource's data_layer.

Collects notifications during the function's execution and sends them if the transaction was successful.

## Examples

    iex> Ash.transact(MyApp.Post, fn ->
    ...>   post = Ash.create!(MyApp.Post, %{title: "Hello"})
    ...>   Ash.update!(post, %{content: "World"})
    ...> end)
    {:ok, %MyApp.Post{title: "Hello", content: "World"}}

    # Automatic rollback on error

    iex> Ash.transact(MyApp.Post, fn ->
    ...>   Ash.create(MyApp.Post, %{title: "Valid Post"})
    ...>   {:error, :something_went_wrong}
    ...> end)
    {:error, :something_went_wrong}

    # Transaction was automatically rolled back, no post was created

    iex> Ash.transact(MyApp.Post, fn ->
    ...>   Ash.create!(MyApp.Post, %{title: "Test"})
    ...> end, return_notifications?: true)
    {:ok, %MyApp.Post{title: "Test"}, [%Ash.Notifier.Notification{}]}

## See also

- [Actions Guide](/documentation/topics/actions/actions.md) for understanding action concepts
- [Development Testing Guide](/documentation/topics/development/testing.md) for testing with transactions

## Options

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant, placed on the transaction reason for data layers that select a connection per tenant.

* `:timeout` (`t:timeout/0`) - The time in milliseconds (as an integer) to wait for the transaction to finish or `:infinity` to wait indefinitely.  
  If not specified then default behaviour is adapter specific - for `Ecto`-based data layers it will be `15_000`.

* `:return_notifications?` (`t:boolean/0`) - Use this if you want to manually handle sending notifications.  
  If true the returned tuple will contain notifications list as the last element.  
  To send notifications use `Ash.Notifier.notify(notifications)`. It sends any notifications that can be sent, and returns the rest. The default value is `false`.

# `transaction`

> This function is deprecated.  Use Ash.transact/3 instead..

```elixir
@spec transaction(
  resource_or_resources :: Ash.Resource.t() | [Ash.Resource.t()],
  func :: (-&gt; term()),
  opts :: Keyword.t()
) ::
  {:ok, term()}
  | {:ok, term(), [Ash.Notifier.Notification.t()]}
  | {:error, term()}
```

Wraps the execution of the function in a transaction with the resource's data_layer.

Collects notifications during the function's execution and sends them if the transaction was successful.

## Examples

    iex> Ash.transaction(MyApp.Post, fn ->
    ...>   post = Ash.create!(MyApp.Post, %{title: "Hello"})
    ...>   Ash.update!(post, %{content: "World"})
    ...> end)
    {:ok, %MyApp.Post{title: "Hello", content: "World"}}

    iex> Ash.transaction([MyApp.User, MyApp.Post], fn ->
    ...>   user = Ash.create!(MyApp.User, %{name: "John"})
    ...>   Ash.create!(MyApp.Post, %{title: "Hello", author_id: user.id})
    ...> end)
    {:ok, %MyApp.Post{title: "Hello"}}

    iex> Ash.transaction(MyApp.Post, fn ->
    ...>   Ash.create!(MyApp.Post, %{title: "Test"})
    ...> end, return_notifications?: true)
    {:ok, %MyApp.Post{title: "Test"}, [%Ash.Notifier.Notification{}]}

## See also

- `Ash.transact/3` - recommended replacement that always rolls back on error
- [Actions Guide](/documentation/topics/actions/actions.md) for understanding action concepts
- [Development Testing Guide](/documentation/topics/development/testing.md) for testing with transactions

## Options

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - The tenant, placed on the transaction reason for data layers that select a connection per tenant.

* `:timeout` (`t:timeout/0`) - The time in milliseconds (as an integer) to wait for the transaction to finish or `:infinity` to wait indefinitely.  
  If not specified then default behaviour is adapter specific - for `Ecto`-based data layers it will be `15_000`.

* `:return_notifications?` (`t:boolean/0`) - Use this if you want to manually handle sending notifications.  
  If true the returned tuple will contain notifications list as the last element.  
  To send notifications use `Ash.Notifier.notify(notifications)`. It sends any notifications that can be sent, and returns the rest. The default value is `false`.

# `unpaginated_read`

```elixir
@spec unpaginated_read(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  {:ok, [Ash.Resource.Record.t()]}
  | {:ok, [Ash.Resource.Record.t()], Ash.Query.t()}
  | {:error, term()}
```

Runs an `Ash.Query` without pagination, returning every record it matches.

The read action runs as usual, including its preparations and authorization, but its
pagination is skipped. Pagination being `required?` doesn't apply, its `default_limit`
isn't used, and any page options on the query are ignored. A limit set with
`Ash.Query.limit/2` still applies.

Use this when your own code needs every record a query matches from an action that
paginates, like for an export, or to compute something across all of them.

> ### Don't use this to bypass a pagination requirement {: .warning}
>
> An action that requires pagination is declaring that callers shouldn't read it all at
> once. API extensions, and anything else that reads on behalf of a client, must not use
> this to get around pagination that an action defines.

## Examples

    iex> Ash.unpaginated_read(MyApp.Post)
    {:ok, [%MyApp.Post{}, %MyApp.Post{}, ...]}

## See also

- `unpaginated_read!/2` for the raising version
- `read/2` for reading with pagination

## Options

* `:as_of` - A point in time to read "as of" (time travel). See `Ash.Query.as_of/2`.

* `:load` (`t:term/0`) - A load statement to add onto the query

* `:max_concurrency` (`t:non_neg_integer/0`) - The maximum number of processes allowed to be started for parallel loading of relationships and calculations. Defaults to `System.schedulers_online() * 2`

* `:lock` (`t:term/0`) - A lock statement to add onto the query

* `:return_query?` (`t:boolean/0`) - If `true`, the query that was ultimately used is returned as a third tuple element.  
  The query goes through many potential changes during a request, potentially adding
  authorization filters, or replacing relationships for other data layers with their
  corresponding ids. This option can be used to get the true query that was sent to
  the data layer. The default value is `false`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:reuse_values?` (`t:boolean/0`) - If `true`, allow **calculations** to use attributes and other dependencies
  already on the struct instead of refetching from the data layer. Default
  `false` (prefer persisted data; avoids stale structs acting as an implicit
  cache).  
      Ash.load!(user, :full_name, reuse_values?: true) The default value is `false`.

* `:strict?` (`t:boolean/0`) - If set to true, only specified attributes will be loaded when passing
    a list of fields to fetch on a relationship, which allows for more
    optimized data-fetching.  
    See `Ash.Query.load/2`. The default value is `false`.

* `:authorize_with` - If set to `:error`, instead of applying authorization filters as a filter, any records not matching the authorization filter will cause an error to be returned. Valid values are :filter, :error The default value is `:filter`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

# `unpaginated_read!`

```elixir
@spec unpaginated_read!(Ash.Query.t() | Ash.Resource.t(), Keyword.t()) ::
  [Ash.Resource.Record.t()] | no_return()
```

Runs an `Ash.Query` without pagination or raises an error. See `unpaginated_read/2` for more.

## Examples

    iex> Ash.unpaginated_read!(MyApp.Post)
    [%MyApp.Post{}, %MyApp.Post{}, ...]

## See also

- `unpaginated_read/2` for the non-raising version

# `update`

```elixir
@spec update(
  changeset_or_record :: Ash.Changeset.t() | Ash.Resource.Record.t(),
  params_or_opts :: map() | Keyword.t(),
  opts :: Keyword.t()
) ::
  {:ok, Ash.Resource.Record.t()}
  | {:ok, Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | {:error, term()}
```

Update a record.

## Examples

    iex> Ash.update(post, %{title: "Updated Title"})
    {:ok, %MyApp.Post{id: 1, title: "Updated Title"}}

    iex> changeset = Ash.Changeset.for_update(user, :update, %{name: "Jane"})
    iex> Ash.update(changeset)
    {:ok, %MyApp.User{id: 1, name: "Jane"}}

    iex> Ash.update(post, %{content: "New content"}, return_notifications?: true)
    {:ok, %MyApp.Post{id: 1, content: "New content"}, [%Ash.Notifier.Notification{}]}

## See also

- `update!/3` for the raising version
- `d:Ash.Resource.Dsl.actions.update` for defining update actions
- `d:Ash.Resource.Dsl.changes` for defining changes
- [Update Actions Guide](/documentation/topics/actions/update-actions.md) for understanding update operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

## Options

* `:params` (`t:map/0`) - Parameters to supply, ignored if the input is a changeset, only used when an identifier is given.

* `:atomic_upgrade?` (`t:boolean/0`) - If true the action will be done atomically if it can (and is configured to do so), ignoring the in memory transformations and validations. You should not generally need to disable this. The default value is `true`.

* `:domain` (`Ash.Domain`) - The domain to use.

* `:timeout` (`t:timeout/0`) - A positive integer, or `:infinity`. If none is provided, the timeout configured on the domain is used.

* `:tracer` (one or a list of module that adopts `Ash.Tracer`) - A tracer that implements the `Ash.Tracer` behaviour. See that module for more.

* `:action` (`t:term/0`) - The action to use, either an Action struct or the name of the action

* `:authorize?` - If an actor option is provided (even if it is `nil`), authorization happens automatically. If not, this flag can be used to authorize with no user.

* `:context` (`t:map/0`) - Context to set on the query, changeset, or input

* `:tenant` (value that implements the `Ash.ToTenant` protocol) - A tenant to set on the query or changeset

* `:as_of` - A point in time to run the action "as of" (time travel). See `Ash.Query.as_of/2`.

* `:actor` (`t:term/0`) - If an actor is provided, it will be used in conjunction with the authorizers of a resource to authorize access

* `:scope` (`t:term/0`) - A value that implements the `Ash.Scope.ToOpts` protocol, for passing around actor/tenant/context in a single value. See `Ash.Scope.ToOpts` for more.

* `:return_notifications?` (`t:boolean/0`) - Use this if you're running ash actions in your own transaction and you want to manually handle sending notifications.  
  If a transaction is ongoing, and this is false, notifications will be discarded, otherwise
  the return value is `{:ok, result, notifications}` (or `{:ok, notifications}`)  
  To send notifications later, use `Ash.Notifier.notify(notifications)`. It sends any notifications
  that can be sent, and returns the rest. The default value is `false`.

* `:rollback_on_error?` (`t:boolean/0`) - Whether or not to rollback the transaction on error, if the resource is in a transaction.  
  If the action has `transaction? false` this option has no effect. If an error is returned from the
  data layer and the resource is in a transaction, the transaction is always rolled back, regardless. The default value is `true`.

* `:notification_metadata` (`t:term/0`) - Metadata to be merged into the metadata field for all notifications sent from this operation. The default value is `%{}`.

* `:skip_unknown_inputs` - A list of inputs that, if provided, will be ignored if they are not recognized by the action. Use `:*` to indicate all unknown keys.

* `:load` (`t:term/0`) - A load statement to add onto the changeset

* `:strict?` (`t:boolean/0`) - If set to true, only the fields listed for a relationship in `load` are loaded on it,
  as with the `strict?` option to `Ash.load/3`. The default value is `false`.

# `update!`

```elixir
@spec update!(
  changeset_or_record :: Ash.Changeset.t() | Ash.Resource.Record.t(),
  params_or_opts :: map() | Keyword.t(),
  opts :: Keyword.t()
) ::
  Ash.Resource.Record.t()
  | {Ash.Resource.Record.t(), [Ash.Notifier.Notification.t()]}
  | no_return()
```

Update a record. See `update/2` for more information.

## Examples

    iex> Ash.update!(post, %{title: "Updated Title"})
    %MyApp.Post{id: 1, title: "Updated Title"}

    iex> changeset = Ash.Changeset.for_update(user, :update, %{name: "Jane"})
    iex> Ash.update!(changeset)
    %MyApp.User{id: 1, name: "Jane"}

    iex> Ash.update!(post, %{content: "New content"}, return_notifications?: true)
    {%MyApp.Post{id: 1, content: "New content"}, [%Ash.Notifier.Notification{}]}

## See also

- `update/3` for the non-raising version
- `d:Ash.Resource.Dsl.actions.update` for defining update actions
- [Update Actions Guide](/documentation/topics/actions/update-actions.md) for understanding update operations
- [Actions Guide](/documentation/topics/actions/actions.md) for general action concepts

# `update_many`

```elixir
@spec update_many(
  Enumerable.t({Ash.Resource.Record.t() | term(), map()}),
  Ash.Resource.t(),
  action :: atom(),
  opts :: Keyword.t()
) :: Ash.BulkResult.t()
```

Updates each of the given records with its own distinct input.

Accepts a list of `{record_or_identifier, input}` tuples. Each record is updated with its own
`input` map. When every change can be made atomic and the data layer supports it, the whole set
is applied as a single operation (e.g. one SQL `MERGE`).

A `{record_or_identifier, input}` whose record no longer exists becomes a per-row error:
`Ash.Error.Changes.StaleRecord` when given a record, `Ash.Error.Query.NotFound` when given a
bare identifier.

Returns an `Ash.BulkResult`.

## Options

  * `:strategy` - One or more of `:atomic`, `:atomic_batches`, and `:stream`
    (default `[:atomic_batches]`). Tried in that order; only the ones you list are allowed.
    * `:atomic` - apply the whole input in a single pass (one statement per shared atomics/filter
      group). No batching.
    * `:atomic_batches` - chunk the input into `:batch_size` batches first, each applied atomically.
      This is the default, so large inputs stay within the data layer's parameter limits.
    * `:stream` - update records one at a time, for changes that can't be made atomic (or data
      layers without atomic update support). Without `:stream`, such a change fails the operation
      with a single error instead.
  * `:batch_size` - Batch size to use under the `:atomic_batches` strategy (default `1000`).
  * `:return_records?` - Whether to return the updated records (default `false`).
  * `:return_errors?` - Whether to return per-row errors (default `false`).
  * `:notify?` - Whether to send notifications (default `false`). Like other bulk actions, the
    atomic path emits the resource-level notifier notifications (per-record `after_action` hooks
    force a non-atomic action and run on the streaming path instead).
  * `:return_notifications?` - Whether to return notifications instead of sending them
    (default `false`).
  * `:select` - The fields to return when `return_records?: true`.
  * Plus the usual `:actor`, `:tenant`, `:authorize?`, `:context`, `:timeout` and `:domain`
    options.

# `update_many!`

```elixir
@spec update_many!(
  Enumerable.t({Ash.Resource.Record.t() | term(), map()}),
  Ash.Resource.t(),
  action :: atom(),
  opts :: Keyword.t()
) :: Ash.BulkResult.t() | no_return()
```

Updates each of the given records with its own distinct input, raising on error.

See `update_many/4` for more.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
