---
url: https://absinthe.hexdocs.pm/Absinthe.Lexer.html
title: Absinthe.Lexer — absinthe v1.14.1
words: 213
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Lexer (absinthe v1.14.1)

View Source

[](#summary)Summary

Functions

[do\tokenize(binary, opts \\\\ \[\])](#dotokenize/2)

Parses the given binary as do\_tokenize.

line\and\column(arg, byte\offset, column\correction)

[tokenize(input, options \\\\ \[\])](#tokenize/2)

[](#functions)Functions

[](#do_tokenize/2)

do\_tokenize(binary, opts \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/lexer.ex#L391)

```
@spec do_tokenize(binary(), keyword()) ::
  {:ok, [term()], rest, context, line, byte_offset}
  | {:error, reason, rest, context, line, byte_offset}
when line: {pos_integer(), byte_offset},
     byte_offset: non_neg_integer(),
     rest: binary(),
     reason: String.t(),
     context: map()
```

Parses the given binary as do\_tokenize.

Returns {:ok, [token], rest, context, position, byteoffset} or {:error, reason, rest, context, line, byteoffset} where position describes the location of the do\tokenize (start position) as {line, offsettostartof_line}.

To column where the error occurred can be inferred from byteoffset - offsettostartof_line.

[](#do_tokenize/2-options)Options

- :byte_offset - the byte offset for the whole binary, defaults to 0
- :line - the line and the byte offset into that line, defaults to {1, byte_offset}
- :context - the initial context value. It will be converted to a map

[](#lineandcolumn/3)

line\and\column(arg, byte\offset, column\correction)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/lexer.ex#L555)

[](#tokenize/2)

tokenize(input, options \\\\ \[])

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/lexer.ex#L267)

```
@spec tokenize(binary(), Keyword.t()) ::
  {:ok, [any()]}
  | {:error, binary(), {integer(), non_neg_integer()}}
  | {:error, :exceeded_token_limit}
  | {:error, {:invalid_unicode_escape, {integer(), non_neg_integer()}}}
```

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
