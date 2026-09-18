# Running Features

Features are resolved through variations of relevant experiences. When you run a feature, the SDK finds all experiences whose variations include a `fullStackFeature` change linked to that feature, evaluates targeting rules, buckets the visitor, and returns the resolved feature status and variable values. See the [data model](data-model) for the full resolution chain.

## Run a Single Feature

Returns a single feature's status and variable values for the current visitor.

```ruby Ruby
feature = context.run_feature("feature-key")

# With attributes (visitor properties are flat top-level keys):
feature = context.run_feature("feature-key", {
  role: "admin",
  location_properties: { url: "/settings" }
})

# enable_tracking is accepted here too, but is inert: run_feature enqueues no
# bucketing event at all, so there's nothing for it to suppress or enable.

# Limit evaluation to specific experiences, and skip the variable type cast
# (type_casting: false returns each variable as config stores it):
feature = context.run_feature("feature-key", {
  experience_keys: ["specific-experience-key"],
  type_casting: false
})
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| featureKey | string | Yes | The feature's unique key |
| attributes | object | No | Bucketing attributes (see [creating a user context](visitor-context) for the full attributes reference), plus: |
| | | | `typeCasting` (boolean) -- auto-convert values to the variable's defined type (default: `true`) |
| | | | `experienceKeys` (string[]) -- limit evaluation to specific experiences only |

## Run All Features

Returns all features with their status and variable values for the current visitor.

```ruby Ruby
features = context.run_features

# With attributes (visitor properties are flat top-level keys):
features = context.run_features({
  tier: "premium",
  location_properties: { url: "/dashboard" }
})

# enable_tracking is accepted here too, but is inert: run_features enqueues no
# bucketing event at all, so there's nothing for it to suppress or enable.

# Limit evaluation to specific experiences, and skip the variable type cast:
features = context.run_features({
  experience_keys: ["specific-experience-key"],
  type_casting: false
})
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | Bucketing attributes (see [creating a user context](visitor-context) for the full attributes reference), plus: |
| | | | `typeCasting` (boolean) -- auto-convert values to the variable's defined type (default: `true`) |
| | | | `experienceKeys` (string[]) -- limit evaluation to specific experiences only |

**Returns:** An array of `BucketedFeature` objects.

## BucketedFeature Fields

Each resolved feature is returned as a `BucketedFeature` with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `featureId` | string | The feature ID |
| `featureKey` | string | The feature key |
| `status` | string / FeatureStatus | `"enabled"` or `"disabled"` (PHP uses the `FeatureStatus` enum) |
| `variables` | object / array | The feature variables with their resolved values |

## Complete Example

End-to-end flow: initialize the SDK, create a user context, run a feature, and check its status and variables.

```ruby Ruby
require "convert_sdk"

CONVERT_SDK = ConvertSdk.create(sdk_key: "your-sdk-key")

context = CONVERT_SDK.create_context("user-unique-id")
feature = context.run_feature("feature-key")

# run_feature never returns nil — a miss is a DISABLED BucketedFeature:
if feature.status == ConvertSdk::FeatureStatus::ENABLED
  cta_color = feature.variables.fetch("ctaColor", "#0066ff")
end
```
