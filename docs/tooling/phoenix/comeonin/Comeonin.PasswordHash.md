---
url: https://comeonin.hexdocs.pm/Comeonin.PasswordHash.html
title: Comeonin.PasswordHash — Comeonin v5.5.1
words: 176
---
Search documentation of Comeonin

Settings

View Source Comeonin.PasswordHash behaviour (Comeonin v5.5.1)

Defines a behaviour for password hashing functions.

[](#summary)Summary

Types

opts()

password()

password\hash()

Callbacks

hash\pwd\salt(password, opts)

Generates a random salt and then hashes the password.

verify\pass(password, password\hash)

Checks the password by comparing it with a stored hash.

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

password\_hash()

View Source

```
@type password_hash() :: binary()
```

[](#callbacks)Callbacks

Link to this callback

hash\pwd\salt(password, opts)

View Source

```
@callback hash_pwd_salt(password(), opts()) :: password_hash()
```

Generates a random salt and then hashes the password.

Link to this callback

verify\pass(password, password\hash)

View Source

```
@callback verify_pass(password(), password_hash()) :: boolean()
```

Checks the password by comparing it with a stored hash.

Please note that the first argument to verify_pass should be the password, and the second argument should be the password hash.

Hex Package Hex Preview Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
