# CreateInferenceEndpoint

## Example Usage

```typescript
import { CreateInferenceEndpoint } from "latitudesh-typescript-sdk/models";

let value: CreateInferenceEndpoint = {
  data: {
    type: "inference_endpoints",
    attributes: {
      projectId: "<id>",
      label: "<value>",
      model: "Impala",
      site: "ASH",
    },
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `data`                                                                         | [models.CreateInferenceEndpointData](../models/createinferenceendpointdata.md) | :heavy_check_mark:                                                             | N/A                                                                            |