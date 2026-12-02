# ListBrandsStatus

Whether the brand is blocked.

## Example Usage

```ruby
require "moderation_api"

value = ListBrandsStatus::ENABLED

# Open enum: use .deserialize() to create instances from custom string values
custom = ListBrandsStatus.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `ENABLED` | enabled   |
| `BLOCKED` | blocked   |