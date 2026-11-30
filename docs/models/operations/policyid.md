# PolicyId

The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded.

## Example Usage

```ruby
require "moderation_api"

value = PolicyId::INTENT_TO_SHARE
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `INTENT_TO_SHARE`  | intent_to_share    |
| `ILLICIT`          | illicit            |
| `ILLICIT_DRUGS`    | illicit_drugs      |
| `ILLICIT_ALCOHOL`  | illicit_alcohol    |
| `ILLICIT_FIREARMS` | illicit_firearms   |
| `ILLICIT_TOBACCO`  | illicit_tobacco    |
| `ILLICIT_GAMBLING` | illicit_gambling   |
| `ADULT`            | adult              |
| `SELF_PROMOTION`   | self_promotion     |