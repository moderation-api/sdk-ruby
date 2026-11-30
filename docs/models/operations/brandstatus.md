# BrandStatus

## Example Usage

```ruby
require "moderation_api"

value = BrandStatus::ENABLED

# Open enum: use .deserialize() to create instances from custom string values
custom = BrandStatus.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `ENABLED` | enabled   |
| `BLOCKED` | blocked   |