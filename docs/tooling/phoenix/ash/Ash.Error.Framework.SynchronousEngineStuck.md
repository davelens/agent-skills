# `Ash.Error.Framework.SynchronousEngineStuck`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/framework/synchronous_engine_stuck.ex#L5)

Used when the sycnrhonous engine cannot proceed

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Framework.SynchronousEngineStuck{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Framework.SynchronousEngineStuck` without raising it.

## Keys

---

*Consult [api-reference.md](api-reference.md) for complete listing*
