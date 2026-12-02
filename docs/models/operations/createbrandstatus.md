# CreateBrandStatus

Whether the brand is blocked.

## Example Usage

```ruby
require "moderation_api"

value = CreateBrandStatus::ENABLED

# Open enum: use .deserialize() to create instances from custom string values
custom = CreateBrandStatus.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `ENABLED` | enabled   |
| `BLOCKED` | blocked   |