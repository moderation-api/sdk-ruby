# RuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```ruby
require "moderation_api"

value = RuleEvaluationMode::MOST_RESTRICTIVE
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MOST_RESTRICTIVE` | MOST_RESTRICTIVE   |
| `FIRST_MATCH`      | FIRST_MATCH        |