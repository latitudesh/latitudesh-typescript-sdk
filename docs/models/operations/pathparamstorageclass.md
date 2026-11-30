# PathParamStorageClass

Backend storage tier of the access key. `standard` targets Wasabi; `high_performance` targets VAST.

## Example Usage

```typescript
import { PathParamStorageClass } from "latitudesh-typescript-sdk/models/operations";

let value: PathParamStorageClass = "standard";
```

## Values

```typescript
"standard" | "high_performance"
```