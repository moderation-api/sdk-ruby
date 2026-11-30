# ChannelPolicyType

`classifier` scores content and can flag it. `insight` only reports (sentiment, language, tone). `entity` finds and masks entities (PII, URLs). `custom_model` and `ai_agent` are models made for the organization.

## Example Usage

```ruby
require "moderation_api"

value = ChannelPolicyType::CLASSIFIER

# Open enum: use .deserialize() to create instances from custom string values
custom = ChannelPolicyType.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `CLASSIFIER`   | classifier     |
| `INSIGHT`      | insight        |
| `ENTITY`       | entity         |
| `CUSTOM_MODEL` | custom_model   |
| `AI_AGENT`     | ai_agent       |