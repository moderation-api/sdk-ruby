# RuleAction

What content gets when the rule matches: `allow`, `review` or `reject`.

## Example Usage

```ruby
require "moderation_api"

value = RuleAction::REVIEW

# Open enum: use .deserialize() to create instances from custom string values
custom = RuleAction.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `REVIEW` | review   |
| `ALLOW`  | allow    |
| `REJECT` | reject   |