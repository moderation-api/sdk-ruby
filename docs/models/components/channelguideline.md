# ChannelGuideline


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `key`                                                                         | *::String*                                                                    | :heavy_check_mark:                                                            | The guideline key. It names the guideline in results and rules.               |
| `instructions`                                                                | *::String*                                                                    | :heavy_check_mark:                                                            | What the guideline flags, in plain words.                                     |
| `flag`                                                                        | *T::Boolean*                                                                  | :heavy_check_mark:                                                            | Whether the policy flags content. When false, the policy only scores it.      |
| `threshold`                                                                   | *T.nilable(::Float)*                                                          | :heavy_check_mark:                                                            | The score (0 to 1) at which the guideline flags. Null uses the model default. |