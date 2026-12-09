# `Swoosh.Adapters.Test`
[🔗](https://github.com/swoosh/swoosh/blob/v1.31.0/lib/swoosh/adapters/test.ex#L1)

An adapter that sends emails as messages to the current process.

This is meant to be used during tests and works with the assertions found in
the [Swoosh.TestAssertions](Swoosh.TestAssertions.html) module.

For feature, browser, and E2E tests where the email is delivered from
request-handling or LiveView processes, use the
[Swoosh.Adapters.Sandbox](Swoosh.Adapters.Sandbox.html) adapter instead.

## Example

    # config/test.exs
    config :sample, Sample.Mailer,
      adapter: Swoosh.Adapters.Test

    # lib/sample/mailer.ex
    defmodule Sample.Mailer do
      use Swoosh.Mailer, otp_app: :sample
    end

## Simulating delivery failures

Use `fail_next_delivery/2` to make the next deliveries return an error, for
example to test how your code handles a failed delivery or retries it:

    test "retries when the delivery fails" do
      Swoosh.Adapters.Test.fail_next_delivery(:timeout)

      assert {:error, :timeout} = Sample.Mailer.deliver(email)
      assert {:ok, _} = Sample.Mailer.deliver(email)
    end

# `deliver`

# `deliver_many`

# `fail_next_delivery`

Makes the next `count` deliveries return `{:error, reason}`.

The failure is stored in the current process, so `async: true` tests do not
affect each other. It applies to the deliveries whose emails would be sent to
the current process: deliveries from the current process or from processes it
started (such as a `Task`), or from any process when the test uses
`Swoosh.TestAssertions.set_swoosh_global/1`.

A failed delivery does not send the email to the test process. After `count`
failures, deliveries succeed again.

# `validate_config`

# `validate_dependency`

---

*Consult [api-reference.md](api-reference.md) for complete listing*
