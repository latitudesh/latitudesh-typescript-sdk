# CreateInferenceEndpointAttributes

## Example Usage

```typescript
import { CreateInferenceEndpointAttributes } from "latitudesh-typescript-sdk/models";

let value: CreateInferenceEndpointAttributes = {
  projectId: "<id>",
  label: "<value>",
  model: "2",
  site: "ASH",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `projectId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | Project ID or Slug                                                             |
| `label`                                                                        | *string*                                                                       | :heavy_check_mark:                                                             | Names the endpoint: its `name` is built as `ded-<label>-<suffix>`              |
| `model`                                                                        | *string*                                                                       | :heavy_check_mark:                                                             | An enabled model from `GET /inference/models`                                  |
| `site`                                                                         | [models.CreateInferenceEndpointSite](../models/createinferenceendpointsite.md) | :heavy_check_mark:                                                             | The site to run the endpoint in                                                |
| `replicas`                                                                     | *number*                                                                       | :heavy_minus_sign:                                                             | How many replicas of the model to run                                          |