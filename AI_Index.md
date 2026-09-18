# Ruby SDK Wiki — AI Agent Index

This index helps AI agents find the right documentation page without reading the entire wiki. **Read this file first, then load only the specific pages relevant to your task.**

## Page Origin

This wiki contains two types of pages:

- **Shared docs** (lowercase-hyphenated filenames) — Cross-SDK concept docs whose canonical source is the backend repo at `public/js/tracking/full-stack-docs/` (`concepts/` and `guides/` subdirs). They are identical in prose across the JavaScript, PHP, Android, and Ruby SDK wikis. Do not edit them here — they are owned by the canonical source.
- **Ruby-specific docs** (CamelCase filenames) — Written for this SDK only: quickstart, installation, initialization, configuration, return types, code examples, fork safety & runtime recipes, tracking control, and testing.

## Getting Started

| Page | When to read |
|------|-------------|
| [How Convert Works](how-convert-works) | High-level overview of the Convert platform and SDKs |
| [Architecture Overview](architecture-overview) | System architecture, module relationships, data flow |
| [Data Model Reference](data-model) | Entity relationships: Experience, Variation, Feature, Variable, Goal, Audience, Location |
| [Quickstart Overview](quickstart-overview) | Cross-SDK quickstart concepts before diving into Ruby-specific setup |
| [Requirements & Constraints](fullstack-constraints) | SDK limitations, environment requirements, known constraints |

## Ruby SDK Reference

| Page | When to read |
|------|-------------|
| [Quickstart](Quickstart) | Step-by-step Ruby setup and first experiment |
| [Installation](Installation) | Add the `convert_sdk` gem (Bundler / `gem install`), Ruby version floor, zero runtime deps |
| [Initialization](Initialization) | `ConvertSdk.create` module factory, fetch vs direct-data mode, the `ready` event, optional `sink` |
| [Configuration Options](Configuration) | Full config-option reference (tracking, batch size, flush/refresh intervals, timeouts, RedisStore, `cache_level`, `debug_token`) |
| [Return Types & Sentinels](ReturnTypes) | Frozen `BucketedVariation`/`BucketedFeature`, the sentinel contract (`RuleError`, `BucketingError`), `FeatureStatus`/`GoalDataKey` enums, `case variation&.key` |
| [Code Examples](CodeExamples) | Complete Ruby examples for every SDK method; the six reserved per-call keys (`experience_keys`, `type_casting`, `enable_tracking`, `location_properties`, `environment`, `ruleData`) and the two that only look like controls |
| [Fork Safety & Runtime Recipes](ForkSafety) | Zero-config fork survival; Puma cluster / Unicorn / Passenger / Sidekiq / AWS Lambda / plain CLI wiring; `postfork`, the fork/daemon matrix |
| [Tracking Control](TrackingControl) | Consent: the global tracking switch, the per-call `enable_tracking` override (per-call hash only — a context-level one is inert), why `enable_storage` is not a switch, and preview's zero-trace suppression |

## Core Concepts (Shared)

| Page | When to read |
|------|-------------|
| [Experiences & Variations](experiences-and-variations) | A/B test structure, variation assignment, activation |
| [Feature Flags](feature-flags) | Feature flag evaluation, variable values, feature status |
| [Bucketing Algorithm](bucketing-algorithm) | Hash-based visitor assignment, traffic allocation, deterministic bucketing |
| [Rule Evaluation & Targeting](rule-evaluation) | Audience matching, location matching, scheduling rules |
| [Segments](segments) | Visitor segmentation logic and custom segments |
| [Data Management](data-management) | Data access layer, project config, entity lookups |
| [Event System](event-system) | Event pub/sub, lifecycle hooks, custom events |
| [API Communication & Tracking](api-communication) | HTTP communication, config fetching, event tracking, queue management |

## How-To Guides (Shared)

| Page | When to read |
|------|-------------|
| [Running Experiences](running-experiences) | End-to-end guide: activate experiments, get variations for a visitor |
| [Running Features](running-features) | Feature flag usage: evaluate flags, get variable values |
| [Tracking Conversions](tracking-conversions) | Goal tracking, conversion events, revenue tracking |
| [Visitor Context & Properties](visitor-context) | Visitor identification, custom properties, cross-session persistence |
| [Persistent DataStore](persistent-datastore) | Custom data store integration for visitor state persistence |
| [QA & Preview](qa-and-preview) | Debug tokens (draft/paused config) and preview links — the workflow behind `debug_token:` and `Context#set_preview` |
| [Mutually Exclusive Experiments](mutual-exclusion) | The `bucketed_into_experience_key` audience rule: excluding or layering experiments per visitor |
| [Server-Side Experimentation](server-side-experimentation) | Deciding on the server: rendering, caching, and SSR concerns |
| [From Tracking Script to SDK](from-tracking-script-to-sdk) | Migrating a web tracking-script setup to a Full Stack SDK |
| [Direct Tracking Endpoint](direct-tracking-endpoint) | Posting events straight to the tracking endpoint without an SDK |
| [Troubleshooting](troubleshooting) | Common issues, debugging techniques, diagnostic steps |

## Contributing

| Page | When to read |
|------|-------------|
| [Testing](Testing) | RSpec unit + cross-SDK parity (hashing, rules, packed + anchored bucketing), RBS/Steep type checks, coverage gates, the fork-safety smoke |
| [Changelog](Changelog) | Where releases live (GitHub Releases, no `CHANGELOG.md`), how semantic-release computes a version, pinning |

## Ruby-Specific Notes

| Topic | Key difference from JS SDK |
|-------|---------------------------|
| Initialization | `ConvertSdk.create(sdk_key: "...")` — module factory; synchronous config fetch + install; fires `ready` |
| Dependencies | Zero runtime deps (stdlib `Net::HTTP`/`JSON`/`Mutex`); optional `redis` gem lazily required for `RedisStore` |
| Concurrency / fork | Lazy-started threads; automatic `Process._fork` re-arm (ForkGuard); PID-guarded flush boundaries + `at_exit`; `Client#postfork` escape hatch |
| Return types | Frozen `BucketedVariation`/`BucketedFeature`; misses are sentinels (`RuleError`/`BucketingError`) with `nil` `#key` — never exceptions |
| Naming | snake_case public API; camelCase wire payload (translated only at Config inbound + ApiManager outbound) |
| QA / preview | `Context#set_preview` is **synchronous** — no async/await equivalent; the on-demand fetch for an experience missing from the installed config is memoized process-wide for 60s. `ConvertSdk.parse_preview_param` returns a 2-element `String` Array (not JS's `{experienceId, variationId}` object) or `nil` |
| Per-call feature controls | `run_feature`/`run_features` accept `experience_keys` (narrow the experiences decided, and so the sticky assignments committed) and `type_casting`. Accepted parity break: only the boolean `false` disables casting — `type_casting: nil` leaves it **on**, where the JS key-presence rule would disable it |
| Typing | RBS signatures + `steep check`; CRuby 3.1–3.4 + JRuby |

## Public API Surface (entry points)

```
ConvertSdk.create(sdk_key:, sdk_key_secret:, data:, store:, clock:, sink:, **options) -> Client
ConvertSdk.parse_preview_param(value) -> [experience_id, variation_id] | nil   (pure helper)
Client
  ├── create_context(visitor_id, attributes = nil) -> Context | nil
  ├── flush(reason = nil)   (alias: release_queues)
  ├── postfork
  └── on(event, &listener)
Context
  ├── set_preview(experience_id:, variation_id:)     -> self   (forces one variation; zero-trace)
  ├── run_experience(key, attributes = nil)          -> BucketedVariation | Sentinel
  ├── run_experiences(attributes = nil)              -> Array<BucketedVariation>
  ├── run_feature(key, attributes = nil)             -> BucketedFeature
  ├── run_features(attributes = nil)                 -> Array<BucketedFeature>
  ├── track_conversion(goal_key, goal_data: nil, force_multiple_transactions: false)
  ├── set_default_segments(segments)
  ├── run_custom_segments(segment_keys, attributes = nil)
  ├── update_visitor_properties(properties)
  ├── get_visitor_data
  └── get_config_entity(key, entity_type)
```
