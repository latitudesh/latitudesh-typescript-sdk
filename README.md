# latitudesh-typescript-sdk
<!-- Start Summary [summary] -->
## Summary

Latitude.sh API: The Latitude.sh API is a RESTful API to manage your Latitude.sh account. It allows you to perform the same actions as the Latitude.sh dashboard.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [latitudesh-typescript-sdk](#latitudesh-typescript-sdk)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Pagination](#pagination)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add latitudesh-typescript-sdk
```

### PNPM

```bash
pnpm add latitudesh-typescript-sdk
```

### Bun

```bash
bun add latitudesh-typescript-sdk
```

### Yarn

```bash
yarn add latitudesh-typescript-sdk
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.


### Model Context Protocol (MCP) Server

This SDK is also an installable MCP server where the various SDK methods are
exposed as tools that can be invoked by AI applications.

> Node.js v20 or greater is required to run the MCP server from npm.

<details>
<summary>Claude installation steps</summary>

Add the following server definition to your `claude_desktop_config.json` file:

```json
{
  "mcpServers": {
    "Latitudesh": {
      "command": "npx",
      "args": [
        "-y", "--package", "latitudesh-typescript-sdk",
        "--",
        "mcp", "start",
        "--bearer", "..."
      ]
    }
  }
}
```

</details>

<details>
<summary>Cursor installation steps</summary>

Create a `.cursor/mcp.json` file in your project root with the following content:

```json
{
  "mcpServers": {
    "Latitudesh": {
      "command": "npx",
      "args": [
        "-y", "--package", "latitudesh-typescript-sdk",
        "--",
        "mcp", "start",
        "--bearer", "..."
      ]
    }
  }
}
```

</details>

You can also run MCP servers as a standalone binary with no additional dependencies. You must pull these binaries from available Github releases:

```bash
curl -L -o mcp-server \
    https://github.com/{org}/{repo}/releases/download/{tag}/mcp-server-bun-darwin-arm64 && \
chmod +x mcp-server
```

If the repo is a private repo you must add your Github PAT to download a release `-H "Authorization: Bearer {GITHUB_PAT}"`.


```json
{
  "mcpServers": {
    "Todos": {
      "command": "./DOWNLOAD/PATH/mcp-server",
      "args": [
        "start"
      ]
    }
  }
}
```

For a full list of server arguments, run:

```sh
npx -y --package latitudesh-typescript-sdk -- mcp start --help
```
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk/node";

const sdk = new Latitudesh();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list();

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name     | Type   | Scheme  | Environment Variable |
| -------- | ------ | ------- | -------------------- |
| `bearer` | apiKey | API key | `LATITUDESH_BEARER`  |

To authenticate with the API the `bearer` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list();

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [ApiKeys](docs/sdks/apikeys/README.md)

* [list](docs/sdks/apikeys/README.md#list) - List API keys
* [create](docs/sdks/apikeys/README.md#create) - Create API key
* [update](docs/sdks/apikeys/README.md#update) - Rotate API key
* [delete](docs/sdks/apikeys/README.md#delete) - Delete API key
* [updateApiKey](docs/sdks/apikeys/README.md#updateapikey) - Update API key settings

### [BaselinesPreview](docs/sdks/baselinespreview/README.md)

* [getBaselines](docs/sdks/baselinespreview/README.md#getbaselines) - List baselines
* [createBaseline](docs/sdks/baselinespreview/README.md#createbaseline) - Create baseline
* [getBaseline](docs/sdks/baselinespreview/README.md#getbaseline) - Retrieve baseline
* [destroyBaseline](docs/sdks/baselinespreview/README.md#destroybaseline) - Delete baseline

### [Billing](docs/sdks/billing/README.md)

* [listUsage](docs/sdks/billing/README.md#listusage) - Retrieve billing usage

### [BlockStorage](docs/sdks/blockstorage/README.md)

* [listVolumes](docs/sdks/blockstorage/README.md#listvolumes) - List volumes
* [createVolume](docs/sdks/blockstorage/README.md#createvolume) - Create volume
* [retrieveVolume](docs/sdks/blockstorage/README.md#retrievevolume) - Retrieve volume
* [deleteVolume](docs/sdks/blockstorage/README.md#deletevolume) - Delete volume
* [updateVolume](docs/sdks/blockstorage/README.md#updatevolume) - Update volume
* [~~mountVolume~~](docs/sdks/blockstorage/README.md#mountvolume) - Mount volume (deprecated) :warning: **Deprecated**
* [mapVolume](docs/sdks/blockstorage/README.md#mapvolume) - Map volume
* [unmapVolume](docs/sdks/blockstorage/README.md#unmapvolume) - Unmap volume

### [Clusters](docs/sdks/clusters/README.md)

* [getProjectClusterRequirements](docs/sdks/clusters/README.md#getprojectclusterrequirements) - Get cluster requirements
* [updateProjectClusterRequirements](docs/sdks/clusters/README.md#updateprojectclusterrequirements) - Change cluster requirements
* [signProjectClusterRequirements](docs/sdks/clusters/README.md#signprojectclusterrequirements) - Sign cluster requirements
* [getProjectClusterRequirementSignoffs](docs/sdks/clusters/README.md#getprojectclusterrequirementsignoffs) - List cluster requirement sign-offs
* [getProjectClusterNodeGroups](docs/sdks/clusters/README.md#getprojectclusternodegroups) - List cluster node groups
* [createProjectClusterNodeGroup](docs/sdks/clusters/README.md#createprojectclusternodegroup) - Create a cluster node group
* [deleteProjectClusterNodeGroup](docs/sdks/clusters/README.md#deleteprojectclusternodegroup) - Delete a cluster node group
* [updateProjectClusterNodeGroup](docs/sdks/clusters/README.md#updateprojectclusternodegroup) - Update a cluster node group

### [ElasticIps](docs/sdks/elasticips/README.md)

* [listElasticIps](docs/sdks/elasticips/README.md#listelasticips) - List Elastic IPs
* [createElasticIp](docs/sdks/elasticips/README.md#createelasticip) - Create an Elastic IP
* [getElasticIp](docs/sdks/elasticips/README.md#getelasticip) - Retrieve an Elastic IP
* [deleteElasticIp](docs/sdks/elasticips/README.md#deleteelasticip) - Release an Elastic IP
* [updateElasticIp](docs/sdks/elasticips/README.md#updateelasticip) - Move an Elastic IP
* [listElasticIpBgpSessions](docs/sdks/elasticips/README.md#listelasticipbgpsessions) - List BGP sessions
* [createElasticIpBgpSession](docs/sdks/elasticips/README.md#createelasticipbgpsession) - Create a BGP session
* [getElasticIpBgpSession](docs/sdks/elasticips/README.md#getelasticipbgpsession) - Retrieve a BGP session
* [deleteElasticIpBgpSession](docs/sdks/elasticips/README.md#deleteelasticipbgpsession) - Delete a BGP session

### [Events](docs/sdks/events/README.md)

* [list](docs/sdks/events/README.md#list) - List events

### [FilesystemStorage](docs/sdks/filesystemstorage/README.md)

* [createFilesystem](docs/sdks/filesystemstorage/README.md#createfilesystem) - Create filesystem
* [listFilesystems](docs/sdks/filesystemstorage/README.md#listfilesystems) - List filesystems
* [deleteFilesystem](docs/sdks/filesystemstorage/README.md#deletefilesystem) - Delete filesystem
* [updateFilesystem](docs/sdks/filesystemstorage/README.md#updatefilesystem) - Update filesystem
* [getFilesystemAttachment](docs/sdks/filesystemstorage/README.md#getfilesystemattachment) - Get filesystem attachment
* [attachFilesystem](docs/sdks/filesystemstorage/README.md#attachfilesystem) - Attach filesystem to server
* [detachFilesystem](docs/sdks/filesystemstorage/README.md#detachfilesystem) - Detach filesystem from server

### [Firewalls](docs/sdks/firewalls/README.md)

* [getAllFirewallAssignments](docs/sdks/firewalls/README.md#getallfirewallassignments) - List firewall assignments
* [create](docs/sdks/firewalls/README.md#create) - Create firewall
* [list](docs/sdks/firewalls/README.md#list) - List firewalls
* [get](docs/sdks/firewalls/README.md#get) - Retrieve firewall
* [update](docs/sdks/firewalls/README.md#update) - Update firewall
* [delete](docs/sdks/firewalls/README.md#delete) - Delete firewall
* [listAssignments](docs/sdks/firewalls/README.md#listassignments) - Firewall assignments
* [deleteAssignment](docs/sdks/firewalls/README.md#deleteassignment) - Delete assignment

### [Firewalls.Assignments](docs/sdks/assignments/README.md)

* [create](docs/sdks/assignments/README.md#create) - Assign server to firewall

### [Inference](docs/sdks/inference/README.md)

* [getInferenceModels](docs/sdks/inference/README.md#getinferencemodels) - List available inference models
* [getInferenceApiKeys](docs/sdks/inference/README.md#getinferenceapikeys) - List inference API keys
* [postInferenceApiKey](docs/sdks/inference/README.md#postinferenceapikey) - Create an inference API key
* [deleteInferenceApiKey](docs/sdks/inference/README.md#deleteinferenceapikey) - Revoke an inference API key
* [getInferenceUsage](docs/sdks/inference/README.md#getinferenceusage) - Get inference usage for a project
* [getInferenceEndpoints](docs/sdks/inference/README.md#getinferenceendpoints) - List dedicated inference endpoints
* [postInferenceEndpoint](docs/sdks/inference/README.md#postinferenceendpoint) - Order a dedicated inference endpoint
* [getInferenceEndpoint](docs/sdks/inference/README.md#getinferenceendpoint) - Retrieve a dedicated inference endpoint
* [deleteInferenceEndpoint](docs/sdks/inference/README.md#deleteinferenceendpoint) - Delete a dedicated inference endpoint
* [patchInferenceEndpoint](docs/sdks/inference/README.md#patchinferenceendpoint) - Scale a dedicated inference endpoint

### [IpAddresses](docs/sdks/ipaddresses/README.md)

* [list](docs/sdks/ipaddresses/README.md#list) - List IPs
* [get](docs/sdks/ipaddresses/README.md#get) - Retrieve an IP

### [~~KubernetesClusters~~](docs/sdks/kubernetesclusters/README.md)

* [~~listKubernetesClusters~~](docs/sdks/kubernetesclusters/README.md#listkubernetesclusters) - List Kubernetes Clusters :warning: **Deprecated**
* [~~createKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#createkubernetescluster) - Create a Kubernetes Cluster :warning: **Deprecated**
* [~~listKubernetesAvailableVersions~~](docs/sdks/kubernetesclusters/README.md#listkubernetesavailableversions) - List Available Kubernetes Versions :warning: **Deprecated**
* [~~getKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#getkubernetescluster) - Get a Kubernetes Cluster :warning: **Deprecated**
* [~~deleteKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#deletekubernetescluster) - Delete a Kubernetes Cluster :warning: **Deprecated**
* [~~updateKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#updatekubernetescluster) - Update Kubernetes Cluster :warning: **Deprecated**
* [~~getKubernetesClusterKubeconfig~~](docs/sdks/kubernetesclusters/README.md#getkubernetesclusterkubeconfig) - Get Kubernetes Cluster Kubeconfig :warning: **Deprecated**

### [Lks](docs/sdks/lks/README.md)

* [listLksClusters](docs/sdks/lks/README.md#listlksclusters) - List LKS clusters
* [createLksCluster](docs/sdks/lks/README.md#createlkscluster) - Create an LKS cluster
* [getLksCluster](docs/sdks/lks/README.md#getlkscluster) - Get an LKS cluster
* [deleteLksCluster](docs/sdks/lks/README.md#deletelkscluster) - Delete an LKS cluster
* [updateLksCluster](docs/sdks/lks/README.md#updatelkscluster) - Update an LKS cluster
* [getLksClusterKubeconfig](docs/sdks/lks/README.md#getlksclusterkubeconfig) - Get the cluster kubeconfig
* [listLksNodePools](docs/sdks/lks/README.md#listlksnodepools) - List node pools
* [createLksNodePool](docs/sdks/lks/README.md#createlksnodepool) - Create a node pool
* [getLksNodePool](docs/sdks/lks/README.md#getlksnodepool) - Get a node pool
* [deleteLksNodePool](docs/sdks/lks/README.md#deletelksnodepool) - Delete a node pool
* [updateLksNodePool](docs/sdks/lks/README.md#updatelksnodepool) - Update a node pool
* [listLksNodes](docs/sdks/lks/README.md#listlksnodes) - List nodes
* [listLksAvailableVersions](docs/sdks/lks/README.md#listlksavailableversions) - List available Kubernetes versions
* [listLksSites](docs/sdks/lks/README.md#listlkssites) - List sites available for LKS
* [listLksAllocatableServers](docs/sdks/lks/README.md#listlksallocatableservers) - List servers that can join an allocated node pool

### [ManagedDatabases](docs/sdks/manageddatabases/README.md)

* [showManagedDatabaseMetrics](docs/sdks/manageddatabases/README.md#showmanageddatabasemetrics) - Show managed database metrics
* [listManagedDatabases](docs/sdks/manageddatabases/README.md#listmanageddatabases) - List managed databases
* [~~createManagedDatabase~~](docs/sdks/manageddatabases/README.md#createmanageddatabase) - Create a managed database :warning: **Deprecated**
* [showManagedDatabase](docs/sdks/manageddatabases/README.md#showmanageddatabase) - Show a managed database
* [destroyManagedDatabase](docs/sdks/manageddatabases/README.md#destroymanageddatabase) - Destroy a managed database
* [updateManagedDatabase](docs/sdks/manageddatabases/README.md#updatemanageddatabase) - Update a managed database
* [listManagedDatabaseBackups](docs/sdks/manageddatabases/README.md#listmanageddatabasebackups) - List managed database backups

### [MarketplaceApps](docs/sdks/marketplaceapps/README.md)

* [listMarketplaceApps](docs/sdks/marketplaceapps/README.md#listmarketplaceapps) - List marketplace apps
* [getMarketplaceApp](docs/sdks/marketplaceapps/README.md#getmarketplaceapp) - Retrieve a marketplace app

### [ObjectStorage](docs/sdks/objectstorage/README.md)

* [getStorageUsage](docs/sdks/objectstorage/README.md#getstorageusage) - List storage usage
* [getStorageAccessKeys](docs/sdks/objectstorage/README.md#getstorageaccesskeys) - List access keys
* [postStorageAccessKeys](docs/sdks/objectstorage/README.md#poststorageaccesskeys) - Create access key
* [deleteStorageAccessKeysUsername](docs/sdks/objectstorage/README.md#deletestorageaccesskeysusername) - Delete access key
* [getStorageBucketAccessKeys](docs/sdks/objectstorage/README.md#getstoragebucketaccesskeys) - List bucket access keys
* [getStorageBuckets](docs/sdks/objectstorage/README.md#getstoragebuckets) - List buckets
* [postStorageBuckets](docs/sdks/objectstorage/README.md#poststoragebuckets) - Create bucket
* [getStorageBucket](docs/sdks/objectstorage/README.md#getstoragebucket) - Retrieve bucket
* [deleteStorageBuckets](docs/sdks/objectstorage/README.md#deletestoragebuckets) - Delete bucket
* [patchStorageBuckets](docs/sdks/objectstorage/README.md#patchstoragebuckets) - Update bucket
* [getStorageBucketLifecycleRules](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerules) - List lifecycle rules
* [postStorageBucketLifecycleRules](docs/sdks/objectstorage/README.md#poststoragebucketlifecyclerules) - Create lifecycle rule
* [getStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerule) - Retrieve lifecycle rule
* [deleteStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#deletestoragebucketlifecyclerule) - Delete lifecycle rule
* [patchStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#patchstoragebucketlifecyclerule) - Update lifecycle rule
* [getStorageBucketMetrics](docs/sdks/objectstorage/README.md#getstoragebucketmetrics) - Retrieve bucket metrics

### [OperatingSystems](docs/sdks/operatingsystems/README.md)

* [listPlans](docs/sdks/operatingsystems/README.md#listplans) - List operating systems

### [Plans](docs/sdks/plans/README.md)

* [list](docs/sdks/plans/README.md#list) - List plans
* [get](docs/sdks/plans/README.md#get) - Retrieve plan
* [getBandwidth](docs/sdks/plans/README.md#getbandwidth) - List bandwidth plans
* [updateBandwidth](docs/sdks/plans/README.md#updatebandwidth) - Update bandwidth packages
* [listStorage](docs/sdks/plans/README.md#liststorage) - List storage plans
* [getLksPlans](docs/sdks/plans/README.md#getlksplans) - List LKS plans
* [getManagedDatabasePlans](docs/sdks/plans/README.md#getmanageddatabaseplans) - List managed database plans

### [Plans.Vm](docs/sdks/vm/README.md)

* [list](docs/sdks/vm/README.md#list) - List VM plans

### [PrivateNetworks](docs/sdks/privatenetworks/README.md)

* [list](docs/sdks/privatenetworks/README.md#list) - List VLANs
* [create](docs/sdks/privatenetworks/README.md#create) - Create VLAN
* [update](docs/sdks/privatenetworks/README.md#update) - Update VLAN
* [get](docs/sdks/privatenetworks/README.md#get) - Retrieve VLAN
* [listAssignments](docs/sdks/privatenetworks/README.md#listassignments) - List VLAN assignments
* [assign](docs/sdks/privatenetworks/README.md#assign) - Assign VLAN
* [deleteAssignment](docs/sdks/privatenetworks/README.md#deleteassignment) - Delete VLAN assignment

### [Projects](docs/sdks/projects/README.md)

* [list](docs/sdks/projects/README.md#list) - List projects
* [create](docs/sdks/projects/README.md#create) - Create project
* [update](docs/sdks/projects/README.md#update) - Update project
* [delete](docs/sdks/projects/README.md#delete) - Delete project
* [getProject](docs/sdks/projects/README.md#getproject) - Retrieve project

### [~~Projects.SshKeys~~](docs/sdks/projectssshkeys/README.md)

* [~~postProjectSshKey~~](docs/sdks/projectssshkeys/README.md#postprojectsshkey) - Create SSH Key :warning: **Deprecated**

### [PublicNetworks](docs/sdks/publicnetworks/README.md)

* [getPublicNetworks](docs/sdks/publicnetworks/README.md#getpublicnetworks) - List networks
* [createPublicNetwork](docs/sdks/publicnetworks/README.md#createpublicnetwork) - Create a network
* [getPublicNetwork](docs/sdks/publicnetworks/README.md#getpublicnetwork) - Retrieve a network
* [destroyPublicNetwork](docs/sdks/publicnetworks/README.md#destroypublicnetwork) - Delete a network
* [updatePublicNetworkIp](docs/sdks/publicnetworks/README.md#updatepublicnetworkip) - Update a network IP

### [Regions](docs/sdks/regions/README.md)

* [get](docs/sdks/regions/README.md#get) - List regions
* [fetch](docs/sdks/regions/README.md#fetch) - Retrieve region

### [Roles](docs/sdks/roles/README.md)

* [list](docs/sdks/roles/README.md#list) - List roles
* [get](docs/sdks/roles/README.md#get) - Retrieve role

### [SandboxesPreview](docs/sdks/sandboxespreview/README.md)

* [getSandboxes](docs/sdks/sandboxespreview/README.md#getsandboxes) - List sandboxes
* [createSandbox](docs/sdks/sandboxespreview/README.md#createsandbox) - Create sandbox
* [getSandbox](docs/sdks/sandboxespreview/README.md#getsandbox) - Retrieve sandbox
* [destroySandbox](docs/sdks/sandboxespreview/README.md#destroysandbox) - Delete sandbox
* [execSandbox](docs/sdks/sandboxespreview/README.md#execsandbox) - Run a command in a sandbox

### [Servers](docs/sdks/servers/README.md)

* [list](docs/sdks/servers/README.md#list) - List servers
* [create](docs/sdks/servers/README.md#create) - Create server
* [get](docs/sdks/servers/README.md#get) - Retrieve server
* [update](docs/sdks/servers/README.md#update) - Update server
* [delete](docs/sdks/servers/README.md#delete) - Remove server
* [getDeployConfig](docs/sdks/servers/README.md#getdeployconfig) - Retrieve deploy config
* [updateDeployConfig](docs/sdks/servers/README.md#updatedeployconfig) - Update deploy config
* [lock](docs/sdks/servers/README.md#lock) - Lock server
* [unlock](docs/sdks/servers/README.md#unlock) - Unlock server
* [startOutOfBandConnection](docs/sdks/servers/README.md#startoutofbandconnection) - Create out-of-band connection
* [getOutOfBand](docs/sdks/servers/README.md#getoutofband) - List out-of-band connections
* [runAction](docs/sdks/servers/README.md#runaction) - Run power action
* [createIpmiSession](docs/sdks/servers/README.md#createipmisession) - Create IPMI credentials
* [startRescueMode](docs/sdks/servers/README.md#startrescuemode) - Put server in rescue mode
* [exitRescueMode](docs/sdks/servers/README.md#exitrescuemode) - Exits rescue mode
* [scheduleDeletion](docs/sdks/servers/README.md#scheduledeletion) - Schedule server deletion
* [unscheduleDeletion](docs/sdks/servers/README.md#unscheduledeletion) - Unschedule server deletion
* [reinstall](docs/sdks/servers/README.md#reinstall) - Run Server Reinstall

### [SSHKeys](docs/sdks/sshkeys/README.md)

* [~~list~~](docs/sdks/sshkeys/README.md#list) - List SSH Keys :warning: **Deprecated**
* [~~get~~](docs/sdks/sshkeys/README.md#get) - Retrieve Project SSH Key :warning: **Deprecated**
* [~~modifyProjectKey~~](docs/sdks/sshkeys/README.md#modifyprojectkey) - Update Project SSH Key :warning: **Deprecated**
* [~~removeFromProject~~](docs/sdks/sshkeys/README.md#removefromproject) - Delete Project SSH Key :warning: **Deprecated**
* [listAll](docs/sdks/sshkeys/README.md#listall) - List SSH Keys
* [create](docs/sdks/sshkeys/README.md#create) - Create SSH Key
* [retrieve](docs/sdks/sshkeys/README.md#retrieve) - Retrieve SSH Key
* [update](docs/sdks/sshkeys/README.md#update) - Update SSH Key
* [delete](docs/sdks/sshkeys/README.md#delete) - Delete SSH Key

### [Tags](docs/sdks/tags/README.md)

* [list](docs/sdks/tags/README.md#list) - List tags
* [create](docs/sdks/tags/README.md#create) - Create tag
* [update](docs/sdks/tags/README.md#update) - Update tag
* [delete](docs/sdks/tags/README.md#delete) - Delete tag

### [TeamMembers](docs/sdks/teammembers/README.md)

* [postTeamMembers](docs/sdks/teammembers/README.md#postteammembers) - Create member
* [delete](docs/sdks/teammembers/README.md#delete) - Remove a member

### [Teams](docs/sdks/teams/README.md)

* [get](docs/sdks/teams/README.md#get) - Retrieve team
* [create](docs/sdks/teams/README.md#create) - Create team
* [update](docs/sdks/teams/README.md#update) - Update team

#### [Teams.Members](docs/sdks/members/README.md)

* [getTeamMembers](docs/sdks/members/README.md#getteammembers) - List members

### [Traffic](docs/sdks/traffic/README.md)

* [get](docs/sdks/traffic/README.md#get) - Retrieve traffic
* [getQuota](docs/sdks/traffic/README.md#getquota) - Retrieve traffic quota

### [UserData](docs/sdks/userdata/README.md)

* [~~getProjectUsersData~~](docs/sdks/userdata/README.md#getprojectusersdata) - List Project user data :warning: **Deprecated**
* [~~getProjectUserData~~](docs/sdks/userdata/README.md#getprojectuserdata) - Retrieve Project user data :warning: **Deprecated**
* [~~deleteProjectUserData~~](docs/sdks/userdata/README.md#deleteprojectuserdata) - Delete Project user data :warning: **Deprecated**
* [~~create~~](docs/sdks/userdata/README.md#create) - Create Project user data :warning: **Deprecated**
* [~~updateForProject~~](docs/sdks/userdata/README.md#updateforproject) - Update Project user data :warning: **Deprecated**
* [list](docs/sdks/userdata/README.md#list) - List user data
* [createNew](docs/sdks/userdata/README.md#createnew) - Create user data
* [retrieve](docs/sdks/userdata/README.md#retrieve) - Retrieve user data
* [update](docs/sdks/userdata/README.md#update) - Update user data
* [delete](docs/sdks/userdata/README.md#delete) - Delete user data

### [UserProfile](docs/sdks/userprofile/README.md)

* [get](docs/sdks/userprofile/README.md#get) - Retrieve profile
* [update](docs/sdks/userprofile/README.md#update) - Update profile
* [listTeams](docs/sdks/userprofile/README.md#listteams) - List user teams

### [VirtualMachineBackups](docs/sdks/virtualmachinebackups/README.md)

* [listForVirtualMachine](docs/sdks/virtualmachinebackups/README.md#listforvirtualmachine) - List a VM's backups
* [createForVirtualMachine](docs/sdks/virtualmachinebackups/README.md#createforvirtualmachine) - Create VM backup
* [list](docs/sdks/virtualmachinebackups/README.md#list) - List all VM backups
* [create](docs/sdks/virtualmachinebackups/README.md#create) - Create VM backup (top-level)
* [get](docs/sdks/virtualmachinebackups/README.md#get) - Get VM backup
* [delete](docs/sdks/virtualmachinebackups/README.md#delete) - Delete VM backup

### [VirtualMachineRestores](docs/sdks/virtualmachinerestores/README.md)

* [listForVirtualMachineBackup](docs/sdks/virtualmachinerestores/README.md#listforvirtualmachinebackup) - List a backup's restores
* [createForVirtualMachineBackup](docs/sdks/virtualmachinerestores/README.md#createforvirtualmachinebackup) - Create VM restore
* [listForBackup](docs/sdks/virtualmachinerestores/README.md#listforbackup) - List a backup's restores (top-level backup path)
* [list](docs/sdks/virtualmachinerestores/README.md#list) - List all VM restores
* [create](docs/sdks/virtualmachinerestores/README.md#create) - Create VM restore (flat)
* [get](docs/sdks/virtualmachinerestores/README.md#get) - Get VM restore

### [VirtualMachines](docs/sdks/virtualmachines/README.md)

* [create](docs/sdks/virtualmachines/README.md#create) - Create VM
* [list](docs/sdks/virtualmachines/README.md#list) - List VMs
* [get](docs/sdks/virtualmachines/README.md#get) - Retrieve VM
* [delete](docs/sdks/virtualmachines/README.md#delete) - Destroy VM
* [updateVirtualMachine](docs/sdks/virtualmachines/README.md#updatevirtualmachine) - Update VM
* [createVirtualMachineAction](docs/sdks/virtualmachines/README.md#createvirtualmachineaction) - Run VM power action
* [showVirtualMachineMetrics](docs/sdks/virtualmachines/README.md#showvirtualmachinemetrics) - Retrieve VM metrics
* [listVirtualMachineNetworkAttachments](docs/sdks/virtualmachines/README.md#listvirtualmachinenetworkattachments) - List VM network attachments
* [createVirtualMachineNetworkAttachment](docs/sdks/virtualmachines/README.md#createvirtualmachinenetworkattachment) - Attach a network to a VM
* [destroyVirtualMachineNetworkAttachment](docs/sdks/virtualmachines/README.md#destroyvirtualmachinenetworkattachment) - Detach a network from a VM
* [lockVirtualMachine](docs/sdks/virtualmachines/README.md#lockvirtualmachine) - Lock virtual machine
* [unlockVirtualMachine](docs/sdks/virtualmachines/README.md#unlockvirtualmachine) - Unlock virtual machine

### [VirtualNetworks](docs/sdks/virtualnetworks/README.md)

* [delete](docs/sdks/virtualnetworks/README.md#delete) - Delete VLAN

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`apiKeysCreate`](docs/sdks/apikeys/README.md#create) - Create API key
- [`apiKeysDelete`](docs/sdks/apikeys/README.md#delete) - Delete API key
- [`apiKeysList`](docs/sdks/apikeys/README.md#list) - List API keys
- [`apiKeysUpdate`](docs/sdks/apikeys/README.md#update) - Rotate API key
- [`apiKeysUpdateApiKey`](docs/sdks/apikeys/README.md#updateapikey) - Update API key settings
- [`baselinesPreviewCreateBaseline`](docs/sdks/baselinespreview/README.md#createbaseline) - Create baseline
- [`baselinesPreviewDestroyBaseline`](docs/sdks/baselinespreview/README.md#destroybaseline) - Delete baseline
- [`baselinesPreviewGetBaseline`](docs/sdks/baselinespreview/README.md#getbaseline) - Retrieve baseline
- [`baselinesPreviewGetBaselines`](docs/sdks/baselinespreview/README.md#getbaselines) - List baselines
- [`billingListUsage`](docs/sdks/billing/README.md#listusage) - Retrieve billing usage
- [`blockStorageCreateVolume`](docs/sdks/blockstorage/README.md#createvolume) - Create volume
- [`blockStorageDeleteVolume`](docs/sdks/blockstorage/README.md#deletevolume) - Delete volume
- [`blockStorageListVolumes`](docs/sdks/blockstorage/README.md#listvolumes) - List volumes
- [`blockStorageMapVolume`](docs/sdks/blockstorage/README.md#mapvolume) - Map volume
- [`blockStorageRetrieveVolume`](docs/sdks/blockstorage/README.md#retrievevolume) - Retrieve volume
- [`blockStorageUnmapVolume`](docs/sdks/blockstorage/README.md#unmapvolume) - Unmap volume
- [`blockStorageUpdateVolume`](docs/sdks/blockstorage/README.md#updatevolume) - Update volume
- [`clustersCreateProjectClusterNodeGroup`](docs/sdks/clusters/README.md#createprojectclusternodegroup) - Create a cluster node group
- [`clustersDeleteProjectClusterNodeGroup`](docs/sdks/clusters/README.md#deleteprojectclusternodegroup) - Delete a cluster node group
- [`clustersGetProjectClusterNodeGroups`](docs/sdks/clusters/README.md#getprojectclusternodegroups) - List cluster node groups
- [`clustersGetProjectClusterRequirements`](docs/sdks/clusters/README.md#getprojectclusterrequirements) - Get cluster requirements
- [`clustersGetProjectClusterRequirementSignoffs`](docs/sdks/clusters/README.md#getprojectclusterrequirementsignoffs) - List cluster requirement sign-offs
- [`clustersSignProjectClusterRequirements`](docs/sdks/clusters/README.md#signprojectclusterrequirements) - Sign cluster requirements
- [`clustersUpdateProjectClusterNodeGroup`](docs/sdks/clusters/README.md#updateprojectclusternodegroup) - Update a cluster node group
- [`clustersUpdateProjectClusterRequirements`](docs/sdks/clusters/README.md#updateprojectclusterrequirements) - Change cluster requirements
- [`elasticIpsCreateElasticIp`](docs/sdks/elasticips/README.md#createelasticip) - Create an Elastic IP
- [`elasticIpsCreateElasticIpBgpSession`](docs/sdks/elasticips/README.md#createelasticipbgpsession) - Create a BGP session
- [`elasticIpsDeleteElasticIp`](docs/sdks/elasticips/README.md#deleteelasticip) - Release an Elastic IP
- [`elasticIpsDeleteElasticIpBgpSession`](docs/sdks/elasticips/README.md#deleteelasticipbgpsession) - Delete a BGP session
- [`elasticIpsGetElasticIp`](docs/sdks/elasticips/README.md#getelasticip) - Retrieve an Elastic IP
- [`elasticIpsGetElasticIpBgpSession`](docs/sdks/elasticips/README.md#getelasticipbgpsession) - Retrieve a BGP session
- [`elasticIpsListElasticIpBgpSessions`](docs/sdks/elasticips/README.md#listelasticipbgpsessions) - List BGP sessions
- [`elasticIpsListElasticIps`](docs/sdks/elasticips/README.md#listelasticips) - List Elastic IPs
- [`elasticIpsUpdateElasticIp`](docs/sdks/elasticips/README.md#updateelasticip) - Move an Elastic IP
- [`eventsList`](docs/sdks/events/README.md#list) - List events
- [`filesystemStorageAttachFilesystem`](docs/sdks/filesystemstorage/README.md#attachfilesystem) - Attach filesystem to server
- [`filesystemStorageCreateFilesystem`](docs/sdks/filesystemstorage/README.md#createfilesystem) - Create filesystem
- [`filesystemStorageDeleteFilesystem`](docs/sdks/filesystemstorage/README.md#deletefilesystem) - Delete filesystem
- [`filesystemStorageDetachFilesystem`](docs/sdks/filesystemstorage/README.md#detachfilesystem) - Detach filesystem from server
- [`filesystemStorageGetFilesystemAttachment`](docs/sdks/filesystemstorage/README.md#getfilesystemattachment) - Get filesystem attachment
- [`filesystemStorageListFilesystems`](docs/sdks/filesystemstorage/README.md#listfilesystems) - List filesystems
- [`filesystemStorageUpdateFilesystem`](docs/sdks/filesystemstorage/README.md#updatefilesystem) - Update filesystem
- [`firewallsAssignmentsCreate`](docs/sdks/assignments/README.md#create) - Assign server to firewall
- [`firewallsCreate`](docs/sdks/firewalls/README.md#create) - Create firewall
- [`firewallsDelete`](docs/sdks/firewalls/README.md#delete) - Delete firewall
- [`firewallsDeleteAssignment`](docs/sdks/firewalls/README.md#deleteassignment) - Delete assignment
- [`firewallsGet`](docs/sdks/firewalls/README.md#get) - Retrieve firewall
- [`firewallsGetAllFirewallAssignments`](docs/sdks/firewalls/README.md#getallfirewallassignments) - List firewall assignments
- [`firewallsList`](docs/sdks/firewalls/README.md#list) - List firewalls
- [`firewallsListAssignments`](docs/sdks/firewalls/README.md#listassignments) - Firewall assignments
- [`firewallsUpdate`](docs/sdks/firewalls/README.md#update) - Update firewall
- [`inferenceDeleteInferenceApiKey`](docs/sdks/inference/README.md#deleteinferenceapikey) - Revoke an inference API key
- [`inferenceDeleteInferenceEndpoint`](docs/sdks/inference/README.md#deleteinferenceendpoint) - Delete a dedicated inference endpoint
- [`inferenceGetInferenceApiKeys`](docs/sdks/inference/README.md#getinferenceapikeys) - List inference API keys
- [`inferenceGetInferenceEndpoint`](docs/sdks/inference/README.md#getinferenceendpoint) - Retrieve a dedicated inference endpoint
- [`inferenceGetInferenceEndpoints`](docs/sdks/inference/README.md#getinferenceendpoints) - List dedicated inference endpoints
- [`inferenceGetInferenceModels`](docs/sdks/inference/README.md#getinferencemodels) - List available inference models
- [`inferenceGetInferenceUsage`](docs/sdks/inference/README.md#getinferenceusage) - Get inference usage for a project
- [`inferencePatchInferenceEndpoint`](docs/sdks/inference/README.md#patchinferenceendpoint) - Scale a dedicated inference endpoint
- [`inferencePostInferenceApiKey`](docs/sdks/inference/README.md#postinferenceapikey) - Create an inference API key
- [`inferencePostInferenceEndpoint`](docs/sdks/inference/README.md#postinferenceendpoint) - Order a dedicated inference endpoint
- [`ipAddressesGet`](docs/sdks/ipaddresses/README.md#get) - Retrieve an IP
- [`ipAddressesList`](docs/sdks/ipaddresses/README.md#list) - List IPs
- [`lksCreateLKSCluster`](docs/sdks/lks/README.md#createlkscluster) - Create an LKS cluster
- [`lksCreateLKSNodePool`](docs/sdks/lks/README.md#createlksnodepool) - Create a node pool
- [`lksDeleteLKSCluster`](docs/sdks/lks/README.md#deletelkscluster) - Delete an LKS cluster
- [`lksDeleteLKSNodePool`](docs/sdks/lks/README.md#deletelksnodepool) - Delete a node pool
- [`lksGetLKSCluster`](docs/sdks/lks/README.md#getlkscluster) - Get an LKS cluster
- [`lksGetLKSClusterKubeconfig`](docs/sdks/lks/README.md#getlksclusterkubeconfig) - Get the cluster kubeconfig
- [`lksGetLKSNodePool`](docs/sdks/lks/README.md#getlksnodepool) - Get a node pool
- [`lksListLKSAllocatableServers`](docs/sdks/lks/README.md#listlksallocatableservers) - List servers that can join an allocated node pool
- [`lksListLKSAvailableVersions`](docs/sdks/lks/README.md#listlksavailableversions) - List available Kubernetes versions
- [`lksListLKSClusters`](docs/sdks/lks/README.md#listlksclusters) - List LKS clusters
- [`lksListLKSNodePools`](docs/sdks/lks/README.md#listlksnodepools) - List node pools
- [`lksListLKSNodes`](docs/sdks/lks/README.md#listlksnodes) - List nodes
- [`lksListLKSSites`](docs/sdks/lks/README.md#listlkssites) - List sites available for LKS
- [`lksUpdateLKSCluster`](docs/sdks/lks/README.md#updatelkscluster) - Update an LKS cluster
- [`lksUpdateLKSNodePool`](docs/sdks/lks/README.md#updatelksnodepool) - Update a node pool
- [`managedDatabasesDestroyManagedDatabase`](docs/sdks/manageddatabases/README.md#destroymanageddatabase) - Destroy a managed database
- [`managedDatabasesListManagedDatabaseBackups`](docs/sdks/manageddatabases/README.md#listmanageddatabasebackups) - List managed database backups
- [`managedDatabasesListManagedDatabases`](docs/sdks/manageddatabases/README.md#listmanageddatabases) - List managed databases
- [`managedDatabasesShowManagedDatabase`](docs/sdks/manageddatabases/README.md#showmanageddatabase) - Show a managed database
- [`managedDatabasesShowManagedDatabaseMetrics`](docs/sdks/manageddatabases/README.md#showmanageddatabasemetrics) - Show managed database metrics
- [`managedDatabasesUpdateManagedDatabase`](docs/sdks/manageddatabases/README.md#updatemanageddatabase) - Update a managed database
- [`marketplaceAppsGetMarketplaceApp`](docs/sdks/marketplaceapps/README.md#getmarketplaceapp) - Retrieve a marketplace app
- [`marketplaceAppsListMarketplaceApps`](docs/sdks/marketplaceapps/README.md#listmarketplaceapps) - List marketplace apps
- [`objectStorageDeleteStorageAccessKeysUsername`](docs/sdks/objectstorage/README.md#deletestorageaccesskeysusername) - Delete access key
- [`objectStorageDeleteStorageBucketLifecycleRule`](docs/sdks/objectstorage/README.md#deletestoragebucketlifecyclerule) - Delete lifecycle rule
- [`objectStorageDeleteStorageBuckets`](docs/sdks/objectstorage/README.md#deletestoragebuckets) - Delete bucket
- [`objectStorageGetStorageAccessKeys`](docs/sdks/objectstorage/README.md#getstorageaccesskeys) - List access keys
- [`objectStorageGetStorageBucket`](docs/sdks/objectstorage/README.md#getstoragebucket) - Retrieve bucket
- [`objectStorageGetStorageBucketAccessKeys`](docs/sdks/objectstorage/README.md#getstoragebucketaccesskeys) - List bucket access keys
- [`objectStorageGetStorageBucketLifecycleRule`](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerule) - Retrieve lifecycle rule
- [`objectStorageGetStorageBucketLifecycleRules`](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerules) - List lifecycle rules
- [`objectStorageGetStorageBucketMetrics`](docs/sdks/objectstorage/README.md#getstoragebucketmetrics) - Retrieve bucket metrics
- [`objectStorageGetStorageBuckets`](docs/sdks/objectstorage/README.md#getstoragebuckets) - List buckets
- [`objectStorageGetStorageUsage`](docs/sdks/objectstorage/README.md#getstorageusage) - List storage usage
- [`objectStoragePatchStorageBucketLifecycleRule`](docs/sdks/objectstorage/README.md#patchstoragebucketlifecyclerule) - Update lifecycle rule
- [`objectStoragePatchStorageBuckets`](docs/sdks/objectstorage/README.md#patchstoragebuckets) - Update bucket
- [`objectStoragePostStorageAccessKeys`](docs/sdks/objectstorage/README.md#poststorageaccesskeys) - Create access key
- [`objectStoragePostStorageBucketLifecycleRules`](docs/sdks/objectstorage/README.md#poststoragebucketlifecyclerules) - Create lifecycle rule
- [`objectStoragePostStorageBuckets`](docs/sdks/objectstorage/README.md#poststoragebuckets) - Create bucket
- [`operatingSystemsListPlans`](docs/sdks/operatingsystems/README.md#listplans) - List operating systems
- [`plansGet`](docs/sdks/plans/README.md#get) - Retrieve plan
- [`plansGetBandwidth`](docs/sdks/plans/README.md#getbandwidth) - List bandwidth plans
- [`plansGetLksPlans`](docs/sdks/plans/README.md#getlksplans) - List LKS plans
- [`plansGetManagedDatabasePlans`](docs/sdks/plans/README.md#getmanageddatabaseplans) - List managed database plans
- [`plansList`](docs/sdks/plans/README.md#list) - List plans
- [`plansListStorage`](docs/sdks/plans/README.md#liststorage) - List storage plans
- [`plansUpdateBandwidth`](docs/sdks/plans/README.md#updatebandwidth) - Update bandwidth packages
- [`plansVmList`](docs/sdks/vm/README.md#list) - List VM plans
- [`privateNetworksAssign`](docs/sdks/privatenetworks/README.md#assign) - Assign VLAN
- [`privateNetworksCreate`](docs/sdks/privatenetworks/README.md#create) - Create VLAN
- [`privateNetworksDeleteAssignment`](docs/sdks/privatenetworks/README.md#deleteassignment) - Delete VLAN assignment
- [`privateNetworksGet`](docs/sdks/privatenetworks/README.md#get) - Retrieve VLAN
- [`privateNetworksList`](docs/sdks/privatenetworks/README.md#list) - List VLANs
- [`privateNetworksListAssignments`](docs/sdks/privatenetworks/README.md#listassignments) - List VLAN assignments
- [`privateNetworksUpdate`](docs/sdks/privatenetworks/README.md#update) - Update VLAN
- [`projectsCreate`](docs/sdks/projects/README.md#create) - Create project
- [`projectsDelete`](docs/sdks/projects/README.md#delete) - Delete project
- [`projectsGetProject`](docs/sdks/projects/README.md#getproject) - Retrieve project
- [`projectsList`](docs/sdks/projects/README.md#list) - List projects
- [`projectsUpdate`](docs/sdks/projects/README.md#update) - Update project
- [`publicNetworksCreatePublicNetwork`](docs/sdks/publicnetworks/README.md#createpublicnetwork) - Create a network
- [`publicNetworksDestroyPublicNetwork`](docs/sdks/publicnetworks/README.md#destroypublicnetwork) - Delete a network
- [`publicNetworksGetPublicNetwork`](docs/sdks/publicnetworks/README.md#getpublicnetwork) - Retrieve a network
- [`publicNetworksGetPublicNetworks`](docs/sdks/publicnetworks/README.md#getpublicnetworks) - List networks
- [`publicNetworksUpdatePublicNetworkIp`](docs/sdks/publicnetworks/README.md#updatepublicnetworkip) - Update a network IP
- [`regionsFetch`](docs/sdks/regions/README.md#fetch) - Retrieve region
- [`regionsGet`](docs/sdks/regions/README.md#get) - List regions
- [`rolesGet`](docs/sdks/roles/README.md#get) - Retrieve role
- [`rolesList`](docs/sdks/roles/README.md#list) - List roles
- [`sandboxesPreviewCreateSandbox`](docs/sdks/sandboxespreview/README.md#createsandbox) - Create sandbox
- [`sandboxesPreviewDestroySandbox`](docs/sdks/sandboxespreview/README.md#destroysandbox) - Delete sandbox
- [`sandboxesPreviewExecSandbox`](docs/sdks/sandboxespreview/README.md#execsandbox) - Run a command in a sandbox
- [`sandboxesPreviewGetSandbox`](docs/sdks/sandboxespreview/README.md#getsandbox) - Retrieve sandbox
- [`sandboxesPreviewGetSandboxes`](docs/sdks/sandboxespreview/README.md#getsandboxes) - List sandboxes
- [`serversCreate`](docs/sdks/servers/README.md#create) - Create server
- [`serversCreateIpmiSession`](docs/sdks/servers/README.md#createipmisession) - Create IPMI credentials
- [`serversDelete`](docs/sdks/servers/README.md#delete) - Remove server
- [`serversExitRescueMode`](docs/sdks/servers/README.md#exitrescuemode) - Exits rescue mode
- [`serversGet`](docs/sdks/servers/README.md#get) - Retrieve server
- [`serversGetDeployConfig`](docs/sdks/servers/README.md#getdeployconfig) - Retrieve deploy config
- [`serversGetOutOfBand`](docs/sdks/servers/README.md#getoutofband) - List out-of-band connections
- [`serversList`](docs/sdks/servers/README.md#list) - List servers
- [`serversLock`](docs/sdks/servers/README.md#lock) - Lock server
- [`serversReinstall`](docs/sdks/servers/README.md#reinstall) - Run Server Reinstall
- [`serversRunAction`](docs/sdks/servers/README.md#runaction) - Run power action
- [`serversScheduleDeletion`](docs/sdks/servers/README.md#scheduledeletion) - Schedule server deletion
- [`serversStartOutOfBandConnection`](docs/sdks/servers/README.md#startoutofbandconnection) - Create out-of-band connection
- [`serversStartRescueMode`](docs/sdks/servers/README.md#startrescuemode) - Put server in rescue mode
- [`serversUnlock`](docs/sdks/servers/README.md#unlock) - Unlock server
- [`serversUnscheduleDeletion`](docs/sdks/servers/README.md#unscheduledeletion) - Unschedule server deletion
- [`serversUpdate`](docs/sdks/servers/README.md#update) - Update server
- [`serversUpdateDeployConfig`](docs/sdks/servers/README.md#updatedeployconfig) - Update deploy config
- [`sshKeysCreate`](docs/sdks/sshkeys/README.md#create) - Create SSH Key
- [`sshKeysDelete`](docs/sdks/sshkeys/README.md#delete) - Delete SSH Key
- [`sshKeysListAll`](docs/sdks/sshkeys/README.md#listall) - List SSH Keys
- [`sshKeysRetrieve`](docs/sdks/sshkeys/README.md#retrieve) - Retrieve SSH Key
- [`sshKeysUpdate`](docs/sdks/sshkeys/README.md#update) - Update SSH Key
- [`tagsCreate`](docs/sdks/tags/README.md#create) - Create tag
- [`tagsDelete`](docs/sdks/tags/README.md#delete) - Delete tag
- [`tagsList`](docs/sdks/tags/README.md#list) - List tags
- [`tagsUpdate`](docs/sdks/tags/README.md#update) - Update tag
- [`teamMembersDelete`](docs/sdks/teammembers/README.md#delete) - Remove a member
- [`teamMembersPostTeamMembers`](docs/sdks/teammembers/README.md#postteammembers) - Create member
- [`teamsCreate`](docs/sdks/teams/README.md#create) - Create team
- [`teamsGet`](docs/sdks/teams/README.md#get) - Retrieve team
- [`teamsMembersGetTeamMembers`](docs/sdks/members/README.md#getteammembers) - List members
- [`teamsUpdate`](docs/sdks/teams/README.md#update) - Update team
- [`trafficGet`](docs/sdks/traffic/README.md#get) - Retrieve traffic
- [`trafficGetQuota`](docs/sdks/traffic/README.md#getquota) - Retrieve traffic quota
- [`userDataCreateNew`](docs/sdks/userdata/README.md#createnew) - Create user data
- [`userDataDelete`](docs/sdks/userdata/README.md#delete) - Delete user data
- [`userDataList`](docs/sdks/userdata/README.md#list) - List user data
- [`userDataRetrieve`](docs/sdks/userdata/README.md#retrieve) - Retrieve user data
- [`userDataUpdate`](docs/sdks/userdata/README.md#update) - Update user data
- [`userProfileGet`](docs/sdks/userprofile/README.md#get) - Retrieve profile
- [`userProfileListTeams`](docs/sdks/userprofile/README.md#listteams) - List user teams
- [`userProfileUpdate`](docs/sdks/userprofile/README.md#update) - Update profile
- [`virtualMachineBackupsCreate`](docs/sdks/virtualmachinebackups/README.md#create) - Create VM backup (top-level)
- [`virtualMachineBackupsCreateForVirtualMachine`](docs/sdks/virtualmachinebackups/README.md#createforvirtualmachine) - Create VM backup
- [`virtualMachineBackupsDelete`](docs/sdks/virtualmachinebackups/README.md#delete) - Delete VM backup
- [`virtualMachineBackupsGet`](docs/sdks/virtualmachinebackups/README.md#get) - Get VM backup
- [`virtualMachineBackupsList`](docs/sdks/virtualmachinebackups/README.md#list) - List all VM backups
- [`virtualMachineBackupsListForVirtualMachine`](docs/sdks/virtualmachinebackups/README.md#listforvirtualmachine) - List a VM's backups
- [`virtualMachineRestoresCreate`](docs/sdks/virtualmachinerestores/README.md#create) - Create VM restore (flat)
- [`virtualMachineRestoresCreateForVirtualMachineBackup`](docs/sdks/virtualmachinerestores/README.md#createforvirtualmachinebackup) - Create VM restore
- [`virtualMachineRestoresGet`](docs/sdks/virtualmachinerestores/README.md#get) - Get VM restore
- [`virtualMachineRestoresList`](docs/sdks/virtualmachinerestores/README.md#list) - List all VM restores
- [`virtualMachineRestoresListForBackup`](docs/sdks/virtualmachinerestores/README.md#listforbackup) - List a backup's restores (top-level backup path)
- [`virtualMachineRestoresListForVirtualMachineBackup`](docs/sdks/virtualmachinerestores/README.md#listforvirtualmachinebackup) - List a backup's restores
- [`virtualMachinesCreate`](docs/sdks/virtualmachines/README.md#create) - Create VM
- [`virtualMachinesCreateVirtualMachineAction`](docs/sdks/virtualmachines/README.md#createvirtualmachineaction) - Run VM power action
- [`virtualMachinesCreateVirtualMachineNetworkAttachment`](docs/sdks/virtualmachines/README.md#createvirtualmachinenetworkattachment) - Attach a network to a VM
- [`virtualMachinesDelete`](docs/sdks/virtualmachines/README.md#delete) - Destroy VM
- [`virtualMachinesDestroyVirtualMachineNetworkAttachment`](docs/sdks/virtualmachines/README.md#destroyvirtualmachinenetworkattachment) - Detach a network from a VM
- [`virtualMachinesGet`](docs/sdks/virtualmachines/README.md#get) - Retrieve VM
- [`virtualMachinesList`](docs/sdks/virtualmachines/README.md#list) - List VMs
- [`virtualMachinesListVirtualMachineNetworkAttachments`](docs/sdks/virtualmachines/README.md#listvirtualmachinenetworkattachments) - List VM network attachments
- [`virtualMachinesLockVirtualMachine`](docs/sdks/virtualmachines/README.md#lockvirtualmachine) - Lock virtual machine
- [`virtualMachinesShowVirtualMachineMetrics`](docs/sdks/virtualmachines/README.md#showvirtualmachinemetrics) - Retrieve VM metrics
- [`virtualMachinesUnlockVirtualMachine`](docs/sdks/virtualmachines/README.md#unlockvirtualmachine) - Unlock virtual machine
- [`virtualMachinesUpdateVirtualMachine`](docs/sdks/virtualmachines/README.md#updatevirtualmachine) - Update VM
- [`virtualNetworksDelete`](docs/sdks/virtualnetworks/README.md#delete) - Delete VLAN
- ~~[`blockStorageMountVolume`](docs/sdks/blockstorage/README.md#mountvolume)~~ - Mount volume (deprecated) :warning: **Deprecated**
- ~~[`kubernetesClustersCreateKubernetesCluster`](docs/sdks/kubernetesclusters/README.md#createkubernetescluster)~~ - Create a Kubernetes Cluster :warning: **Deprecated**
- ~~[`kubernetesClustersDeleteKubernetesCluster`](docs/sdks/kubernetesclusters/README.md#deletekubernetescluster)~~ - Delete a Kubernetes Cluster :warning: **Deprecated**
- ~~[`kubernetesClustersGetKubernetesCluster`](docs/sdks/kubernetesclusters/README.md#getkubernetescluster)~~ - Get a Kubernetes Cluster :warning: **Deprecated**
- ~~[`kubernetesClustersGetKubernetesClusterKubeconfig`](docs/sdks/kubernetesclusters/README.md#getkubernetesclusterkubeconfig)~~ - Get Kubernetes Cluster Kubeconfig :warning: **Deprecated**
- ~~[`kubernetesClustersListKubernetesAvailableVersions`](docs/sdks/kubernetesclusters/README.md#listkubernetesavailableversions)~~ - List Available Kubernetes Versions :warning: **Deprecated**
- ~~[`kubernetesClustersListKubernetesClusters`](docs/sdks/kubernetesclusters/README.md#listkubernetesclusters)~~ - List Kubernetes Clusters :warning: **Deprecated**
- ~~[`kubernetesClustersUpdateKubernetesCluster`](docs/sdks/kubernetesclusters/README.md#updatekubernetescluster)~~ - Update Kubernetes Cluster :warning: **Deprecated**
- ~~[`managedDatabasesCreateManagedDatabase`](docs/sdks/manageddatabases/README.md#createmanageddatabase)~~ - Create a managed database :warning: **Deprecated**
- ~~[`projectsSshKeysPostProjectSshKey`](docs/sdks/projectssshkeys/README.md#postprojectsshkey)~~ - Create SSH Key :warning: **Deprecated**
- ~~[`sshKeysGet`](docs/sdks/sshkeys/README.md#get)~~ - Retrieve Project SSH Key :warning: **Deprecated**
- ~~[`sshKeysList`](docs/sdks/sshkeys/README.md#list)~~ - List SSH Keys :warning: **Deprecated**
- ~~[`sshKeysModifyProjectKey`](docs/sdks/sshkeys/README.md#modifyprojectkey)~~ - Update Project SSH Key :warning: **Deprecated**
- ~~[`sshKeysRemoveFromProject`](docs/sdks/sshkeys/README.md#removefromproject)~~ - Delete Project SSH Key :warning: **Deprecated**
- ~~[`userDataCreate`](docs/sdks/userdata/README.md#create)~~ - Create Project user data :warning: **Deprecated**
- ~~[`userDataDeleteProjectUserData`](docs/sdks/userdata/README.md#deleteprojectuserdata)~~ - Delete Project user data :warning: **Deprecated**
- ~~[`userDataGetProjectUserData`](docs/sdks/userdata/README.md#getprojectuserdata)~~ - Retrieve Project user data :warning: **Deprecated**
- ~~[`userDataGetProjectUsersData`](docs/sdks/userdata/README.md#getprojectusersdata)~~ - List Project user data :warning: **Deprecated**
- ~~[`userDataUpdateForProject`](docs/sdks/userdata/README.md#updateforproject)~~ - Update Project user data :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you
make your SDK calls as usual, but the returned response object will also be an
async iterable that can be consumed using the [`for await...of`][for-await-of]
syntax.

[for-await-of]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of

Here's an example of one such pagination call:

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.inference.getInferenceEndpoints({
    projectId: "proj_vYAZqG3pqMQ94",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list({
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list();

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`LatitudeshError`](./src/models/errors/latitudesherror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";
import * as errors from "latitudesh-typescript-sdk/models/errors";

const latitudesh = new Latitudesh({
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  try {
    const result = await latitudesh.inference.getInferenceModels({
      projectId: "proj_AoW6vRnwkvLn0",
    });

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.LatitudeshError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ErrorObject) {
        console.log(error.data$.errors); // ErrorT[]
      }
    }
  }
}

run();

```

### Error Classes
**Primary error:**
* [`LatitudeshError`](./src/models/errors/latitudesherror.ts): The base class for HTTP error responses.

<details><summary>Less common errors (7)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`LatitudeshError`](./src/models/errors/latitudesherror.ts)**:
* [`ErrorObject`](./src/models/errors/errorobject.ts): Applicable to 70 of 224 methods.*
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIdx: number` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                    | Variables          | Description |
| --- | ------------------------- | ------------------ | ----------- |
| 0   | `https://api.latitude.sh` | `latitude_api_key` |             |
| 1   | `http://api.latitude.sh`  | `latitude_api_key` |             |

If the selected server has variables, you may override its default values through the additional parameters made available in the SDK constructor:

| Variable           | Parameter                | Default                        | Description |
| ------------------ | ------------------------ | ------------------------------ | ----------- |
| `latitude_api_key` | `latitudeApiKey: string` | `"<insert your api key here>"` |             |

#### Example

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  serverIdx: 0,
  latitudeApiKey: "<insert your api key here>",
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list();

  console.log(result);
}

run();

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const latitudesh = new Latitudesh({
  serverURL: "http://api.latitude.sh",
  bearer: process.env["LATITUDESH_BEARER"] ?? "",
});

async function run() {
  const result = await latitudesh.apiKeys.list();

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";
import { ProxyAgent } from "undici";
import { HTTPClient } from "latitudesh-typescript-sdk/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new Latitudesh({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { Latitudesh } from "latitudesh-typescript-sdk";

const sdk = new Latitudesh({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `LATITUDESH_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->
