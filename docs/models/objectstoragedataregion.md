# ObjectStorageDataRegion

Region information where the object storage is located

## Example Usage

```typescript
import { ObjectStorageDataRegion } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageDataRegion = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `id`                                                               | *string*                                                           | :heavy_minus_sign:                                                 | Region identifier                                                  |
| `city`                                                             | *string*                                                           | :heavy_minus_sign:                                                 | City identifier                                                    |
| `country`                                                          | *string*                                                           | :heavy_minus_sign:                                                 | Country name                                                       |
| `site`                                                             | [models.ObjectStorageDataSite](../models/objectstoragedatasite.md) | :heavy_minus_sign:                                                 | N/A                                                                |