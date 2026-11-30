# PatchStorageBucketsRequest

## Example Usage

```typescript
import { PatchStorageBucketsRequest } from "latitudesh-typescript-sdk/models/operations";

let value: PatchStorageBucketsRequest = {
  id: "<id>",
  objectStorageUpdatePayload: {
    data: {
      type: "objects",
      attributes: {},
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `id`                                                                            | *string*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `objectStorageUpdatePayload`                                                    | [models.ObjectStorageUpdatePayload](../../models/objectstorageupdatepayload.md) | :heavy_check_mark:                                                              | N/A                                                                             |