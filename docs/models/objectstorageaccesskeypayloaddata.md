# ObjectStorageAccessKeyPayloadData

## Example Usage

```typescript
import { ObjectStorageAccessKeyPayloadData } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageAccessKeyPayloadData = {
  type: "access_keys",
  attributes: {
    project: "<value>",
    accessKeyStorageClass: "standard",
    name: "<value>",
    accessScope: "fullaccess",
    region: "<value>",
  },
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                 | [models.ObjectStorageAccessKeyPayloadType](../models/objectstorageaccesskeypayloadtype.md)             | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `attributes`                                                                                           | [models.ObjectStorageAccessKeyPayloadAttributes](../models/objectstorageaccesskeypayloadattributes.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |