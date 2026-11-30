# PostStorageBucketLifecycleRulesRequest

## Example Usage

```typescript
import { PostStorageBucketLifecycleRulesRequest } from "latitudesh-typescript-sdk/models/operations";

let value: PostStorageBucketLifecycleRulesRequest = {
  bucketId: "<id>",
  lifecycleRulePayload: {
    data: {
      type: "lifecycle_rules",
      attributes: {
        name: "<value>",
        expirationDays: 598628,
      },
    },
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `bucketId`                                                          | *string*                                                            | :heavy_check_mark:                                                  | The object storage bucket ID                                        |
| `lifecycleRulePayload`                                              | [models.LifecycleRulePayload](../../models/lifecyclerulepayload.md) | :heavy_check_mark:                                                  | N/A                                                                 |