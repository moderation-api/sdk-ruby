# ChannelWordlistType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```ruby
require "moderation_api"

value = ChannelWordlistType::BLOCK_LIST

# Open enum: use .deserialize() to create instances from custom string values
custom = ChannelWordlistType.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `BLOCK_LIST`   | BLOCK_LIST     |
| `REQUIRE_LIST` | REQUIRE_LIST   |
| `PASS_LIST`    | PASS_LIST      |