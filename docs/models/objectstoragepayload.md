# ObjectStoragePayload

## Example Usage

```typescript
import { ObjectStoragePayload } from "latitudesh-typescript-sdk/models";

let value: ObjectStoragePayload = {
  data: {
    type: "objects",
    attributes: {
      project: "<value>",
      name: "<value>",
      region: "<value>",
    },
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `data`                                                                   | [models.ObjectStoragePayloadData](../models/objectstoragepayloaddata.md) | :heavy_check_mark:                                                       | N/A                                                                      |