# IndexVirtualMachineResponse

## Example Usage

```typescript
import { IndexVirtualMachineResponse } from "latitudesh-typescript-sdk/models/operations";

let value: IndexVirtualMachineResponse = {
  result: {
    data: [
      {
        attributes: {
          vpc: {
            id: "vpc_2Zb4yNOxK8w3",
            privateIpv4: "10.64.0.5",
          },
        },
      },
    ],
  },
};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `result`                                                  | [models.VirtualMachines](../../models/virtualmachines.md) | :heavy_check_mark:                                        | N/A                                                       |