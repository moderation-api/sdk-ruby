# UpdateCampaignDeclaredRequest

What the registration declared about the content. Use `null` for a value that you do not know.


## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *T.nilable(T::Boolean)*               | :heavy_minus_sign:                    | The campaign sends links.             |
| `phone_numbers`                       | *T.nilable(T::Boolean)*               | :heavy_minus_sign:                    | The campaign sends phone numbers.     |
| `lending`                             | *T.nilable(T::Boolean)*               | :heavy_minus_sign:                    | The campaign sends loan offers.       |
| `age_gated`                           | *T.nilable(T::Boolean)*               | :heavy_minus_sign:                    | The campaign sends age-gated content. |