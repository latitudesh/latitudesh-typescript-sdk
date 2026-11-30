# ObjectStorageUpdatePayloadBucketLogging

Delivers the access logs of this bucket to another bucket. Only supported for high_performance storage.

## Example Usage

```typescript
import { ObjectStorageUpdatePayloadBucketLogging } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageUpdatePayloadBucketLogging = {
  storageId: "<id>",
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `storageId`                                                                                    | *string*                                                                                       | :heavy_check_mark:                                                                             | Bucket that receives the access logs, in the same project and region.                          |
| `prefix`                                                                                       | *string*                                                                                       | :heavy_minus_sign:                                                                             | Prefix for the log objects.                                                                    |
| `keyFormat`                                                                                    | [models.ObjectStorageUpdatePayloadKeyFormat](../models/objectstorageupdatepayloadkeyformat.md) | :heavy_minus_sign:                                                                             | Format of the log object keys. Defaults to SIMPLE_PREFIX.                                      |