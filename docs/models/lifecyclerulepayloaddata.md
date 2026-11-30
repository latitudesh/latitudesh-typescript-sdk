# LifecycleRulePayloadData

## Example Usage

```typescript
import { LifecycleRulePayloadData } from "latitudesh-typescript-sdk/models";

let value: LifecycleRulePayloadData = {
  type: "lifecycle_rules",
  attributes: {
    name: "<value>",
    expirationDays: 598628,
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `type`                                                                               | [models.LifecycleRulePayloadType](../models/lifecyclerulepayloadtype.md)             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `attributes`                                                                         | [models.LifecycleRulePayloadAttributes](../models/lifecyclerulepayloadattributes.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |