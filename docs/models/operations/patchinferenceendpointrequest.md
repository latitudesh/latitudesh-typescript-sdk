# PatchInferenceEndpointRequest

## Example Usage

```typescript
import { PatchInferenceEndpointRequest } from "latitudesh-typescript-sdk/models/operations";

let value: PatchInferenceEndpointRequest = {
  id: "<id>",
  updateInferenceEndpoint: {
    data: {
      type: "inference_endpoints",
      attributes: {
        replicas: 986815,
      },
    },
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `id`                                                                      | *string*                                                                  | :heavy_check_mark:                                                        | Endpoint ID                                                               |
| `updateInferenceEndpoint`                                                 | [models.UpdateInferenceEndpoint](../../models/updateinferenceendpoint.md) | :heavy_check_mark:                                                        | N/A                                                                       |