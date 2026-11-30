# ObjectStoragePayloadData

## Example Usage

```typescript
import { ObjectStoragePayloadData } from "latitudesh-typescript-sdk/models";

let value: ObjectStoragePayloadData = {
  type: "objects",
  attributes: {
    project: "<value>",
    name: "<value>",
    region: "<value>",
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `type`                                                                               | [models.ObjectStoragePayloadType](../models/objectstoragepayloadtype.md)             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `attributes`                                                                         | [models.ObjectStoragePayloadAttributes](../models/objectstoragepayloadattributes.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |