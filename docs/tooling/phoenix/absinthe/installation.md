---
url: https://absinthe.hexdocs.pm/installation.html
title: Installation — absinthe v1.14.1
words: 218
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Installation

View Source

To install Absinthe, just add an entry to your mix.exs:

```
def deps do
  [
    # ...
    {:absinthe, "~> 1.7"}
  ]
end
```

(Check Hex to make sure you're using an up-to-date version number.)

[](#overriding-dependencies)Overriding Dependencies

Because the Absinthe project is made up of a large number of related packages to support integrations with other tools, sometimes you may want to update only part of your absinthe-related dependencies.

Don't forget you can use the :override option for your Mix dependencies if you'd like to ensure a specific package is at a specific version number. For example, If you wanted to try a new version of Absinthe without updating something that depends on it (which is locked to an older version):

```
def deps do
  [
    # ...
    {:absinthe, "~> 1.7", override: true}
  ]
end
```

[](#plug-phoenix-and-graphiql)Plug, Phoenix, and GraphiQL

Most people use Absinthe to support an HTTP API.

You'll want to read the Plug and Phoenix for specific installation and configuration options, including how you can run the handy, included GraphiQL tool directly from your application.

← Previous Page Overview

Next Page → Learning

Hex Package Hex Preview (current file) Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
