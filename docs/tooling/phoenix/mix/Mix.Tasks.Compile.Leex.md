# `mix compile.leex`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/mix/lib/mix/tasks/compile.leex.ex#L5)

Compiles Leex source files.

When this task runs, it will check the modification time of every file, and
if it has changed, the file will be compiled. Files will be
compiled in the same source directory with a .erl extension.
You can force compilation regardless of modification times by passing
the `--force` option.

You must add `compilers: [:leex] ++ Mix.compilers()` to the `def project`
section of your `mix.exs` to run this compiler.

## Command line options

  * `--all-warnings` (`--no-all-warnings`) - prints all warnings, including previous compilations
    (default is true except on errors)
  * `--force` - forces compilation regardless of modification times
  * `--verbose` - prints verbose output

## Configuration

  * `:erlc_paths` - directories to find source files. Defaults to `["src"]`.

  * `:leex_options` - compilation options that apply to Leex's compiler.

    For a complete list of options, see `:leex.file/2`.
    Note that the `:report`, `:return_errors`, and `:return_warnings` options
    are overridden by this compiler, thus setting them has no effect.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
