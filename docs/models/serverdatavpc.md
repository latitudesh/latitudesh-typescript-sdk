# ServerDataVpc

**Preview.** The VPC this server is in, or null.

## Example Usage

```typescript
import { ServerDataVpc } from "latitudesh-typescript-sdk/models";

let value: ServerDataVpc = {
  id: "vpc_2aBcDeFgH",
  privateIpv4: "10.64.0.3",
  name: "my-vpc",
};
```

## Fields

| Field              | Type               | Required           | Description        | Example            |
| ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *string*           | :heavy_minus_sign: | N/A                | vpc_2aBcDeFgH      |
| `privateIpv4`      | *string*           | :heavy_minus_sign: | N/A                | 10.64.0.3          |
| `name`             | *string*           | :heavy_minus_sign: | N/A                | my-vpc             |