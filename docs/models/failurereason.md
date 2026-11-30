# FailureReason

Why the endpoint is `degraded` or `failed`

## Example Usage

```typescript
import { FailureReason } from "latitudesh-typescript-sdk/models";

let value: FailureReason = "retries_exhausted";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"retries_exhausted" | "no_gpu_sizing" | "replica_lost" | "no_capacity" | "model_unavailable" | Unrecognized<string>
```