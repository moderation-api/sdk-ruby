# RuleDefaultAction

The action when no rule matches.

## Example Usage

```ruby
require "moderation_api"

value = RuleDefaultAction::REVIEW

# Open enum: use .deserialize() to create instances from custom string values
custom = RuleDefaultAction.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `REVIEW` | review   |
| `ALLOW`  | allow    |
| `REJECT` | reject   |