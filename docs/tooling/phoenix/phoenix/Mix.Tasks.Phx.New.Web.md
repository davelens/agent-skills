# `mix phx.new.web`
[🔗](https://github.com/phoenixframework/phoenix/blob/v1.8.17/installer/lib/mix/tasks/phx.new.web.ex#L1)

Creates a new Phoenix web project within an umbrella project.

It expects the name of the OTP app as the first argument and
for the command to be run inside your umbrella application's
apps directory:

    $ cd my_umbrella/apps
    $ mix phx.new.web APP [--module MODULE] [--app APP]

This task is intended to create a bare Phoenix project without
database integration, which interfaces with your greater
umbrella application(s).

## Examples

    $ mix phx.new.web hello_web

Is equivalent to:

    $ mix phx.new.web hello_web --module HelloWeb

Supports the same options as the `phx.new` task.
See `Mix.Tasks.Phx.New` for details.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
