# ManagedDatabasePayloadRecovery

Restore from a source database backup (postgres only). Required: Managed Databases no longer accepts new databases, only restores.

## Example Usage

```typescript
import { ManagedDatabasePayloadRecovery } from "latitudesh-typescript-sdk/models";

let value: ManagedDatabasePayloadRecovery = {
  sourceDatabaseName: "<value>",
};
```

## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `sourceDatabaseName` | *string*             | :heavy_check_mark:   | N/A                  |
| `backupId`           | *string*             | :heavy_minus_sign:   | N/A                  |