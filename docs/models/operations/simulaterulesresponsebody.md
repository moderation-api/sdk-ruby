# SimulateRulesResponseBody

Simulation finished


## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `actual`                                                                         | [Models::Operations::Actual](../../models/operations/actual.md)                  | :heavy_check_mark:                                                               | What the sample got from the rules the channel ran at the time.                  |
| `simulated`                                                                      | [Models::Operations::Simulated](../../models/operations/simulated.md)            | :heavy_check_mark:                                                               | What the sample would get from the rules you sent.                               |
| `sample_size`                                                                    | *::Integer*                                                                      | :heavy_check_mark:                                                               | How many of the channel's recent requests were checked. 0 when it has none.      |
| `time_range`                                                                     | [T.nilable(Models::Operations::TimeRange)](../../models/operations/timerange.md) | :heavy_check_mark:                                                               | When the sampled requests were made.                                             |