# `SystemLimitError`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/exception.ex#L1134)

An exception raised when a system limit has been reached.

For example, this can happen if you try to create an atom that is too large:

    iex> String.to_atom(String.duplicate("a", 100_000))
    ** (SystemLimitError) a system limit has been reached

---

*Consult [api-reference.md](api-reference.md) for complete listing*
