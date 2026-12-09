# `Broadway.Message`
[🔗](https://github.com/dashbitco/broadway/blob/v1.3.1/lib/broadway/message.ex#L1)

This struct holds all information about a message.

A message is first created by the producers. It is then
sent downstream and gets updated multiple times, either
by a module implementing the `Broadway` behaviour
through the `c:Broadway.handle_message/3` callback
or internally by one of the built-in stages of Broadway.

Instead of modifying the struct directly, you should use the functions
provided by this module to manipulate messages. However, if you are implementing
a `Broadway.Producer` of your own, see `t:t/0` to see what fields you should set.

# `acknowledger`
*since 1.1.0* 

```elixir
@type acknowledger() :: {module(), ack_ref :: term(), data :: term()}
```

The acknowledger of the message.

This tuple contains:

  * A module implementing the `Broadway.Acknowledger` behaviour.

  * An ack reference that is passed to the `c:Broadway.Acknowledger.ack/3`
    callback. See `c:Broadway.Acknowledger.ack/3` for more information.

  * An arbitrary term that is passed to the optional
    `c:Broadway.Acknowledger.configure/3` callback.

# `t`

```elixir
@type t() :: %Broadway.Message{
  acknowledger: acknowledger(),
  batch_key: term(),
  batch_mode: :bulk | :flush,
  batcher: atom(),
  data: term(),
  metadata: %{optional(atom()) =&gt; term()},
  status:
    :ok
    | {:failed, reason :: term()}
    | {:throw | :error | :exit, term(), Exception.stacktrace()}
}
```

The Broadway message struct.

Most of these fields are manipulated by Broadway itself. You can
*read* the `:metadata` field, and you can use the functions in this
module to update most of the other fields. If you are implementing
your own producer, see the `Broadway.Producer` documentation
for more information on how to create and manipulate message structs.

# `ack_immediately`
*since 0.5.0* 

```elixir
@spec ack_immediately(message :: t()) :: t()
@spec ack_immediately(messages :: [t(), ...]) :: [t(), ...]
```

Immediately acknowledges the given message or list of messages.

This function can be used to acknowledge a message (or list of messages)
immediately without waiting for the rest of the pipeline.

Acknowledging a message sets that message's acknowledger to a no-op
acknowledger so that it's safe to ack at the end of the pipeline.

Returns the updated acked message if a message is passed in,
or the updated list of acked messages if a list of messages is passed in.

# `configure_ack`
*since 0.5.0* 

```elixir
@spec configure_ack(message :: t(), options :: keyword()) :: t()
```

Configures the acknowledger of this message.

This function calls the `c:Broadway.Acknowledger.configure/3` callback to
change the configuration of the acknowledger for the given `message`.

This function can only be called if the acknowledger implements the `configure/3`
callback. If it doesn't, an error is raised.

# `failed`

```elixir
@spec failed(message :: t(), reason :: term()) :: t()
```

Mark a message as failed.

Failed messages are sent directly to the related acknowledger at the end
of this step and therefore they're not forwarded to the next step in the
pipeline.

Failing a message does not emit any log but it does trigger the
`c:Broadway.handle_failed/2` callback.

# `put_batch_key`

```elixir
@spec put_batch_key(message :: t(), batch_key :: term()) :: t()
```

Defines the message batch key.

The batch key identifies the batch the message belongs to, within
a given batcher. Each batcher then groups batches with the same
`batch_key`, with size of at most `batch_size` within period
`batch_timeout`. Both `batch_size` and `batch_timeout` are managed
per batch key, so a batcher is capable of grouping multiple batch
keys at the same time, regardless of the concurrency level.

If a given batcher has multiple batch processors (concurrency > 1),
all messages with the same batch key are routed to the same processor.
So different batch keys may run concurrently but the same batch key
is always run serially and in the same batcher processor.

# `put_batch_mode`

```elixir
@spec put_batch_mode(message :: t(), mode :: :bulk | :flush) :: t()
```

Sets the batching mode for the message.

When the mode is `:bulk`, the batch that the message is in is delivered after
the batch size or batch timeout is reached.

When the mode is `:flush`, the batch that the message is in is delivered
immediately after processing. Note it doesn't mean the batch contains only a single element
but rather that all messages received from the processor are delivered without waiting.

The default mode for messages is `:bulk`.

# `put_batcher`

```elixir
@spec put_batcher(message :: t(), batcher :: atom()) :: t()
```

Defines the target batcher which the message should be forwarded to.

# `put_data`
*since 1.0.0* 

```elixir
@spec put_data(message :: t(), term()) :: t()
```

Stores the given data in the message.

This function is usually used inside the `c:Broadway.handle_message/3` implementation
to replace data with new processed data.

# `update_data`

```elixir
@spec update_data(message :: t(), fun :: (term() -&gt; term())) :: t()
```

Updates the data in the message.

This function is usually used inside the `c:Broadway.handle_message/3` implementation
to update data with new processed data.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
