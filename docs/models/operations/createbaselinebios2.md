# CreateBaselineBios2

Expected BIOS settings, keyed by setting id. Each value is the string 'enabled' or 'disabled'. Whether a server supports a setting is checked when the baseline is delivered

## Example Usage

```typescript
import { CreateBaselineBios2 } from "latitudesh-typescript-sdk/models/operations";

let value: CreateBaselineBios2 = {};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `cpuVirtualization`                                                                              | [operations.CpuVirtualization2](../../models/operations/cpuvirtualization2.md)                   | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `simultaneousMultithreading`                                                                     | [operations.SimultaneousMultithreading2](../../models/operations/simultaneousmultithreading2.md) | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `iommu`                                                                                          | [operations.Iommu2](../../models/operations/iommu2.md)                                           | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `srIov`                                                                                          | [operations.SrIov2](../../models/operations/sriov2.md)                                           | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `processorCStates`                                                                               | [operations.ProcessorCStates2](../../models/operations/processorcstates2.md)                     | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `turboBoost`                                                                                     | [operations.TurboBoost2](../../models/operations/turboboost2.md)                                 | :heavy_minus_sign:                                                                               | N/A                                                                                              |