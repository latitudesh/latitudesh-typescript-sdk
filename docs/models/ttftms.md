# TtftMs

Time to first token in milliseconds over the range, measured at the cluster gateway for streamed requests

## Example Usage

```typescript
import { TtftMs } from "latitudesh-typescript-sdk/models";

let value: TtftMs = {
  p50: 412,
};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    | Example                                        |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `p50`                                          | *number*                                       | :heavy_minus_sign:                             | Median; null when there is no streamed request | 412                                            |