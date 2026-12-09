# `ExUnit.MultiError`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/ex_unit/lib/ex_unit/assertions.ex#L61)

Raised to signal multiple errors happened in a test case.

# `t`
*since 1.16.0* 

```elixir
@type t() :: %ExUnit.MultiError{
  __exception__: term(),
  errors: [{Exception.kind(), any(), Exception.stacktrace()}]
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
