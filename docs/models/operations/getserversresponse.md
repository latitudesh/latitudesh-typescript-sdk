# GetServersResponse

## Example Usage

```typescript
import { GetServersResponse } from "latitudesh-typescript-sdk/models/operations";

let value: GetServersResponse = {
  result: {
    data: [
      {
        attributes: {
          publicNetwork: {
            id: "pn_2aBcDeFgH",
            ipv4: "10.90.0.0/26",
            ipv6: "2001:db8::/64",
          },
          vpc: {
            id: "vpc_2aBcDeFgH",
            privateIpv4: "10.64.0.3",
            name: "my-vpc",
          },
        },
      },
    ],
  },
};
```

## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `result`                                  | [models.Servers](../../models/servers.md) | :heavy_check_mark:                        | N/A                                       |