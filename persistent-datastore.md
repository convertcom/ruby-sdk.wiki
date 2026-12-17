# Persistent DataStore

By default, the SDK keeps bucketing decisions in memory only. This means each new session (JavaScript) or HTTP request (PHP) recalculates which variation a visitor sees. While the [MurmurHash algorithm](https://en.wikipedia.org/wiki/MurmurHash) ensures deterministic bucketing for the same visitor ID, some changes to a running experiment can still shift a returning visitor to a different variation — adding or removing variations, or re-weighting the split between them. (On new experiments, ramping *total* traffic up or down is safe and needs no DataStore — see [Bucketing Algorithm](bucketing-algorithm).)

A persistent DataStore solves this by saving bucketing decisions to durable storage. Once a visitor is bucketed, subsequent sessions or requests read the stored assignment instead of recalculating it, keeping the visitor's experience consistent even when the project configuration changes.

Persistence also enables cross-request conversion attribution in PHP. For example, a visitor bucketed on page 1 can have a purchase tracked on page 3 and the SDK will correctly link the conversion to the original variation.

> **Android and iOS:** these SDKs persist sticky bucketing decisions and visitor state automatically in app-private storage (Android `SharedPreferences` plus on-disk files; iOS Keychain plus Application Support) — there is no DataStore interface to implement. The rest of this guide applies to the JavaScript, PHP, Python, and Ruby SDKs.

## Conversion Deduplication

The SDK keeps goal state in the same DataStore as bucketing decisions. When a visitor triggers a goal, the SDK records it. The SDK does not send that conversion again for the same visitor.

Without a DataStore, that goal state lives in memory only. It lasts only as long as the process or page that holds it. After that, the SDK can send the same conversion again. With a persistent DataStore, the SDK reads the stored goal state and skips the repeat before it is sent.

A persistent DataStore is optional. Convert also removes a repeat goal hit at its servers for about 30 minutes. Accounts with the Persistent Data Store feature get a longer window.

## The DataStore Interface

The JavaScript, PHP, and Ruby SDKs expect a DataStore with two methods:

| Method | Signature | Description |
|--------|-----------|-------------|
| `get` | `get(key): value` | Retrieve a value by key. When called without a key (JS only), return all stored data. |
| `set` | `set(key, value): void` | Store a value under the given key. |

In the JavaScript SDK, you pass any object implementing these two methods via the `dataStore` configuration option.

In the PHP SDK, the DataStore defaults to the PSR-16 `CacheInterface` provided via the `cache` option. This cache serves a dual purpose: it stores both the fetched project configuration (with a TTL controlled by `dataRefreshInterval`) and visitor bucketing data. You can optionally pass a separate `dataStore` to decouple visitor data from config caching.

In the Ruby SDK, pass any object responding to `get(key)` / `set(key, value)` via the `store:` seam on `ConvertSdk.create`. The default is an in-process `MemoryStore`; a production-ready `ConvertSdk::Stores::RedisStore` ships in the box for sharing state across a Puma cluster, a Sidekiq fleet, or Lambda invocations.

In the Python SDK, pass any object satisfying the `@runtime_checkable` `DataStore` Protocol via the `data_store` field on `SDKConfig`. The Protocol is slightly richer — **four** duck-typed methods: `get(key)`, `set(key, value, ttl=None)`, `has(key)`, and `delete(key)`. The default is the in-process `InMemoryDataStore`; no Redis store ships in the box, so for sharing state across a gunicorn/uvicorn fleet, Celery workers, or Lambda invocations you supply your own Redis- or DB-backed implementation of the Protocol.

## Implementing a Custom DataStore

```ruby Ruby
# Any object responding to get(key) and set(key, value) works as a store.
class CustomDataStore
  def initialize
    @data = {}
  end

  def get(key)
    @data[key.to_s]
  end

  def set(key, value)
    raise ArgumentError, "Invalid CustomDataStore key!" if key.nil?
    @data[key.to_s] = value
  end
end

CONVERT_SDK = ConvertSdk.create(sdk_key: "your-sdk-key", store: CustomDataStore.new)
```

The JavaScript example above uses an in-memory object for illustration. In production, replace the backing store with Redis, a database, or any persistent layer appropriate for your environment. For Cloudflare Workers, use the `KVDataStore` from `@convertcom/js-sdk-cloudflare`.

The PHP example uses Symfony's Redis adapter wrapped in a PSR-16 interface. Any PSR-16 implementation works -- Memcached, filesystem, database, or a custom adapter.

### Using Memcached (PHP)

### Separating Config Cache from Visitor Store (PHP)

If you need a different storage backend for visitor data than for config caching, pass the `dataStore` option separately:

When `dataStore` is provided, it takes precedence over `cache` for visitor data.

## Configuring the DataStore at Initialization

Pass the DataStore when creating the SDK instance:

```ruby Ruby
require "convert_sdk"

# The default in-process MemoryStore is per-process. For a Puma cluster /
# Sidekiq fleet / Lambda, share one view via the built-in RedisStore.
store = ConvertSdk::Stores::RedisStore.new(url: ENV.fetch("REDIS_URL"))
CONVERT_SDK = ConvertSdk.create(sdk_key: "your-sdk-key", store: store)

# Process 1: visitor is bucketed — the decision is persisted to Redis
context = CONVERT_SDK.create_context("visitor-123", { country: "US" })
variation = context.run_experience("homepage-redesign")

# --- later, in a separate process / invocation ---

# Process 2: conversion is attributed to the correct variation
context = CONVERT_SDK.create_context("visitor-123")
context.track_conversion("purchase-completed")
# The SDK reads the stored bucketing from Redis -> conversion links to the variation
```

## Visitor ID Continuity (PHP)

The SDK identifies visitors by the `$visitorId` you pass to `createContext()`. You are responsible for providing the same ID across requests. Common approaches:

- **Session ID** -- `session_id()` (works for web apps with PHP sessions)
- **Cookie** -- a persistent cookie with a unique visitor token
- **Authenticated user ID** -- for logged-in users

## How It Works Internally

Without a DataStore, bucketing decisions live only in memory. With a DataStore, the SDK reads from and writes to it via a `DataStoreManager` wrapper. On each bucketing call the SDK checks the DataStore first; if a stored decision exists for that visitor and experience, it is returned directly. Otherwise, the SDK calculates a new bucketing decision and writes it to the DataStore for future use.

In PHP, the default in-memory `ArrayCache` is replaced on each request, so bucketing is recalculated every time. Swapping in a persistent PSR-16 cache (Redis, Memcached, etc.) makes the first request calculate and store the decision, while subsequent requests for the same visitor read it from the cache and skip the computation.

See the SDK configuration options ([JS](https://github.com/convertcom/javascript-sdk/wiki/Configuration) | [PHP](https://github.com/convertcom/php-sdk/wiki/Configuration)) for the full list of initialization parameters, and the [visitor context guide](visitor-context) for details on creating and managing visitor contexts.
