# VirtualMachineAttributes

## Example Usage

```typescript
import { VirtualMachineAttributes } from "latitudesh-typescript-sdk/models";

let value: VirtualMachineAttributes = {
  attributes: {
    vpc: {
      id: "vpc_2Zb4yNOxK8w3",
      privateIpv4: "10.64.0.5",
    },
  },
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `id`                                                                                         | *string*                                                                                     | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `type`                                                                                       | [models.VirtualMachineAttributesType](../models/virtualmachineattributestype.md)             | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `attributes`                                                                                 | [models.VirtualMachineAttributesAttributes](../models/virtualmachineattributesattributes.md) | :heavy_minus_sign:                                                                           | N/A                                                                                          |