# Changelog

All notable changes to this project will be documented in this file.

## [1.2.0] - 2026-12-08

### Added
- `call.voicemail.received` in `WebhookEventName`: sent when a caller leaves a voicemail message, with the message URL (`data.url`, presigned, valid for 2 hours), duration and the caller (`data.from`).
- `type?: 'recording' | 'voicemail'` on `Recording` and `CallRecordingItem`, and a `type` filter on `recordings.list()` to list only voicemail messages (or only call recordings).
- `has_voicemail?: boolean` on calls.

### Changed
- `SDK_VERSION` is now `1.2.0`.

## [1.1.0] - 2026-12-06

### Added
- New webhook event names in `WebhookEventName`, usable when creating / updating webhooks (`client.webhooks.create({ events: [...] })`):
  - `call.ringing`: sent each time a call starts ringing agents (team or single agent), with the list of agents being rung (`data.agents`), the target team / agent and a per-call ring attempt counter (`data.sequence`).
  - `call.agent_answered`: sent when an agent picks up a ringing call, with the answering agent (`data.agent`), the ring attempt answered (`data.sequence`) and the ring duration (`data.ring_duration_secs`).

### Changed
- `SDK_VERSION` is now `1.1.0`.

## [1.0.0] - 2026-11-19

### Added
- Initial release of `@firetell/firetell-node-sdk` for Node.js (ESM & CommonJS) and TypeScript.
- Server-to-server authentication via Workspace Domain and API Secret Key (`Authorization: ApiKey <secretKey>`).
- Full coverage of Firetell Workspace API resources: Workspace, Agents, Teams, Calls, Messages, Recordings, Transcriptions, Voice AI Agents (+ Tools), Knowledge Bases (+ Documents), Phone Numbers, SIP Accounts, Extensions, Audios, Webhooks, Contacts, Address Books, Call Flows, Invoices, Audit Logs, and Credit Transactions.
- Typed error hierarchy (`FiretellError`, `FiretellValidationError`, `FiretellAuthenticationError`, `FiretellRateLimitError`, etc.) with automatic retries on 429/5xx/network errors.
- HMAC-SHA256 webhook signature verification helpers (`verifyWebhookSignature` and `constructWebhookEvent`).
