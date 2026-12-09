---
url: https://absinthe.hexdocs.pm/Absinthe.Utils.Suggestion.html
title: Absinthe.Utils.Suggestion — absinthe v1.14.1
words: 89
---
Search documentation of absinthe

Default

Default In-browser search

Settings

Absinthe.Utils.Suggestion (absinthe v1.14.1)

View Source

[](#summary)Summary

Functions

sort\list(suggestions, target, threshold \\\\ 0.68)

Sort a list of suggestions by Jaro distance to a target string, supporting a cut-off threshold.

[](#functions)Functions

[](#sort_list/3)

sort\_list(suggestions, target, threshold \\\\ 0.68)

[](https://github.com/absinthe-graphql/absinthe/blob/v1.14.1/lib/absinthe/utils/suggestion.ex#L9)

```
@spec sort_list([String.t()], String.t(), float()) :: [String.t()]
```

Sort a list of suggestions by Jaro distance to a target string, supporting a cut-off threshold.

Hex Package Hex Preview Go to package docs Download ePub version

Built using ExDoc (v0.40.3) for the Elixir programming language
