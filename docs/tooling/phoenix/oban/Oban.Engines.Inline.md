# `Oban.Engines.Inline`
[🔗](https://github.com/oban-bg/oban/blob/v2.24.2/lib/oban/engines/inline.ex#L1)

A testing-specific engine that's used when Oban is started with `testing: :inline`.

## Usage

This is meant for testing and shouldn't be configured directly:

    Oban.start_link(repo: MyApp.Repo, testing: :inline)

