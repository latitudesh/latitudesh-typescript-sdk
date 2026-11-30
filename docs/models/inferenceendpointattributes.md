# InferenceEndpointAttributes

## Example Usage

```typescript
import { InferenceEndpointAttributes } from "latitudesh-typescript-sdk/models";

let value: InferenceEndpointAttributes = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `name`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | The name to send as `model` when calling the endpoint. It never changes.                      |
| `model`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | The catalog model the endpoint runs                                                           |
| `site`                                                                                        | [models.InferenceEndpointSite](../models/inferenceendpointsite.md)                            | :heavy_minus_sign:                                                                            | The site the endpoint runs in                                                                 |
| `status`                                                                                      | [models.InferenceEndpointStatus](../models/inferenceendpointstatus.md)                        | :heavy_minus_sign:                                                                            | Where the endpoint is in its lifecycle                                                        |
| `failureReason`                                                                               | [models.FailureReason](../models/failurereason.md)                                            | :heavy_minus_sign:                                                                            | Why the endpoint is `degraded` or `failed`                                                    |
| `failureMessage`                                                                              | *string*                                                                                      | :heavy_minus_sign:                                                                            | A description of `failure_reason`                                                             |
| `replicas`                                                                                    | [models.Replicas](../models/replicas.md)                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | The time when the endpoint was ordered                                                        |