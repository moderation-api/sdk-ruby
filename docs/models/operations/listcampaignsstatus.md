# ListCampaignsStatus

Whether the campaign is paused.

## Example Usage

```ruby
require "moderation_api"

value = ListCampaignsStatus::ACTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = ListCampaignsStatus.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `ACTIVE` | active   |
| `PAUSED` | paused   |