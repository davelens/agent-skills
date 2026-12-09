---
url: https://slipstream.hexdocs.pm/Slipstream.Serializer.html
title: Slipstream.Serializer — Slipstream v1.3.0
words: 128
---
Search documentation of Slipstream

Settings

View Source Slipstream.Serializer behaviour (Slipstream v1.3.0)

A behaviour that serializes incoming and outgoing socket messages.

[](#summary)Summary

Callbacks

decode!(binary, options)

Decodes binary into Slipstream.Message struct.

encode!(t, options)

Encodes Slipstream.Message structs to binary.

[](#callbacks)Callbacks

Link to this callback

decode!(binary, options)

View Source

```
@callback decode!(binary(), options :: Keyword.t()) :: Slipstream.Message.t()
```

Decodes binary into Slipstream.Message struct.

Link to this callback

encode!(t, options)

View Source

```
@callback encode!(Slipstream.Message.t(), options :: Keyword.t()) ::
  binary() | {:binary, binary()}
```

Encodes Slipstream.Message structs to binary.

Should return either a binary (string) when using a text based protocol or {:binary, binary} for cases where a binary protocol is used over the wire (such as MessagePack).

Hex Package Hex Preview Search HexDocs

Built using ExDoc (v0.34.2) for the Elixir programming language
