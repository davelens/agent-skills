# `Enum.EmptyError`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/exception.ex#L2360)

An exception that is raised when something expects a non-empty enumerable
but finds an empty one.

For example:

    iex> Enum.min([])
    ** (Enum.EmptyError) empty error

---

*Consult [api-reference.md](api-reference.md) for complete listing*
