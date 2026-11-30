# ObjectStorageUpdatePayloadKeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```typescript
import { ObjectStorageUpdatePayloadKeyFormat } from "latitudesh-typescript-sdk/models";

let value: ObjectStorageUpdatePayloadKeyFormat = "SIMPLE_PREFIX";
```

## Values

```typescript
"SIMPLE_PREFIX" | "PARTITIONED_PREFIX_EVENT_TIME" | "PARTITIONED_PREFIX_DELIVERY_TIME"
```