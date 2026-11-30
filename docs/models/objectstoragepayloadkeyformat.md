# ObjectStoragePayloadKeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```typescript
import { ObjectStoragePayloadKeyFormat } from "latitudesh-typescript-sdk/models";

let value: ObjectStoragePayloadKeyFormat = "PARTITIONED_PREFIX_DELIVERY_TIME";
```

## Values

```typescript
"SIMPLE_PREFIX" | "PARTITIONED_PREFIX_EVENT_TIME" | "PARTITIONED_PREFIX_DELIVERY_TIME"
```