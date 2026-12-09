# `Ash.Error.Invalid.InvalidCustomInput`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/error/invalid/invalid_custom_input.ex#L5)

Used when an invalid value is provided for a code interface custom input

# `exception`

```elixir
@spec exception(opts :: Keyword.t()) :: %Ash.Error.Invalid.InvalidCustomInput{
  __exception__: term(),
  bread_crumbs: term(),
  class: term(),
  field: term(),
  message: term(),
  path: term(),
  splode: term(),
  stacktrace: term(),
  value: term(),
  vars: term()
}
```

Create an `Elixir.Ash.Error.Invalid.InvalidCustomInput` without raising it.

## Keys

- :field
- :message
- :value

---

*Consult [api-reference.md](api-reference.md) for complete listing*
