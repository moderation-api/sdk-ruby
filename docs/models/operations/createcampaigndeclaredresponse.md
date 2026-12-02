# CreateCampaignDeclaredResponse

What the registration declared about the content. `null` means not known.


## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *T.nilable(T::Boolean)*               | :heavy_check_mark:                    | The campaign sends links.             |
| `phone_numbers`                       | *T.nilable(T::Boolean)*               | :heavy_check_mark:                    | The campaign sends phone numbers.     |
| `lending`                             | *T.nilable(T::Boolean)*               | :heavy_check_mark:                    | The campaign sends loan offers.       |
| `age_gated`                           | *T.nilable(T::Boolean)*               | :heavy_check_mark:                    | The campaign sends age-gated content. |