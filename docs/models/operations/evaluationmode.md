# EvaluationMode

How the rules combine. Defaults to the channel's `ruleEvaluationMode`.

## Example Usage

```ruby
require "moderation_api"

value = EvaluationMode::MOST_RESTRICTIVE
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MOST_RESTRICTIVE` | MOST_RESTRICTIVE   |
| `FIRST_MATCH`      | FIRST_MATCH        |