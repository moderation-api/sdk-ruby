# Channels.Wordlists

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel wordlists
* [update](#update) - Update channel wordlists

## retrieve

List every wordlist in the organization, with whether the channel uses it and how it matches. To create a wordlist or add and remove its words, use the wordlist endpoints; then turn it on for the channel with Update channel wordlists. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="getChannelWordlists" method="get" path="/channels/{id}/wordlists" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.wordlists.retrieve(id: '<id>')

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter              | Type                   | Required               | Description            |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `id`                   | *::String*             | :heavy_check_mark:     | The ID of the channel. |

### Response

**[T.nilable(Models::Operations::GetChannelWordlistsResponse)](../../models/operations/getchannelwordlistsresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |

## update

Make the channel use wordlists or stop using them, and set how each one matches. Only the wordlists you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="updateChannelWordlists" method="patch" path="/channels/{id}/wordlists" -->
```ruby
require 'moderation_api'

Models = ::ModerationApi::Models
s = ::ModerationApi::ModerationApi.new(
  secret_key: '<YOUR_BEARER_TOKEN_HERE>'
)
res = s.channels.wordlists.update(id: '<id>', body: Models::Operations::UpdateChannelWordlistsRequestBody.new(
  wordlists: [
    Models::Operations::Wordlist.new(
      wordlist_id: 'clx8k2v0e000308l4b1yq9n2c',
      enabled: true,
      type: Models::Operations::UpdateChannelWordlistsType::BLOCK_LIST,
      mask: '***'
    ),
  ]
))

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                  | *::String*                                                                                                            | :heavy_check_mark:                                                                                                    | The ID of the channel.                                                                                                |
| `body`                                                                                                                | [Models::Operations::UpdateChannelWordlistsRequestBody](../../models/operations/updatechannelwordlistsrequestbody.md) | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |

### Response

**[T.nilable(Models::Operations::UpdateChannelWordlistsResponse)](../../models/operations/updatechannelwordlistsresponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Models::Errors::BadRequestError       | 400                                   | application/json                      |
| Models::Errors::AuthenticationError   | 401                                   | application/json                      |
| Models::Errors::PermissionDeniedError | 403                                   | application/json                      |
| Models::Errors::NotFoundError         | 404                                   | application/json                      |
| Models::Errors::RateLimitError        | 429                                   | application/json                      |
| Errors::APIError                      | 4XX, 5XX                              | \*/\*                                 |