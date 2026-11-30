# CreateInferenceEndpointData

## Example Usage

```typescript
import { CreateInferenceEndpointData } from "latitudesh-typescript-sdk/models";

let value: CreateInferenceEndpointData = {
  type: "inference_endpoints",
  attributes: {
    projectId: "<id>",
    label: "<value>",
    model: "Impala",
    site: "ASH",
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `type`                                                                                     | [models.CreateInferenceEndpointType](../models/createinferenceendpointtype.md)             | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `attributes`                                                                               | [models.CreateInferenceEndpointAttributes](../models/createinferenceendpointattributes.md) | :heavy_check_mark:                                                                         | N/A                                                                                        |