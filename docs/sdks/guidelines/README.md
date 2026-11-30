# Channels.Guidelines

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel guidelines
* [update](#update) - Update channel guidelines

## retrieve

List the channel's guidelines. A guideline is a custom policy written in plain words: an AI model checks each message against its instructions and flags it when it matches. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getChannelGuidelines" method="get" path="/channels/{id}/guidelines" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.guidelines.retrieve(id: '<id>')

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *::String*             | :heavy_check_mark:     | The ID of the channel. |

### Response

**[T.nilable(Models::Operations::GetChannelGuidelinesResponse)](../../models/operations/getchannelguidelinesresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |

## update

Add, change or delete guidelines by key. A new key adds a guideline and needs `instructions`; an existing key changes it; `enabled: false` deletes it with its instructions. Write instructions as one or two plain sentences that say what to flag. The key shows in results and rules, so use a short name such as `sales_pitch`. Only the guidelines you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateChannelGuidelines" method="patch" path="/channels/{id}/guidelines" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.guidelines.update(id: '<id>', body: Models::Operations::UpdateChannelGuidelinesRequestBody.new(
  guidelines: [
    Models::Operations::UpdateChannelGuidelinesGuideline.new(
      key: 'sales_pitch',
      enabled: true,
      instructions: 'Flag messages that try to sell a product or service, or ask people to contact the sender to buy something.'
    ),
    Models::Operations::UpdateChannelGuidelinesGuideline.new(
      key: 'old_rule',
      enabled: false
    ),
  ]
))

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                               | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                    | *::String*                                                                                                              | :heavy_check_mark:                                                                                                      | The ID of the channel.                                                                                                  |
| `body`                                                                                                                  | [Models::Operations::UpdateChannelGuidelinesRequestBody](../../models/operations/updatechannelguidelinesrequestbody.md) | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |

### Response

**[T.nilable(Models::Operations::UpdateChannelGuidelinesResponse)](../../models/operations/updatechannelguidelinesresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::BadRequestError       | 400                                   | application/json                      |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |