# UpdateChannelWordlistsType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```ruby
require "moderation_api"

value = UpdateChannelWordlistsType::BLOCK_LIST
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `BLOCK_LIST`   | BLOCK_LIST     |
| `REQUIRE_LIST` | REQUIRE_LIST   |
| `PASS_LIST`    | PASS_LIST      |