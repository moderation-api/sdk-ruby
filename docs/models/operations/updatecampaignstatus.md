# UpdateCampaignStatus

Whether the campaign is paused.

## Example Usage

```ruby
require "moderation_api"

value = UpdateCampaignStatus::ACTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = UpdateCampaignStatus.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `ACTIVE` | active   |
| `PAUSED` | paused   |