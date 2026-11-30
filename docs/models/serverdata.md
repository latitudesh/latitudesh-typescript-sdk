# ServerData

## Example Usage

```typescript
import { ServerData } from "latitudesh-typescript-sdk/models";

let value: ServerData = {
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
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `id`                                                             | *string*                                                         | :heavy_minus_sign:                                               | N/A                                                              |
| `type`                                                           | *string*                                                         | :heavy_minus_sign:                                               | N/A                                                              |
| `attributes`                                                     | [models.ServerDataAttributes](../models/serverdataattributes.md) | :heavy_minus_sign:                                               | N/A                                                              |