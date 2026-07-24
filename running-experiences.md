# Running Experiences

Running an experience evaluates a visitor against the experience's targeting rules (audiences and locations) and deterministically assigns them to a variation. The SDK uses the visitor's unique ID and a MurmurHash-based bucketing algorithm to ensure the same visitor always sees the same variation. On new experiments you can also ramp total traffic up or down without reshuffling anyone (see [Bucketing Algorithm](https://github.com/convertcom/ruby-sdk/wiki/bucketing-algorithm)); re-weighting the split between variations is the change that moves visitors.

Once bucketed, the returned `BucketedVariation` object tells you which variation the visitor was assigned to and what changes (feature flags, variables) are associated with it.

## Run a Single Experience

Evaluate a single experience by its unique key. Returns the bucketed variation if the visitor qualifies, or `null`/`undefined` if they do not.

```ruby Ruby
variation = context.run_experience("experience-key")

# With attributes — visitor properties are flat top-level keys; `location_properties`,
# `environment`, and `enable_tracking` are the reserved keys:
variation = context.run_experience("experience-key", {
  country: "US",
  location_properties: { url: "/" }
})
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| experienceKey | string | Yes | The experience's unique key |
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `BucketedVariation` -- the assigned variation, or `null` if the visitor was not bucketed (rule mismatch, inactive experience, etc.). See [BucketedVariation](#bucketedvariation) below.

## Run All Active Experiences

Loop through every active experience in the project, evaluate targeting rules for each, and return the selected variation for every experience the visitor qualifies for.

Experiences are evaluated in configuration (creation) order — which matters when one experiment excludes another; see [Mutually Exclusive Experiments](https://github.com/convertcom/ruby-sdk/wiki/mutual-exclusion). With a debug token set, this call also evaluates draft and paused experiences; see [QA & Preview](https://github.com/convertcom/ruby-sdk/wiki/qa-and-preview).

```ruby Ruby
variations = context.run_experiences

# With attributes (visitor properties flat; reserved keys: location_properties, enable_tracking):
variations = context.run_experiences({
  plan: "pro",
  location_properties: { url: "/pricing" },
  enable_tracking: true
})

# Evaluate without reporting the bucketing events:
untracked = context.run_experiences({ enable_tracking: false })
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `Array<BucketedVariation>` -- one entry per experience the visitor was bucketed into.

## BucketingAttributes

Every context method that runs experiences or features accepts an optional attributes object. In PHP this is a `BucketingAttributes` DTO; in JavaScript it is a plain object.

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |

## BucketedVariation

The object returned when a visitor is successfully bucketed into an experience variation.

| Property | Type | Description |
|----------|------|-------------|
| `experienceId` | string | The experience ID |
| `experienceKey` | string | The experience key |
| `variationId` | string | The variation ID |
| `variationKey` | string | The variation key |
| `changes` | array | The variation changes (feature change data) |

See the [Data Model](https://github.com/convertcom/ruby-sdk/wiki/data-model) for the full type definition and how changes map to features.

## Complete Example

A full flow: initialize the SDK, create a user context, run an experience, and use the result.

```ruby Ruby
require "convert_sdk"

# Build one client at boot — create fetches config synchronously and fires `ready`.
CONVERT_SDK = ConvertSdk.create(sdk_key: "your-sdk-key")

context = CONVERT_SDK.create_context("user-unique-id")
variation = context.run_experience("experience-key")

# A Sentinel's #key is nil, so one `case` handles both hit and miss:
case variation&.key
when "control"   then render_control
when "treatment" then render_treatment
when nil         then render_control # not bucketed / experience absent
end
```
