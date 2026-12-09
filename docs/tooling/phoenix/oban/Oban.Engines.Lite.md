# `Oban.Engines.Lite`
[🔗](https://github.com/oban-bg/oban/blob/v2.24.2/lib/oban/engines/lite.ex#L1)

An engine for running Oban with SQLite3.

## Usage

Start an `Oban` instance using the `Lite` engine:

    Oban.start_link(
      engine: Oban.Engines.Lite,
      queues: [default: 10],
      repo: MyApp.Repo
    )

