# Channels.Policies

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel policies
* [update](#update) - Update channel policies
* [upgrade](#upgrade) - Upgrade a channel policy

## retrieve

List every policy the channel can use, on and off, with its settings. Call this first: each policy's `key` is what Update channel policies takes, and `available` says whether the plan and channel let it be turned on. `enabled` means the channel runs the policy; `flag` means its result can flag content (when false it only scores). Guidelines and wordlists have their own endpoints. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getChannelPolicies" method="get" path="/channels/{id}/policies" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.policies.retrieve(id: '<id>')

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *::String*             | :heavy_check_mark:     | The ID of the channel. |

### Response

**[T.nilable(Models::Operations::GetChannelPoliciesResponse)](../../models/operations/getchannelpoliciesresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |

## update

Turn policies on or off and change their flag, threshold and settings, by `key` from Get channel policies. Only the policies you send change; settings you leave out keep their value. All changes are saved together, or none when one fails. To make a channel run only a custom guideline, turn the other policies off here and add the guideline with Update channel guidelines. Returns the full list as Get channel policies does. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateChannelPolicies" method="patch" path="/channels/{id}/policies" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.policies.update(id: '<id>', body: Models::Operations::UpdateChannelPoliciesRequestBody.new(
  policies: [
    Models::Operations::UpdateChannelPoliciesPolicy.new(
      key: 'toxicity',
      enabled: true,
      flag: true,
      threshold: 0.8
    ),
    Models::Operations::UpdateChannelPoliciesPolicy.new(
      key: 'spam',
      enabled: true
    ),
    Models::Operations::UpdateChannelPoliciesPolicy.new(
      key: 'profanity',
      enabled: false
    ),
    Models::Operations::UpdateChannelPoliciesPolicy.new(
      key: 'sentiment',
      enabled: true
    ),
  ]
))

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                | *::String*                                                                                                          | :heavy_check_mark:                                                                                                  | The ID of the channel.                                                                                              |
| `body`                                                                                                              | [Models::Operations::UpdateChannelPoliciesRequestBody](../../models/operations/updatechannelpoliciesrequestbody.md) | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |

### Response

**[T.nilable(Models::Operations::UpdateChannelPoliciesResponse)](../../models/operations/updatechannelpoliciesresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::BadRequestError       | 400                                   | application/json                      |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |

## upgrade

Move the channel off a legacy policy onto the policy that replaces it (`upgradeTo` in Get channel policies). The new policy keeps the settings, scores the same, and the channel's rules read the new policy. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="upgradeChannelPolicy" method="post" path="/channels/{id}/policies/{policyId}/upgrade" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.policies.upgrade(id: '<id>', policy_id: Models::Operations::PolicyId::ILLICIT)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *::String*                                                                                                | :heavy_check_mark:                                                                                        | The ID of the channel.                                                                                    |
| `policy_id`                                                                                               | [Models::Operations::PolicyId](../../models/operations/policyid.md)                                       | :heavy_check_mark:                                                                                        | The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded. |

### Response

**[T.nilable(Models::Operations::UpgradeChannelPolicyResponse)](../../models/operations/upgradechannelpolicyresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::BadRequestError       | 400                                   | application/json                      |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |