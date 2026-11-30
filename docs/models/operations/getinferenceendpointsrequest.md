# GetInferenceEndpointsRequest

## Example Usage

```typescript
import { GetInferenceEndpointsRequest } from "latitudesh-typescript-sdk/models/operations";

let value: GetInferenceEndpointsRequest = {
  projectId: "<id>",
};
```

## Fields

| Field                                                                                                                                 | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `projectId`                                                                                                                           | *string*                                                                                                                              | :heavy_check_mark:                                                                                                                    | Project ID or Slug                                                                                                                    |
| `pageSize`                                                                                                                            | *number*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | Number of items to return per page                                                                                                    |
| `pageNumber`                                                                                                                          | *number*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | Page number to return (starts at 1)                                                                                                   |
| `statsTotal`                                                                                                                          | *string*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | Request aggregate stats in the response `meta`. Use `count` to get the total number of records, returned as `meta.stats.total.count`. |