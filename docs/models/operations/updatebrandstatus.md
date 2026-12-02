# UpdateBrandStatus

Whether the brand is blocked.

## Example Usage

```ruby
require "moderation_api"

value = UpdateBrandStatus::ENABLED

# Open enum: use .deserialize() to create instances from custom string values
custom = UpdateBrandStatus.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `ENABLED` | enabled   |
| `BLOCKED` | blocked   |