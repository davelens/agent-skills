# `UnicodeConversionError`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/exception.ex#L2246)

An exception raised when converting data to or from Unicode.

For example:

    iex> String.to_charlist(<<0xFF>>)
    ** (UnicodeConversionError) invalid encoding starting at <<255>>

---

*Consult [api-reference.md](api-reference.md) for complete listing*
