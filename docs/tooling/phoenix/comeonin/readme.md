---
url: https://comeonin.hexdocs.pm/readme.html
title: Comeonin — Comeonin v5.5.1
words: 330
---
Search documentation of Comeonin

Settings

View Source Comeonin

[](https://travis-ci.com/riverrun/comeonin) [](https://hex.pm/packages/comeonin) [](https://hexdocs.pm/comeonin/) [](https://hex.pm/packages/comeonin) [](https://github.com/riverrun/comeonin/blob/master/LICENSE) [](https://github.com/riverrun/comeonin/commits/master) [](https://gitter.im/comeonin/Lobby?utmsource=badge&utmmedium=badge&utmcampaign=pr-badge&utmcontent=badge)

Comeonin is a specification for password hashing libraries.

For information about hashing passwords in your app, see Password hashing libraries.

[](#changes-in-version-5)Changes in version 5

In version 5.0 and above, Comeonin now provides two behaviours, Comeonin and Comeonin.PasswordHash, which password hash libraries then implement.

With these changes, Comeonin is now a dependency of the password hashing library you choose to use, and in most cases, you will not use it directly.

See the UPGRADE\v5 guide for information about you can upgrade to version 5.

[](#password-hashing-libraries)Password hashing libraries

The following libraries all implement the Comeonin and Comeonin.PasswordHash behaviours:

- Argon2 - argon2\_elixir
  
  - docs
  - source
- Bcrypt - bcrypt\_elixir
  
  - docs
  - source
- Pbkdf2 - pbkdf2\_elixir
  
  - docs
  - source

Argon2 is currently considered to be the strongest password hashing function, and it is the one we recommend.

Bcrypt and Pbkdf2 are viable alternatives, but they are less resistant than Argon2, to attacks using GPUs or dedicated hardware.

[](#windows-users)Windows users

On Windows, it can be time-consuming and problematic to setup the environment needed to compile the C code in Argon2 and Bcrypt. For this reason, it is often easier to install Pbkdf2, which has no C dependencies.

For more information, see Choosing a library.

[](#comeonin-wiki)Comeonin wiki

See the Comeonin wiki for more information on the following topics:

- Hashing passwords - a general guide to hashing passwords in your Elixir app
- Password hashing libraries
- Requirements
- Deployment - including information about using Docker
- References

[](#contributing)Contributing

There are many ways you can contribute to the development of Comeonin, including:

- Reporting issues
- Improving documentation
- Sharing your experiences with others

[](#license)License

BSD. For full details, please read the LICENSE file.

← Previous Page API Reference

Next Page → Upgrading to version 5

Hex Package Hex Preview (current file) Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
