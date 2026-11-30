# ObjectStorageUpdatePayloadAttributes

## Example Usage

```typescript
import { ObjectStorageUpdatePayloadAttributes } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageUpdatePayloadAttributes = {};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `versioning`                                                                                            | *boolean*                                                                                               | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `locking`                                                                                               | *boolean*                                                                                               | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `retentionMode`                                                                                         | *string*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `retentionPeriod`                                                                                       | *number*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `bucketLogging`                                                                                         | [models.ObjectStorageUpdatePayloadBucketLogging](../models/objectstorageupdatepayloadbucketlogging.md)  | :heavy_minus_sign:                                                                                      | Delivers the access logs of this bucket to another bucket. Only supported for high_performance storage. |