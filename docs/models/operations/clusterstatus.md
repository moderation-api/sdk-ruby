# ClusterStatus

baseline: what the campaign is expected to send. pending: a new group that no person decided yet. allowed: a person allowed it. rejected: a person rejected it, and its messages are rejected.

## Example Usage

```ruby
require "moderation_api"

value = ClusterStatus::BASELINE

# Open enum: use .deserialize() to create instances from custom string values
custom = ClusterStatus.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `BASELINE` | baseline   |
| `PENDING`  | pending    |
| `ALLOWED`  | allowed    |
| `REJECTED` | rejected   |