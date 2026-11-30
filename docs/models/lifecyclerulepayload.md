# LifecycleRulePayload

## Example Usage

```typescript
import { LifecycleRulePayload } from "latitudesh-typescript-sdk/models";

let value: LifecycleRulePayload = {
  data: {
    type: "lifecycle_rules",
    attributes: {
      name: "<value>",
      expirationDays: 598628,
    },
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `data`                                                                   | [models.LifecycleRulePayloadData](../models/lifecyclerulepayloaddata.md) | :heavy_check_mark:                                                       | N/A                                                                      |