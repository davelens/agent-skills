# `mix deps.precompile`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/mix/lib/mix/tasks/deps.precompile.ex#L5)

Extension point for precompiling dependencies.

This is a task that can be aliased by projects
that need to execute certain tasks before
compiling dependencies:

    aliases: ["deps.precompile": ["nerves.precompile", "deps.precompile"]]

---

*Consult [api-reference.md](api-reference.md) for complete listing*
