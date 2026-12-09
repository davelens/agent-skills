# `Ash.Tracer`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/tracer/tracer.ex#L5)

A behaviour for implementing tracing for an Ash application.

# `authorization_operation`

```elixir
@type authorization_operation() :: :run_checks | :authorize_related | :runtime_check
```

# `metadata`

```elixir
@type metadata() ::
  %{
    domain: nil | module(),
    resource: nil | module(),
    actor: term(),
    tenant: term(),
    action: atom(),
    authorize?: boolean()
  }
  | map()
```

# `span_type`

```elixir
@type span_type() ::
  :action
  | [:authorization | authorization_operation()]
  | :bulk_create
  | :bulk_update
  | :bulk_destroy
  | :bulk_batch
  | :changeset
  | :query
  | :calculate
  | :request_step
  | :change
  | :validation
  | :preparation
  | :custom
  | :notifier
  | :before_transaction
  | :before_action
  | :after_transaction
  | :after_action
  | {:custom, atom()}
  | term()
```

# `t`

```elixir
@type t() :: module()
```

# `get_span_context`

```elixir
@callback get_span_context() :: term()
```

# `set_error`
*optional* 

```elixir
@callback set_error(Exception.t()) :: :ok
```

# `set_error`
*optional* 

```elixir
@callback set_error(Exception.t(), Keyword.t()) :: :ok
```

# `set_handled_error`
*optional* 

```elixir
@callback set_handled_error(Exception.t(), Keyword.t()) :: :ok
```

# `set_metadata`

```elixir
@callback set_metadata(span_type(), metadata()) :: :ok
```

Set metadata for the current span.

This may be called multiple times per span, and should ideally merge with previous metadata.

# `set_span_context`

```elixir
@callback set_span_context(term()) :: :ok
```

# `start_span`

```elixir
@callback start_span(span_type(), name :: String.t()) :: :ok
```

# `stop_span`

```elixir
@callback stop_span() :: :ok
```

# `trace_type?`
*optional* 

```elixir
@callback trace_type?(span_type()) :: boolean()
```

# `get_span_context`

```elixir
@spec get_span_context(nil | module()) :: term()
```

# `set_error`

```elixir
@spec set_error(nil | module() | [module()], Exception.t()) :: :ok
```

# `set_error`

```elixir
@spec set_error(nil | module() | [module()], Exception.t(), Keyword.t()) :: :ok
```

# `set_handled_error`

```elixir
@spec set_handled_error(nil | module() | [module()], Exception.t(), Keyword.t()) ::
  :ok
```

# `set_metadata`

```elixir
@spec set_metadata(
  nil | module() | [module()],
  span_type(),
  metadata() | (-&gt; metadata())
) :: :ok
```

# `set_span_context`

```elixir
@spec set_span_context(nil | module(), term()) :: :ok
```

# `span`
*macro* 

# `start_span`

```elixir
@spec start_span(
  nil | module() | [module()],
  span_type(),
  String.t() | (-&gt; String.t())
) :: :ok
```

# `stop_span`

```elixir
@spec stop_span(nil | module() | [module()]) :: :ok
```

# `telemetry_span`
*macro* 

# `trace_type?`

```elixir
@spec trace_type?(module(), span_type()) :: boolean()
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
