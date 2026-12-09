---
url: https://comeonin.hexdocs.pm/upgrade_v5.html
title: Upgrading to version 5 — Comeonin v5.5.1
words: 134
---
Search documentation of Comeonin

Settings

View Source Upgrading to version 5

In version 5 of Comeonin, in most cases, you will not call Comeonin directly, and so you will be able to remove it from your app.

Follow the instructions below to upgrade:

1. Remove :comeonin from the deps function in your mix.exs file.
2. Update :argon2elixir to version 2.0, :bcryptelixir to version 2.0, or :pbkdf2_elixir to version 1.0.
3. Using the conversion tables below, edit the hashing functions.

|Comeonin v4|Comeonin v5|
|---|---|
|Comeonin.Argon2.add\hash|Argon2.add\hash|
|Comeonin.Argon2.check\pass|Argon2.check\pass|
|Comeonin.Argon2.hashpwsalt|Argon2.hash\pwd\salt|
|Comeonin.Argon2.checkpw|Argon2.verify\_pass|
|Comeonin.Argon2.dummy\checkpw|Argon2.no\user\_verify|

|Comeonin v4|Comeonin v5|
|---|---|
|Comeonin.Bcrypt.add\hash|Bcrypt.add\hash|
|Comeonin.Bcrypt.check\pass|Bcrypt.check\pass|
|Comeonin.Bcrypt.hashpwsalt|Bcrypt.hash\pwd\salt|
|Comeonin.Bcrypt.checkpw|Bcrypt.verify\_pass|
|Comeonin.Bcrypt.dummy\checkpw|Bcrypt.no\user\_verify|

|Comeonin v4|Comeonin v5|
|---|---|
|Comeonin.Pbkdf2.add\hash|Pbkdf2.add\hash|
|Comeonin.Pbkdf2.check\pass|Pbkdf2.check\pass|
|Comeonin.Pbkdf2.hashpwsalt|Pbkdf2.hash\pwd\salt|
|Comeonin.Pbkdf2.checkpw|Pbkdf2.verify\_pass|
|Comeonin.Pbkdf2.dummy\checkpw|Pbkdf2.no\user\_verify|

← Previous Page Comeonin

Next Page → Changelog

Hex Package Hex Preview (current file) Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
