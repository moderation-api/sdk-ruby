# Signal

## Example Usage

```ruby
require "moderation_api"

value = Signal::OFF_PURPOSE

# Open enum: use .deserialize() to create instances from custom string values
custom = Signal.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `OFF_PURPOSE`      | off_purpose        |
| `SENDER_MISSING`   | sender_missing     |
| `SENDER_SIMILAR`   | sender_similar     |
| `SENDER_MISMATCH`  | sender_mismatch    |
| `URL_NOT_DECLARED` | url_not_declared   |
| `URL_MISMATCH`     | url_mismatch       |