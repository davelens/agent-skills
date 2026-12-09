# `Gettext.MissingBindingsError`
[🔗](https://github.com/elixir-gettext/gettext/blob/v1.1.0/lib/gettext/missing_bindings_error.ex#L1)

An error message raised for missing bindings errors.

# `t`

```elixir
@type t() :: %Gettext.MissingBindingsError{
  __exception__: term(),
  backend: term(),
  domain: term(),
  locale: term(),
  missing: term(),
  msgctxt: term(),
  msgid: term()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
