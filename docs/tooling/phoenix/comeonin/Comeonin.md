---
url: https://comeonin.hexdocs.pm/Comeonin.html
title: Comeonin — Comeonin v5.5.1
words: 227
---
Search documentation of Comeonin

Settings

View Source Comeonin behaviour (Comeonin v5.5.1)

Defines a behaviour for higher-level password hashing functions.

[](#summary)Summary

Types

opts()

password()

user\struct()

Callbacks

add\hash(password, opts) deprecated

check\pass(user\struct, password, opts) deprecated

no\user\verify(opts)

Runs the password hash function, but always returns false.

[](#types)Types

Link to this type

opts()

View Source

```
@type opts() :: keyword()
```

Link to this type

password()

View Source

```
@type password() :: binary()
```

Link to this type

user\_struct()

View Source

```
@type user_struct() :: map() | nil
```

[](#callbacks)Callbacks

Link to this callback

add\_hash(password, opts)

View Source

This callback is deprecated. This function will be removed in the next major version..

```
@callback add_hash(password(), opts()) :: map()
```

Link to this callback

check\pass(user\struct, password, opts)

View Source

This callback is deprecated. This function will be removed in the next major version..

```
@callback check_pass(user_struct(), password(), opts()) ::
  {:ok, map()} | {:error, String.t()}
```

Link to this callback

no\user\verify(opts)

View Source

```
@callback no_user_verify(opts()) :: false
```

Runs the password hash function, but always returns false.

This function is intended to make it more difficult for any potential attacker to find valid usernames by using timing attacks. This function is only useful if it is used as part of a policy of hiding usernames.

Hex Package Hex Preview Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
