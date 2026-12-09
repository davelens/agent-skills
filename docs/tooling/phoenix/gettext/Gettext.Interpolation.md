# `Gettext.Interpolation`
[🔗](https://github.com/elixir-gettext/gettext/blob/v1.1.0/lib/gettext/interpolation.ex#L1)

Behaviour to provide Gettext string interpolation.

By default, Gettext uses `Gettext.Interpolation.Default` as the interpolation module.

# `bindings`
*since 0.22.0* 

```elixir
@type bindings() :: %{optional(atom()) =&gt; term()}
```

# `translation_type`
*since 0.19.0* 

```elixir
@type translation_type() :: :translation | :plural_translation
```

# `compile_interpolate`
*since 0.19.0* 

```elixir
@macrocallback compile_interpolate(translation_type(), message :: String.t(), bindings()) ::
  Macro.t()
```

Called to perform interpolation *at compile time*.

# `message_format`
*since 0.19.0* 

```elixir
@callback message_format() :: String.t()
```

Defines the Gettext message format to be used when extracting.

The default interpolation module that ships with Gettext uses `"elixir-format"`.

See the [GNU Gettext
documentation](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html#index-msgstr).

# `runtime_interpolate`
*since 0.19.0* 

```elixir
@callback runtime_interpolate(message :: String.t(), bindings()) ::
  {:ok, String.t()}
  | {:missing_bindings, partially_interpolated_message :: String.t(),
     missing_bindings :: [atom()]}
```

Called to perform interpolation *at runtime*.

If successful, should return `{:ok, interpolated_string}`. If there
are missing bindings, should return `{:missing_bindings, partially_interpolated, missing}`
where `partially_interpolated` is a string with the available bindings interpolated.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
