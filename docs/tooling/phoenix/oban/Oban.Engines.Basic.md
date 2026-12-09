# `Oban.Engines.Basic`
[🔗](https://github.com/oban-bg/oban/blob/v2.24.2/lib/oban/engines/basic.ex#L1)

The default engine for use with Postgres databases.

## Usage

This is the default engine, no additional configuration is necessary:

    Oban.start_link(repo: MyApp.Repo, queues: [default: 10])

