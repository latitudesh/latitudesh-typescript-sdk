# ListLksClustersRequest

## Example Usage

```typescript
import { ListLksClustersRequest } from "latitudesh-typescript-sdk/models/operations";

let value: ListLksClustersRequest = {
  projectId: "<id>",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `projectId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | Project `id_hash` or slug. Required — clusters are always scoped to a project. |