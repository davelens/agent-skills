# `Ash.Resource.Transformers.RequireStringLengthCountConfig`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/ash/resource/transformers/require_string_length_count_config.ex#L5)

Requires `config :ash, :default_string_length_count` to be set.

Every application must make an explicit choice about how string length is
counted. See the backwards compatibility guide for details.

The check only runs for resources that belong to the current OTP application,
i.e. the project being compiled, not its dependencies. Resources shipped by
libraries are compiled before the host application's installer has run, and
the library has no say over the host application's configuration. Those
resources are still covered by the runtime check in
`Ash.Type.String.length_count_config/0`.

# `after?`

# `after_compile?`

# `before?`

# `transform`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
