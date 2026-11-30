# RuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```ruby
require "moderation_api"

value = RuleEvaluationMode::MOST_RESTRICTIVE

# Open enum: use .deserialize() to create instances from custom string values
custom = RuleEvaluationMode.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MOST_RESTRICTIVE` | MOST_RESTRICTIVE   |
| `FIRST_MATCH`      | FIRST_MATCH        |