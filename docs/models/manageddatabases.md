# ManagedDatabases

## Example Usage

```typescript
import { ManagedDatabases } from "latitudesh-typescript-sdk/models";

let value: ManagedDatabases = {
  data: [
    {
      id: "db_a1b2c3d4",
      attributes: {
        status: "running",
      },
    },
  ],
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `data`                                                                       | [models.ManagedDatabaseAttributes](../models/manageddatabaseattributes.md)[] | :heavy_minus_sign:                                                           | N/A                                                                          |