# `Swoosh.Adapters.Cloudflare`
[🔗](https://github.com/swoosh/swoosh/blob/v1.31.0/lib/swoosh/adapters/cloudflare.ex#L1)

An adapter that sends email using the [Cloudflare Email Sending REST API](https://developers.cloudflare.com/email-service/api/send-emails/rest-api/).

Enable [Email Sending](https://developers.cloudflare.com/email-service/get-started/send-emails/)
for your sender domain and create a Cloudflare API token with the Email Sending
Write permission for your account. This adapter uses a configured Swoosh API
client. See the [installation section](https://hexdocs.pm/swoosh/Swoosh.html#module-installation).

## Example

    # config/runtime.exs
    config :sample, Sample.Mailer,
      adapter: Swoosh.Adapters.Cloudflare,
      account_id: System.fetch_env!("CLOUDFLARE_ACCOUNT_ID"),
      api_token: System.fetch_env!("CLOUDFLARE_API_TOKEN")

    # lib/sample/mailer.ex
    defmodule Sample.Mailer do
      use Swoosh.Mailer, otp_app: :sample
    end

Set `:base_url` to send requests to a different host. It defaults to
`https://api.cloudflare.com`. Leave out the `/client/v4` path, which the adapter
appends.

Set a subject and include a text or HTML body. Cloudflare supports a single
reply-to address. An email with multiple reply-to addresses returns
`{:error, :multiple_reply_to_not_supported}`.

Set From, To, Cc, Bcc, Subject, and Reply-To through their corresponding
`Swoosh.Email` functions. Cloudflare rejects the entire request if you set
any of these through `Swoosh.Email.header/3`, including an additional
Reply-To address. See the
[email header rules](https://developers.cloudflare.com/email-service/reference/headers/)
for permitted custom headers.

Give each attachment a filename. A missing or empty filename returns
`{:error, :attachment_filename_required}`. Cloudflare applies its
[sending limits](https://developers.cloudflare.com/email-service/platform/limits/)
to each request.

## Delivery results

When Cloudflare reports acceptance, the adapter returns `{:ok, result}`.
Inspect `:delivered`, `:queued`, `:permanent_bounces`, and
`:suppressed_recipients` for individual outcomes. The result can be
`{:ok, result}` even if every recipient bounced or was suppressed. Fields
that Cloudflare omits or returns with an unexpected type default to `nil`
for `:id` and `[]` for recipient lists.

If a 2xx response cannot be read or has no explicit success flag, the adapter
returns `{:error, {:acceptance_unknown, status, body}}`. Check Cloudflare's
activity log before retrying because the first request may have sent the email.

An HTTP or API failure returns `{:error, {status, body}}`. The body is decoded
when it contains valid JSON. Transport errors are returned by the API client.

A 5xx response or a transport error, such as a receive timeout, can also happen
after Cloudflare has accepted the email. Check the activity log before retrying
these too.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
