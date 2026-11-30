# EstimatedCostByMeter

estimated_cost split by billing meter; input covers the uncached input tokens

## Example Usage

```typescript
import { EstimatedCostByMeter } from "latitudesh-typescript-sdk/models";

let value: EstimatedCostByMeter = {
  input: "0.000125",
  cachedInput: "0.000125",
  output: "0.000125",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          | Example                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `input`                                                                              | *string*                                                                             | :heavy_minus_sign:                                                                   | Estimated USD for the meter at its current price; null when its tokens have no price | 0.000125                                                                             |
| `cachedInput`                                                                        | *string*                                                                             | :heavy_minus_sign:                                                                   | Estimated USD for the meter at its current price; null when its tokens have no price | 0.000125                                                                             |
| `output`                                                                             | *string*                                                                             | :heavy_minus_sign:                                                                   | Estimated USD for the meter at its current price; null when its tokens have no price | 0.000125                                                                             |