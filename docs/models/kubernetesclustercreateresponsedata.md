# KubernetesClusterCreateResponseData

## Example Usage

```typescript
import { KubernetesClusterCreateResponseData } from "latitudesh-typescript-sdk/models";

let value: KubernetesClusterCreateResponseData = {
  id: "<id>",
  type: "kubernetes_clusters",
  attributes: {
    name: "<value>",
    status: "<value>",
  },
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                       | *string*                                                                                                   | :heavy_check_mark:                                                                                         | The cluster ID in hashed format (kc_<hash>)                                                                |
| `type`                                                                                                     | [models.KubernetesClusterCreateResponseType](../models/kubernetesclustercreateresponsetype.md)             | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `attributes`                                                                                               | [models.KubernetesClusterCreateResponseAttributes](../models/kubernetesclustercreateresponseattributes.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |