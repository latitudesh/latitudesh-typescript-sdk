# ObjectStorageAccessKeyPayload

## Example Usage

```typescript
import { ObjectStorageAccessKeyPayload } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageAccessKeyPayload = {
  data: {
    type: "access_keys",
    attributes: {
      project: "<value>",
      accessKeyStorageClass: "standard",
      name: "<value>",
      accessScope: "fullaccess",
      region: "<value>",
    },
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `data`                                                                                     | [models.ObjectStorageAccessKeyPayloadData](../models/objectstorageaccesskeypayloaddata.md) | :heavy_check_mark:                                                                         | N/A                                                                                        |