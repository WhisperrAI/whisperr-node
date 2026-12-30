# Changelog

## 0.3.0 - 2026-12-30

- SMS consent is now explicit. The `phone` shortcut no longer sends
  `opted_in: true`. An `sms` entry in `channels` without `optedIn` no longer
  sends it either.
- Without `opted_in`, the server keeps a new number pending. A number it
  already knows keeps its stored consent.
- To record SMS consent, pass `optedIn` in `channels`:
  `{ type: "sms", address, optedIn: true }`. An explicit `true` or `false` is
  sent as before. A non-empty `channels` array overrides the `email`,
  `phone` and `pushToken` shortcuts, so list every channel there.
- The email and push defaults did not change.

## 0.2.0 - 2026-10-12

- Every event now carries `context.sdk_name` (`whisperr-node`) and
  `context.sdk_version`.
- New `appVersion` option. When set, every event carries it as
  `context.app_version`. Not set: no key.
- A key that the caller passes in `track()` context wins over these SDK keys.
  `$message_id` is always the SDK value.
- New `BillingEvent` constants and the `BillingEventProperties` type for the
  reserved billing fallback events (playbook engine spec section 3.8):
  `trial_started`, `trial_converted`, `trial_auto_renew_disabled`,
  `membership_started`, `renewal_succeeded`, `auto_renew_disabled`,
  `auto_renew_enabled`, `membership_ended`, `billing_issue_started`,
  `billing_recovered`, `refund_granted`. Money properties: `plan_id`, `price`,
  `currency`, `plan_period`, `transaction_id`, `store`.
- README: the `app_language` trait, the context keys, and billing events.

## 0.1.3

- Honor `Retry-After` on 429/503.
