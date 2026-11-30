# ByModel

## Example Usage

```typescript
import { ByModel } from "latitudesh-typescript-sdk/models";

let value: ByModel = {
  model: "qwen3-30b-a3b-fp8",
  estimatedCost: "0.000599",
  estimatedCostByMeter: {
    input: "0.000125",
    cachedInput: "0.000125",
    output: "0.000125",
  },
  ttftMs: {
    p50: 412,
  },
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               | Example                                                                                                   |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `model`                                                                                                   | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | N/A                                                                                                       | qwen3-30b-a3b-fp8                                                                                         |
| `requests`                                                                                                | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | N/A                                                                                                       |                                                                                                           |
| `inputTokens`                                                                                             | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | Input tokens, including cached input tokens                                                               |                                                                                                           |
| `outputTokens`                                                                                            | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | N/A                                                                                                       |                                                                                                           |
| `estimatedCost`                                                                                           | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | Estimated USD at current model prices; null when tokens were used on a meter without a price              | 0.000599                                                                                                  |
| `cachedInputTokens`                                                                                       | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | Part of input_tokens served from the prompt cache                                                         |                                                                                                           |
| `estimatedCostByMeter`                                                                                    | [models.EstimatedCostByMeter](../models/estimatedcostbymeter.md)                                          | :heavy_minus_sign:                                                                                        | estimated_cost split by billing meter; input covers the uncached input tokens                             |                                                                                                           |
| `ttftMs`                                                                                                  | [models.TtftMs](../models/ttftms.md)                                                                      | :heavy_minus_sign:                                                                                        | Time to first token in milliseconds over the range, measured at the cluster gateway for streamed requests |                                                                                                           |