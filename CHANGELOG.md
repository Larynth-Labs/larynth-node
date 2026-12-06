# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## 0.2.1

- Same API as 0.2.0; first npm release of the 0.2 line (publishing fix).

## [Unreleased]

## [0.2.0]

- Launch pricing is retired. The launch price fields on rate card, price and receipt lines (`launch_price`, `list_price_micro`) are deprecated and always absent; stop reading them. The `billing.launch_window_not_found` problem no longer exists.
- Rates include a `number_month_toll_free` kind, a separate monthly rate line for toll-free numbers. Numbers and available numbers carry `kind` to tell toll-free from local.
- The workspace summary carries `require_mfa`.
- Roll-up of every spec sync since 0.1.0 (143 new operations in total), listed below.

- Regenerated the client from the current public API spec. It adds the alerts, analytics, issues, practice, call texts and knowledge-gap draft operations and the types that go with them.
- Webhook event types now include every event the API accepts.
- Breaking: the spam allow list is paginated; ListSpamAllow is now PageSpamAllow.
- Regenerated the client from the current public API spec. It adds the greeting audio operations (upload, remove and play a recorded greeting), the builder presets and price estimate catalog operations, and the types that go with them. Catalog models now carry `retires_on`, `latency_p95_ms`, `latency_samples`, `latency_source` and `latency_measured_at`, and `latency_basis` is `live` or `lab`.
- Regenerated the client from the current public API spec. It adds the call recording audio and peaks operations (`getCallRecordingAudio`, `getCallRecordingPeaks`), the ambient sounds catalog operation (`listCatalogAmbientSounds`), and the types that go with them. Call recordings now carry `lanes` and `started_offset_ms`, and call handling has an `ambient_level` of `low`, `medium` or `high`. Webhook event type groups add `bookings`, `issues`, `tools`, `knowledge` and `integrations`.
- Breaking: `ambient_sound` in call handling is now a string, a key from the ambient sounds catalog, instead of a fixed set of values.
- Regenerated the client from the current public API spec. It adds `getMe`, `getCostPerAnsweredCall`, `getPracticeUsage`, `draftPracticeTestFromCall`, `listLiveModels`, `lookupCatalogVoice`, `upsertContactByPhone`, `listInboxItemsNewest` and `getWebhookEventSample`, and the types that go with them. `listContacts` accepts a `phone` filter, and `createPracticeRun` can return 402. Assistant, call, number, practice, issue, usage, rate and webhook endpoint types have new fields.
- Breaking: `listCatalogVoices` returns `VoicePage` instead of `PageCatalogVoice`, and pages with `cursor` instead of `after`. It also filters by `provider_key`, `q` and `gender`.

## [0.1.0]

- Initial public release.
