# VirtualMachines

## Example Usage

```typescript
import { VirtualMachines } from "latitudesh-typescript-sdk/models";

let value: VirtualMachines = {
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
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `data`                                                                     | [models.VirtualMachineAttributes](../models/virtualmachineattributes.md)[] | :heavy_minus_sign:                                                         | N/A                                                                        |
| `meta`                                                                     | [models.PaginationMeta](../models/paginationmeta.md)                       | :heavy_minus_sign:                                                         | N/A                                                                        |