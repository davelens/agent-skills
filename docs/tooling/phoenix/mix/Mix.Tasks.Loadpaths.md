# `mix loadpaths`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/mix/lib/mix/tasks/loadpaths.ex#L5)

Loads the application and its dependencies paths.

This task is never directly invoked from the command line,
but it is rather used as building block by other tasks.

Dependencies are checked, compiled, and loaded. Each step
can be explicitly disabled with flags.

## Configuration

  * `:elixir` - matches the current Elixir version against the
    given requirement

## Command line options

  * `--listeners` - starts Mix listeners (they are started by default,
    unless `--no-listeners` or `--no-deps-check` are given)
  * `--no-archives-check` - does not check archives
  * `--no-compile` - does not compile dependencies, only check and load them
  * `--no-deps-check` - does not check dependencies, only load available ones
  * `--no-elixir-version-check` - does not check Elixir version
  * `--no-listeners` - does not start Mix listeners
  * `--no-optional-deps` - does not compile or load optional deps

---

*Consult [api-reference.md](api-reference.md) for complete listing*
