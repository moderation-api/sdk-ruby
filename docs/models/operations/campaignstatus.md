# CampaignStatus

The status of the campaign. A paused campaign is rejected.

## Example Usage

```ruby
require "moderation_api"

value = CampaignStatus::ACTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = CampaignStatus.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `ACTIVE` | active   |
| `PAUSED` | paused   |