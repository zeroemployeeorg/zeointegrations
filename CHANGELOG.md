# Changelog

All notable changes to this project are documented here, newest first, using
Keep a Changelog categories. There are no release tags, so entries are grouped
by month. These entries describe merged repository changes; they do not imply
that every change is included in the latest published package.

## Status

As of **November 21, 2026**, this is an **active** Python library of service
integrations and publishing helpers. It supplies clients and typed results for
applications that provide their own credentials, permissions, and execution policy.

- Last meaningful repository change: **November 21, 2026**, when the
  development Makefile gained documented diagnostics and verification targets.
- Latest published package: **zeo-integrations 0.1.0.post34**, published
  November 17, 2026. No Git tags or GitHub releases exist yet. Repository changes
  after that publication require a separately qualified package or source install.
- Available today: the bounded service clients listed in the
  [README](README.md), direct asynchronous Telegram messaging, injected Google
  Sheets credentials, WhatsApp transport helpers, and local publishing workflow
  and media utilities. Provider tests use offline doubles; an installed library
  alone does not establish a working live account or application.
- Remaining scope: the library does not provision accounts, obtain consent,
  deploy an application, or implement every operation of every named service.
  Provider migration is incomplete; historical standalone packages preserve
  earlier APIs and are not interchangeable with the aggregate distribution.
- Check it yourself: run `make setup`, then `make verify`, with the prerequisites
  described in [CONTRIBUTING.md](CONTRIBUTING.md). Verification includes lint,
  formatting, source and installed-package tests, provider tests, Python 3.12
  compatibility checks, package builds, and static checks for the Makefile's
  maintenance helper. It does not contact live providers.

## 2026-11

### Added

- Added the Loops client and a bounded mailing-list projection to the aggregate,
  with installed-wheel checks so source and packaged behavior can be compared.
- Added editorial drafts, exact-content approvals, persistent workflow state,
  independent publication results, and immutable media staging. Applications can
  prepare and track publication without treating editorial approval as permission
  to send. Optional media conversion and admitted streaming uploads support assets.
- Added bounded Instagram, Threads, LinkedIn, and X publishing clients, including
  account-bound creation and replies, so applications can use explicit provider
  operations instead of an unrestricted request interface.
- Added X media upload lifecycle handling and a pure thread planner. Applications
  can prepare ordered posts and track media processing before publishing.
- Added Facebook Page feed and hosted-photo publication, followed by hosted-video
  submission and status reads. Results distinguish a submitted request from
  confirmed creation or completed video processing.
- Added GitHub repository, issue, pull-request, and related operations; Jupytext
  notebook/script conversion with parity checks; and an FFmpeg media-processing
  service to the aggregate distribution, with their existing tests and notices.
- Added Bluesky, Notion, and public-source HTTP capabilities to the aggregate.
  The bounded surfaces include rich-text facets, document operations and upserts,
  and controlled source fetching with caching and rate limits.
- Added WhatsApp message sends and status reads through an injected Twilio
  transport, plus webhook signature verification and parsing helpers. These are
  library primitives, not a phone-enrollment or conversation-controller service.
- Added a direct asynchronous Telegram Bot API client for polling, text sends,
  and callback answers using an injected token. It preserves uncertain send
  outcomes and does not automatically retry writes.
- Added an in-memory Google Sheets credentials constructor, allowing an
  application to supply a google-auth object while retaining the existing API.
- Added a provider coverage catalog distinguishing implemented capabilities from
  planned integrations, so users can assess availability before choosing a client.

### Changed

- Expanded the development Makefile with a read-only prerequisite check,
  focused offline verification targets, and strict type checking for the
  maintenance helper. See [Development entry points](docs/development.md).
- Documented the aggregate package, optional SDK extras, source installation,
  remaining migration work, and the distinction between source availability,
  package publication, and live-provider acceptance.
- Changed publication automation to checks only. Repository updates no longer
  automatically upload a package; distribution changes require a separate release.

### Fixed

- Preserved uncertainty when a local publishing-workflow resume fails, allowing
  the application to reconcile the original request rather than duplicate a send.
- Tightened Facebook creation receipts so an ambiguous response is not presented
  as a confirmed new post or asset.
- Preserved cancellation in direct Telegram requests and rejected invalid response
  sizes and malformed results without claiming successful delivery.
- Preserved the original Notion credential-custody failure when later cleanup also
  fails, so applications receive an accurate failure result.

### Security

- Hardened Bluesky credential destination handling and file access, constrained
  authentication requests to the supported service origin, and bounded diagnostic
  text to reduce accidental disclosure.
- Hardened publishing and media boundaries around explicit read-operation
  admission, complete upload consumption, immutable asset identity, and allowed
  media inputs. A premature success response cannot confirm an incomplete upload.

### Removed

- Removed the automatic package publisher and its workflow-level publication
  permissions from the artifact-check workflow. Existing package versions remain
  available; this does not create a new release.

## 2026-10

### Added

- Started the repository on October 17 with an MIT-licensed integration inventory,
  provenance notices, packaging foundation, and automated verification. The first
  inventory was a coverage map, not an implementation of every listed service.
- Added a typed Loops client for account and draft reads, campaign content and
  audience updates, assets, contacts, and webhook verification. Explicit credentials,
  narrow operations, and injected transport let applications control network use.
- Added a read-only Kit client for subscriber, broadcast, and sequence migration
  and audit, with compatible pagination and subscriber creation-date handling.
- Added a guarded HubSpot client for marketing email, campaign, subscription, and
  sequence workflows, including Python 3.12 compatibility and offline wire tests.
- Preserved reproducible standalone Loops and HubSpot 0.1.0 wheel artifacts and
  release records, making those earlier package boundaries inspectable.
- Introduced one aggregate `zeo-integrations` distribution depending on `zeocore`,
  with optional provider SDK extras, installed-package tests, and Python 3.12+
  support. Applications can select the SDKs they need instead of installing all.
- Moved the existing HubSpot, Kit, Revolut, and Supabase integrations and their
  portable tests into the aggregate, preserving source notices and provenance.
  The older read-only and guarded standalone APIs remain distinct historical APIs.
- Moved Google Gmail, Drive, Calendar, Docs, Sheets, Slides, and YouTube support
  into the collection, preserving the shared Google family and existing behavior.
- Added bounded Mastodon instance discovery, media upload, and status publication
  with explicit transport and typed results.
- Added hosted Telegram read, acknowledgment, callback-answer, and send clients
  with explicit host boundaries and offline protocol tests.
- Added a shared HTTP transport boundary with explicit admission, bounded request
  handling, sanitized failures, and uncertain-outcome reporting for writes.

### Changed

- Replaced the initial separate-provider publication direction with a single
  aggregate distribution. Shared contracts and runtime infrastructure stay in
  `zeocore`; importing Core does not eagerly import this integration collection.
- Added deterministic increasing package build versions and aggregate artifact
  checks. Automatic publication introduced in this period was subsequently removed
  in November; it is not the current release process.

### Fixed

- Preserved unknown Kit subscriber creation dates instead of inventing timestamps,
  keeping migration and audit data faithful to the source.
- Improved HubSpot request validation, response identity checks, timeouts, and
  error handling so callers can distinguish rejected, failed, and uncertain work.

### Security

- Restricted Loops asset destinations and response handling, kept contact
  suppression separate from draft operations, and verified webhook signatures.
- Hardened HubSpot transport behavior and diagnostic handling to preserve explicit
  credential boundaries and avoid reporting uncertain writes as completed work.
