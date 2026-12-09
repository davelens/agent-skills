# `Gettext.PluralFormError`
[🔗](https://github.com/elixir-gettext/gettext/blob/v1.1.0/lib/gettext/plural_form_error.ex#L1)

An generic error for when a plural form is missing for a given locale.

# `t`

```elixir
@type t() :: %Gettext.PluralFormError{
  __exception__: term(),
  file: String.t(),
  form: non_neg_integer(),
  line: pos_integer(),
  locale: String.t()
}
```

---

*Consult [api-reference.md](api-reference.md) for complete listing*
