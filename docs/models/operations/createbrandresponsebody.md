# CreateBrandResponseBody

Brand created successfully


## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `id`                                                                                  | *::String*                                                                            | :heavy_check_mark:                                                                    | Your ID for the brand.                                                                |
| `name`                                                                                | *T.nilable(::String)*                                                                 | :heavy_check_mark:                                                                    | The name of the brand.                                                                |
| `status`                                                                              | [Models::Operations::CreateBrandStatus](../../models/operations/createbrandstatus.md) | :heavy_check_mark:                                                                    | Whether the brand is blocked.                                                         |
| `created_at`                                                                          | *::String*                                                                            | :heavy_check_mark:                                                                    | When the brand was created.                                                           |
| `updated_at`                                                                          | *::String*                                                                            | :heavy_check_mark:                                                                    | When the brand was last changed.                                                      |