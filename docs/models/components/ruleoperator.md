# RuleOperator

## Example Usage

```ruby
require "moderation_api"

value = RuleOperator::EQ

# Open enum: use .deserialize() to create instances from custom string values
custom = RuleOperator.deserialize("custom_value")
```


## Values

| Name     | Value    |
| -------- | -------- |
| `EQ`     | eq       |
| `NEQ`    | neq      |
| `GT`     | gt       |
| `GTE`    | gte      |
| `LT`     | lt       |
| `LTE`    | lte      |
| `IN`     | in       |
| `NOT_IN` | not_in   |
| `EXISTS` | exists   |