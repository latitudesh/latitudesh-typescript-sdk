# InferenceEndpointStatus

Where the endpoint is in its lifecycle

## Example Usage

```typescript
import { InferenceEndpointStatus } from "latitudesh-typescript-sdk/models";

let value: InferenceEndpointStatus = "degraded";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"provisioning" | "running" | "degraded" | "failed" | Unrecognized<string>
```