# `Ash.Mix.Tasks.Helpers`
[🔗](https://github.com/ash-project/ash/blob/v3.40.1/lib/mix/tasks/helpers.ex#L5)

Helpers for Ash Mix tasks.

# `discover_domains`

Discovers all modules that use `Ash.Domain` inside the host mix application layout.
Can be safely invoked inside `config.exs`.

# `domains!`

Get all domains for the current project and ensure they are compiled.

# `extensions!`

```elixir
@spec extensions!(argv :: [String.t()], opts :: [{:in_use?, boolean()}]) :: [module()]
```

Gets all extensions in use by the current project's domains and resources

---

*Consult [api-reference.md](api-reference.md) for complete listing*
