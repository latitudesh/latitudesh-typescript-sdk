# User

Provider-side IAM user the access key belongs to.

## Example Usage

```typescript
import { User } from "latitudesh-typescript-sdk/models/operations";

let value: User = {};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `userId`                                                     | *any*                                                        | :heavy_minus_sign:                                           | Provider user ID (a string for Wasabi, an integer for VAST). |
| `username`                                                   | *string*                                                     | :heavy_minus_sign:                                           | Provider user name.                                          |
| `arn`                                                        | *string*                                                     | :heavy_minus_sign:                                           | Provider user ARN or identifier.                             |