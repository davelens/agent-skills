---
url: https://comeonin.hexdocs.pm/changelog.html
title: Changelog — Comeonin v5.5.1
words: 1112
---
Search documentation of Comeonin

Settings

View Source Changelog

[](#v5-5-0-2024-10-04)v5.5.0 (2024-10-04)

- Changes
  
  - Updated dependencies and made changes to silence warnings in Elixir 1.17

[](#v5-4-0)v5.4.0

- Changes
  
  - Added deprecation warnings to add\hash and check\pass

[](#v5-3-3)v5.3.3

- Changes
  
  - updated documentation and README

[](#v5-3-0)v5.3.0

- Changes
  
  - changed add_hash so that it does NOT set the password to nil

[](#v5-2-0)v5.2.0

- Enhancements
  
  - updated documentation for the Comeonin module

[](#v5-1-0)v5.1.0

- Enhancements
  
  - add a behaviour\_test module to be used by implementations of the Comeonin behaviours

[](#v5-0-0)v5.0.0

- Enhancements
  
  - updated Comeonin to be a specification for password hashing libraries
    
    - it offers the Comeonin and Comeonin.PasswordHash behaviours

[](#v4-1-2)v4.1.2

- Bug fixes
  
  - made sure that the hash_key option is used if present

[](#v4-1-1)v4.1.1

- Changes
  
  - changed check_pass with statement to case - in an attempt to suppress dialyzer warnings

[](#v4-1-0)v4.1.0

- Enhancements
  
  - added hashkey option to checkpass
    
    - as with version 4.0, checkpass will use :passwordhash / :encrypted_password if present

[](#v4-0-0)v4.0.0

- Enhancements
  
  - Added support for Argon2 (as an optional dependency - argon2\_elixir)
  - Added higher-level helper functions to each algorithm's module
    
    - These functions accept / return maps and should reduce code use when adding password hashes / checking passwords
  - Improved the statistics function in each module - report
- Changes
  
  - Made all the hashing algorithms optional dependencies
  - Moved the configuration to the separate dependency libraries
  - Removed support for one-time passwords
    
    - This is now a separate library - OneTimePassEcto ("https://github.com/riverrun/one\time\pass\ecto")

[](#v3-2-0)v3.2.0

- Bug fixes
  
  - Shortening user-supplied salts to 128 bits - making it compatible with other implementations

[](#v3-1-0)v3.1.0

- Changes
  
  - Now forcing a recompile of C code for Windows users

[](#v3-0-0)v3.0.0

- Enhancements
  
  - Small changes to NIF code to make it more scheduler-friendly
  - Improved documentation with respect to Argon2
- Changes
  
  - Now using elixir_make to help compile the C code

[](#v2-6-0)v2.6.0

- Enhancements
  
  - Improved Windows build to prevent build failure when upgrading Erlang versions

[](#v2-4-0)v2.4.0

- Enhancements
  
  - Improved Windows build error messages
- Changes
  
  - Changed behavior for incorrect input to Bcrypt.gen\_salt

[](#v2-3-0)v2.3.0

- Enhancements
  
  - Added support for one-time passwords (HOTP, TOTP) for use in two factor authentication

[](#v2-2-0)v2.2.0

- Changes
  
  - Improved documentation for Windows builds
  - Updated the required Elixir version to 1.2

[](#v2-1-0)v2.1.0

- Enhancements
  
  - Added legacy option to Comeonin.Bcrypt.gen\_salt so that hashes with the older $2a$ prefix can be more easily generated
  - To try to solve the load errors after upgrading Erlang / Elixir:
    
    - Force C code to be recompiled every time deps.compile is called
    - Added basic upgrade function to the NIF library
  - To be compatible with the nerves project:
    
    - Added CROSSCOMPILE option to the Makefile
    - Stopped the library autoloading on compilation (requires Elixir 1.2.2)

[](#v2-0-0-2015-12-17)v2.0.0 (2015-12-17)

- Changes
  
  - Increased the default number of rounds for pbkdf2\sha512 to 100\000
  - Removed createhash and createuser functions
  - Moved the password strength checker and random password generator to a separate package, called NotQwerty123
    
    - This means that i18n support has been moved to NotQwerty123

[](#v1-6-0-2015-11-17)v1.6.0 (2015-11-17)

- Changes
  
  - Edited C code and deleted unused functions

[](#v1-5-0-2015-11-10)v1.5.0 (2015-11-10)

- Changes
  
  - Moved gettext support to comeonin_i18n optional dependency
  - Removed forced compilation of C code in dev and prod environments

[](#v1-4-0-2015-11-06)v1.4.0 (2015-11-06)

- Enhancements
  
  - Added gettext support
  - Added Japanese translations for messages

[](#v1-3-0-2015-10-18)v1.3.0 (2015-10-18)

- Enhancements
  
  - Improved the efficiency of the common password check for the strong_password function
  - Added more information to the Mix build errors
- Changes
  
  - Forcing compilation of C code in dev and prod environments

[](#v1-2-0-2015-09-26)v1.2.0 (2015-09-26)

- Enhancements
  
  - Added a common option to the strong_password check. This checks for passwords that are easy to guess, or common
  - Improved random password generator - added a check to ensure it is strong and set the minimum length to 8 characters

[](#v1-1-4-2015-09-25)v1.1.4 (2015-09-25)

- Bug fix
  
  - Removed randombytes function. Now calling :crypto.strong\rand\_bytes directly

[](#v1-1-0-2015-07-28)v1.1.0 (2015-07-28)

- Changes
  
  - Divided the strong password check into two parts: minimum length and check for punctuation characters and digits
  - Removed configuration values for password length for generated passwords and minimum length of passwords for the password check

[](#v1-0-5-2015-07-14)v1.0.5 (2015-07-14)

- Bug fix
  
  - Replaced Mix.Shell.info with IO.binwrite to prevent compile errors with certain character encodings

[](#v1-0-1-2015-05-31)v1.0.1 (2015-05-31)

- Enhancements
  
  - Enabled the create\_user function to be used with atoms as keys as well as strings

[](#v1-0-0-2015-05-20)v1.0.0 (2015-05-20)

- Changes
  
  - Renamed signup\user, function to check password strength before hashing the password, to create\user
- Enhancements
  
  - Added create\user function which takes a map, removes the "password" entry and adds a "password\hash" entry

[](#v0-11-0-2015-05-19)v0.11.0 (2015-05-19)

- Changes
  
  - Renamed hashpwsalt/2 to signup\_user/1

[](#v0-10-0-2015-05-14)v0.10.0 (2015-05-14)

- Changes
  
  - Removed log\_rounds, or rounds, parameter for the function hashpwsalt
  - Added option to check password (for strength) in the function hashpwsalt (hashpwsalt/2)

[](#v0-9-0-2015-05-08)v0.9.0 (2015-05-08)

- Enhancements
  
  - Added random password generator
  - Added optional check to test if passwords have digits and punctuation characters
- Bug fixes
  
  - Added information about password strength and password policies to the documentation

[](#v0-8-2-2015-05-02)v0.8.2 (2015-05-02)

- Bug fixes
  
  - Updated Windows build and improved error information at compile time

[](#v0-8-0-2015-04-20)v0.8.0 (2015-04-20)

- Bug fixes
  
  - Updated bcrypt to support non-ascii characters in the password (pbkdf2 already supports these characters)

[](#v0-7-0-2015-04-18)v0.7.0 (2015-04-18)

- Enhancements
  
  - Use crypto.strong\rand\bytes by default for generating random numbers

[](#v0-6-0-2015-04-17)v0.6.0 (2015-04-17)

- Enhancements
  
  - Updated bcrypt implementation to only call C functions for the most expensive operations

[](#v0-5-0-2015-04-14)v0.5.0 (2015-04-14)

- Enhancements
  
  - Updated bcrypt implementation so that long-running NIFs are cut to a minimum

[](#v0-4-0-2015-04-05)v0.4.0 (2015-04-05)

- Enhancements
  
  - Updated pbkdf2\_sha512 to prevent users from calling hashpass without a salt

[](#v0-3-0-2015-03-04)v0.3.0 (2015-03-04)

- Enhancements
  
  - Updated bcrypt to version 1.5.2

[](#v0-2-4-2015-02-26)v0.2.4 (2015-02-26)

- Enhancements
  
  - Added configuration options for number of log\_rounds, or rounds

[](#v0-2-2-2015-01-25)v0.2.2 (2015-01-25)

- Enhancements
  
  - Improved documentation about the recommended time the functions should take
  - Increased default number of rounds for pbkdf2\_sha512 from 40000 to 60000
  - Improved implementation of dummy check
- Changes
  
  - Removed the salt_length optional argument from Comeonin.Pbkdf2.hashpwsalt. The only optional argument to this function is now the number of rounds

[](#v0-2-0-2015-01-21)v0.2.0 (2015-01-21)

- Enhancements
  
  - Added support for pbkdf2\_sha512
  - Added Travis integration
  - Added timing functions to help developers adjust the complexity of the key derivation functions
- Changes
  
  - Removed the hashing and check functions from the main Comeonin module

[](#v0-1-1)v0.1.1

- Bug fixes
  
  - Enable build on OS X

[](#v0-1-0)v0.1.0

- Bcrypt authentication

← Previous Page Upgrading to version 5

Hex Package Hex Preview (current file) Search HexDocs Download ePub version

Built using ExDoc (v0.34.2) for the Elixir programming language
