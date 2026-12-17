# CreateWebhookEventTypeResponse

## Example Usage

```ruby
require "moderation_api"

value = CreateWebhookEventTypeResponse::QUEUE_ITEM_NEW

# Open enum: use .deserialize() to create instances from custom string values
custom = CreateWebhookEventTypeResponse.deserialize("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `QUEUE_ITEM_NEW`             | QUEUE_ITEM_NEW               |
| `QUEUE_ITEM_COMPLETED`       | QUEUE_ITEM_COMPLETED         |
| `QUEUE_ITEM_ACTION`          | QUEUE_ITEM_ACTION            |
| `QUEUE_ITEM_REJECTED`        | QUEUE_ITEM_REJECTED          |
| `QUEUE_ITEM_ALLOWED`         | QUEUE_ITEM_ALLOWED           |
| `AUTHOR_BLOCKED`             | AUTHOR_BLOCKED               |
| `AUTHOR_UNBLOCKED`           | AUTHOR_UNBLOCKED             |
| `AUTHOR_SUSPENDED`           | AUTHOR_SUSPENDED             |
| `AUTHOR_UPDATED`             | AUTHOR_UPDATED               |
| `AUTHOR_TRUST_LEVEL_CHANGED` | AUTHOR_TRUST_LEVEL_CHANGED   |
| `AUTHOR_ACTION`              | AUTHOR_ACTION                |
| `CAMPAIGN_PAUSED`            | CAMPAIGN_PAUSED              |
| `CAMPAIGN_RESUMED`           | CAMPAIGN_RESUMED             |
| `BRAND_BLOCKED`              | BRAND_BLOCKED                |
| `BRAND_ENABLED`              | BRAND_ENABLED                |
| `CAMPAIGN_CLUSTER_NEW`       | CAMPAIGN_CLUSTER_NEW         |
| `CAMPAIGN_CLUSTER_ALLOWED`   | CAMPAIGN_CLUSTER_ALLOWED     |
| `CAMPAIGN_CLUSTER_REJECTED`  | CAMPAIGN_CLUSTER_REJECTED    |
| `CAMPAIGN_NEW_BRAND_NAME`    | CAMPAIGN_NEW_BRAND_NAME      |
| `CAMPAIGN_NEW_WEBSITE`       | CAMPAIGN_NEW_WEBSITE         |
| `CONTENT_REJECTED`           | CONTENT_REJECTED             |
| `CONTENT_ALLOWED`            | CONTENT_ALLOWED              |