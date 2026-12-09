# gettext v1.1.0 — Agent Navigation Index

Offline mirror of `https://gettext.hexdocs.pm`. One markdown file per page; links between pages in this site are relative. Read a single file per lookup; do not guess function names or options — verify against the file.

**Mirror root:** `docs/tooling/phoenix/gettext/` · **Source:** `https://gettext.hexdocs.pm` · 13 pages

> Internationalization and localization through gettext

## Pages

- [Changelog](changelog.md)

## Modules

- [Gettext](Gettext.md): The `Gettext` module provides a
[gettext](https://www.gnu.org/software/gettext/)-based API for working with
internationalized applications.
- [Gettext.Backend](Gettext.Backend.md): Defines a Gettext backend.
- [Gettext.Interpolation](Gettext.Interpolation.md): Behaviour to provide Gettext string interpolation.
- [Gettext.Interpolation.Default](Gettext.Interpolation.Default.md): Default implementation for the `Gettext.Interpolation` behaviour.
- [Gettext.Macros](Gettext.Macros.md): Macros used by Gettext to provide the gettext family of functions.
- [Gettext.Plural](Gettext.Plural.md): Behaviour and default implementation for finding plural forms in given
locales.

- Exceptions
  - [Gettext.Error](Gettext.Error.md): A generic error raised for a variety of possible Gettext-related reasons.

  - [Gettext.MissingBindingsError](Gettext.MissingBindingsError.md): An error message raised for missing bindings errors.

  - [Gettext.Plural.UnknownLocaleError](Gettext.Plural.UnknownLocaleError.md): Raised when a pluralized module doesn't know how to handle a locale.
  - [Gettext.PluralFormError](Gettext.PluralFormError.md): An generic error for when a plural form is missing for a given locale.

## Mix Tasks

- [mix gettext.extract](Mix.Tasks.Gettext.Extract.md): Extracts messages by recompiling the Elixir source code.
- [mix gettext.merge](Mix.Tasks.Gettext.Merge.md): Merges PO/POT files with PO files.
