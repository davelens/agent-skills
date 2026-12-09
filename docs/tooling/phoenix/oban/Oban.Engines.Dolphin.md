# `Oban.Engines.Dolphin`
[🔗](https://github.com/oban-bg/oban/blob/v2.24.2/lib/oban/engines/dolphin.ex#L1)

An engine for running Oban with MySQL (via the MyXQL adapter).

## Usage

Start an `Oban` instance using the `Dolphin` engine:

    Oban.start_link(
      engine: Oban.Engines.Dolphin,
      queues: [default: 10],
      repo: MyApp.Repo
    )

