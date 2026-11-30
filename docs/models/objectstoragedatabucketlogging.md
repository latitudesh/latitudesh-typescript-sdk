# ObjectStorageDataBucketLogging

Delivery of this bucket's access logs to another bucket. Only present when bucket logging is configured.

## Example Usage

```typescript
import { ObjectStorageDataBucketLogging } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageDataBucketLogging = {};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `storageId`                                                                                                            | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | Bucket that receives the access logs.                                                                                  |
| `prefix`                                                                                                               | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | Prefix for the log objects.                                                                                            |
| `keyFormat`                                                                                                            | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | Format of the log object keys: `SIMPLE_PREFIX`, `PARTITIONED_PREFIX_EVENT_TIME` or `PARTITIONED_PREFIX_DELIVERY_TIME`. |