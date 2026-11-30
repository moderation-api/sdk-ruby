# RuleFieldType

The kind of value. Numbers are 0 to 1 scores unless `format` is `integer`.

## Example Usage

```ruby
require "moderation_api"

value = RuleFieldType::BOOLEAN

# Open enum: use .deserialize() to create instances from custom string values
custom = RuleFieldType.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `BOOLEAN`      | boolean        |
| `NUMBER`       | number         |
| `STRING`       | string         |
| `ENUM`         | enum           |
| `ORDINAL_ENUM` | ordinal_enum   |