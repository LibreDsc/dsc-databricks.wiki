## Contents

1. <a href="#overview">Overview</a>
1. <a href="#iam">IAM Resources</a>
   * <a href="#user">User</a>
   * <a href="#accountuser">AccountUser</a>
   * <a href="#group">Group</a>
   * <a href="#serviceprincipal">ServicePrincipal</a>
1. <a href="#secrets">Secret Resources</a>
   * <a href="#secretscope">SecretScope</a>
   * <a href="#secret">Secret</a>
   * <a href="#secretacl">SecretAcl</a>
1. <a href="#compute">Compute Resources</a>
   * <a href="#cluster">Cluster</a>
   * <a href="#clusterpolicy">ClusterPolicy</a>
   * <a href="#sqlwarehouse">SqlWarehouse</a>
   * <a href="#sqlwarehousepermission">SqlWarehousePermission</a>
1. <a href="#unitycatalog">Unity Catalog Resources</a>
   * <a href="#catalog">Catalog</a>
1. <a href="#workspace">Workspace Resources</a>
   * <a href="#repo">Repo</a>
   * <a href="#workspaceconf">WorkspaceConf</a>
   * <a href="#workspacesetting">WorkspaceSetting</a>

<a name="overview" />

## Overview

Each resource follows the same pattern: you provide a JSON object with the
properties you want to manage, and `dsc-databricks` translates that into
Databricks REST API calls.

**Common conventions:**

- Every resource state includes an `_exist` boolean that indicates whether the
  resource currently exists in the workspace.
- Properties with `omitempty` in the schema are optional &mdash; omit them and
  the current value is preserved on update.
- Resources can be looked up by ID or by name. When both are provided, ID takes
  precedence.

---

<a name="iam" />

## IAM Resources

<a name="user" />

### LibreDsc.Databricks/User

Manage Databricks **workspace-level** users via the SCIM v2 API.

**Properties:**

| Property       | Type   | Required | Description                                     |
|----------------|--------|----------|-------------------------------------------------|
| `user_name`    | string | Yes      | Email address of the user                       |
| `display_name` | string | No       | Display name                                    |
| `active`       | bool   | No       | Whether the user is active                      |
| `id`           | string | No       | Databricks user ID (read-only, used for lookup) |
| `emails`       | array  | No       | List of email objects                           |
| `entitlements` | array  | No       | List of entitlement objects                     |
| `roles`        | array  | No       | List of role objects                            |

**Entitlements** are objects with a `value` field. Valid values:
`workspace-consume`, `workspace-access`, `databricks-sql-access`,
`allow-cluster-create`, `allow-instance-pool-create`.

**Get** a user by name:

```bash
dsc-databricks get -r LibreDsc.Databricks/User \
  -i '{"user_name": "alice@example.com"}'
```

**Create** a user with entitlements:

```bash
dsc-databricks set -r LibreDsc.Databricks/User \
  -i '{
    "user_name": "alice@example.com",
    "display_name": "Alice",
    "active": true,
    "entitlements": [
      {"value": "workspace-access"},
      {"value": "databricks-sql-access"}
    ]
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Workspace user Alice
  type: LibreDsc.Databricks/User
  properties:
    user_name: alice@example.com
    display_name: Alice
    active: true
    entitlements:
    - value: workspace-access
    - value: databricks-sql-access
```

**Delete** a user:

```bash
dsc-databricks delete -r LibreDsc.Databricks/User \
  -i '{"user_name": "alice@example.com"}'
```

**Export** all workspace users:

```bash
dsc-databricks export -r LibreDsc.Databricks/User
```

> **Note:** Updates use SCIM PUT, which replaces the entire user
> representation. Properties you omit may be cleared. Always include the full
> desired state.

---

<a name="accountuser" />

### LibreDsc.Databricks/AccountUser

Manage Databricks **account-level** users. This resource uses the account API
and requires [account-level authentication][auth-account].

**Properties:**

| Property       | Type   | Required | Description                    |
|----------------|--------|----------|--------------------------------|
| `user_name`    | string | Yes      | Email address of the user      |
| `display_name` | string | No       | Display name                   |
| `active`       | bool   | No       | Whether the user is active     |
| `id`           | string | No       | Databricks user ID (read-only) |
| `emails`       | array  | No       | List of email objects          |
| `roles`        | array  | No       | List of role objects           |

> Unlike workspace `User`, `AccountUser` does not have an `entitlements` field.

**Get** an account user:

```bash
dsc-databricks get -r LibreDsc.Databricks/AccountUser \
  -i '{"user_name": "bob@example.com"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Account user Bob
  type: LibreDsc.Databricks/AccountUser
  properties:
    user_name: bob@example.com
    display_name: Bob
    active: true
```

See [[Authentication]] for account-level credential setup.

---

<a name="group" />

### LibreDsc.Databricks/Group

Manage Databricks groups and their memberships via the SCIM v2 API.

**Properties:**

| Property       | Type   | Required | Description                                      |
|----------------|--------|----------|--------------------------------------------------|
| `display_name` | string | Yes      | Name of the group                                |
| `id`           | string | No       | Databricks group ID (read-only)                  |
| `external_id`  | string | No       | External identity provider ID                    |
| `members`      | array  | No       | List of member objects (`value` = user/group ID) |
| `entitlements` | array  | No       | List of entitlement objects                      |
| `roles`        | array  | No       | List of role objects                             |

**Create** a group with members:

```bash
dsc-databricks set -r LibreDsc.Databricks/Group \
  -i '{
    "display_name": "data-engineers",
    "members": [
      {"value": "12345"},
      {"value": "67890"}
    ],
    "entitlements": [
      {"value": "workspace-access"}
    ]
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Data Engineers group
  type: LibreDsc.Databricks/Group
  properties:
    display_name: data-engineers
    members:
    - value: "12345"
    - value: "67890"
    entitlements:
    - value: workspace-access
```

**Export** all groups:

```bash
dsc-databricks export -r LibreDsc.Databricks/Group
```

> **Note:** Member `value` fields are Databricks user or group IDs. Use
> `export` on the `User` resource to discover IDs.

---

<a name="serviceprincipal" />

### LibreDsc.Databricks/ServicePrincipal

Manage Databricks service principals.

**Properties:**

| Property         | Type   | Required | Description                             |
|------------------|--------|----------|-----------------------------------------|
| `display_name`   | string | Yes      | Display name for the service principal  |
| `application_id` | string | No       | Application (client) ID                 |
| `external_id`    | string | No       | External identity provider ID           |
| `id`             | string | No       | Databricks ID (read-only)               |
| `active`         | bool   | No       | Whether the service principal is active |
| `entitlements`   | array  | No       | List of entitlement objects             |
| `roles`          | array  | No       | List of role objects                    |

**Create** a service principal:

```bash
dsc-databricks set -r LibreDsc.Databricks/ServicePrincipal \
  -i '{
    "display_name": "ci-deploy-bot",
    "application_id": "00000000-0000-0000-0000-000000000001",
    "active": true
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: CI deploy service principal
  type: LibreDsc.Databricks/ServicePrincipal
  properties:
    display_name: ci-deploy-bot
    application_id: 00000000-0000-0000-0000-000000000001
    active: true
    entitlements:
    - value: workspace-access
```

---

<a name="secrets" />

## Secret Resources

<a name="secretscope" />

### LibreDsc.Databricks/SecretScope

Manage Databricks secret scopes. Secret scopes are containers for secrets.

**Properties:**

| Property       | Type   | Required | Description                             |
|----------------|--------|----------|-----------------------------------------|
| `scope`        | string | Yes      | Name of the secret scope                |
| `backend_type` | string | No       | Backend type (read-only after creation) |

**Create** a scope:

```bash
dsc-databricks set -r LibreDsc.Databricks/SecretScope \
  -i '{"scope": "my-secrets"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Application secrets scope
  type: LibreDsc.Databricks/SecretScope
  properties:
    scope: app-secrets
```

> **Important:** Secret scopes are **immutable**. Once created, they cannot be
> updated &mdash; only deleted and recreated. The `set` command is a no-op if
> the scope already exists.

**Export** all scopes:

```bash
dsc-databricks export -r LibreDsc.Databricks/SecretScope
```

---

<a name="secret" />

### LibreDsc.Databricks/Secret

Manage individual secrets within a scope.

**Properties:**

| Property       | Type   | Required    | Description                                  |
|----------------|--------|-------------|----------------------------------------------|
| `scope`        | string | Yes         | Secret scope name                            |
| `key`          | string | Yes         | Secret key name                              |
| `string_value` | string | Conditional | String value (provide this or `bytes_value`) |
| `bytes_value`  | string | Conditional | Base64-encoded bytes value                   |

**Create** a secret:

```bash
dsc-databricks set -r LibreDsc.Databricks/Secret \
  -i '{"scope": "app-secrets", "key": "db-password", "string_value": "s3cret!"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Database password
  type: LibreDsc.Databricks/Secret
  properties:
    scope: app-secrets
    key: db-password
    string_value: s3cret!
```

> **Important:** The Databricks API never returns secret values. The `get` and
> `test` commands can only confirm whether a secret **exists** &mdash; they
> cannot compare values. The `test` command is omitted from the manifest for
> this reason.

**Check** if a secret exists:

```bash
dsc-databricks get -r LibreDsc.Databricks/Secret \
  -i '{"scope": "app-secrets", "key": "db-password"}'
```

Returns `_exist: true` or `_exist: false`. The value is never included.

---

<a name="secretacl" />

### LibreDsc.Databricks/SecretAcl

Manage access control lists on secret scopes.

**Properties:**

| Property     | Type   | Required      | Description                                    |
|--------------|--------|---------------|------------------------------------------------|
| `scope`      | string | Yes           | Secret scope name                              |
| `principal`  | string | Yes           | User or group name                             |
| `permission` | string | Yes (for set) | Permission level: `READ`, `WRITE`, or `MANAGE` |

**Grant** access:

```bash
dsc-databricks set -r LibreDsc.Databricks/SecretAcl \
  -i '{"scope": "app-secrets", "principal": "data-engineers", "permission": "READ"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Grant read access to data engineers
  type: LibreDsc.Databricks/SecretAcl
  properties:
    scope: app-secrets
    principal: data-engineers
    permission: READ
```

**Export** all ACLs across all scopes:

```bash
dsc-databricks export -r LibreDsc.Databricks/SecretAcl
```

---

<a name="compute" />

## Compute Resources

<a name="cluster" />

### LibreDsc.Databricks/Cluster

Manage Databricks compute clusters.

**Properties:**

| Property                  | Type   | Required         | Description                         |
|---------------------------|--------|------------------|-------------------------------------|
| `cluster_name`            | string | Yes (for create) | Cluster name                        |
| `cluster_id`              | string | No               | Cluster ID (for lookup)             |
| `spark_version`           | string | Yes (for create) | Spark runtime version               |
| `node_type_id`            | string | No               | Worker node type                    |
| `driver_node_type_id`     | string | No               | Driver node type                    |
| `num_workers`             | int    | No               | Fixed number of workers             |
| `autoscale_min_workers`   | int    | No               | Autoscale minimum                   |
| `autoscale_max_workers`   | int    | No               | Autoscale maximum                   |
| `autotermination_minutes` | int    | No               | Auto-termination timeout            |
| `enable_elastic_disk`     | bool   | No               | Enable elastic disk                 |
| `spark_conf`              | map    | No               | Spark configuration key-value pairs |
| `custom_tags`             | map    | No               | Custom tags key-value pairs         |
| `data_security_mode`      | string | No               | Data security mode                  |
| `single_user_name`        | string | No               | Single-user access mode user        |
| `policy_id`               | string | No               | Cluster policy ID                   |
| `instance_pool_id`        | string | No               | Instance pool ID for workers        |
| `driver_instance_pool_id` | string | No               | Instance pool ID for driver         |
| `runtime_engine`          | string | No               | Runtime engine (e.g., `PHOTON`)     |

**Read-only state properties:** `state`, `state_message`.

**Create** a cluster with autoscaling:

```bash
dsc-databricks set -r LibreDsc.Databricks/Cluster \
  -i '{
    "cluster_name": "analytics-cluster",
    "spark_version": "15.4.x-scala2.12",
    "node_type_id": "Standard_D4s_v3",
    "autoscale_min_workers": 1,
    "autoscale_max_workers": 8,
    "autotermination_minutes": 30,
    "spark_conf": {
      "spark.speculation": "true"
    },
    "custom_tags": {
      "Environment": "Production"
    }
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Analytics cluster
  type: LibreDsc.Databricks/Cluster
  properties:
    cluster_name: analytics-cluster
    spark_version: 15.4.x-scala2.12
    node_type_id: Standard_D4s_v3
    autoscale_min_workers: 1
    autoscale_max_workers: 8
    autotermination_minutes: 30
    spark_conf:
      spark.speculation: "true"
    custom_tags:
      Environment: Production
```

**Create** a single-node cluster:

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Single node cluster
  type: LibreDsc.Databricks/Cluster
  properties:
    cluster_name: dev-single-node
    spark_version: 15.4.x-scala2.12
    node_type_id: Standard_D4s_v3
    num_workers: 0
    autotermination_minutes: 60
    data_security_mode: SINGLE_USER
    single_user_name: alice@example.com
```

> **Behavior notes:**
> * Editing a **running** cluster triggers a restart and waits for it to come
>   back. Editing a **terminated** cluster applies the configuration on next
>   start.
> * Delete **terminates** the cluster first, then permanently deletes it.
> * `num_workers` and autoscale are mutually exclusive. Use `num_workers: 0`
>   for single-node clusters.

---

<a name="clusterpolicy" />

### LibreDsc.Databricks/ClusterPolicy

Manage cluster policies that constrain cluster creation.

**Properties:**

| Property                             | Type   | Required | Description            |
|--------------------------------------|--------|----------|------------------------|
| `name`                               | string | Yes      | Policy name            |
| `policy_id`                          | string | No       | Policy ID (for lookup) |
| `definition`                         | string | No       | JSON policy definition |
| `description`                        | string | No       | Policy description     |
| `max_clusters_per_user`              | int    | No       | Max clusters per user  |
| `policy_family_id`                   | string | No       | Policy family ID       |
| `policy_family_definition_overrides` | string | No       | Family overrides JSON  |

**Create** a policy:

```bash
dsc-databricks set -r LibreDsc.Databricks/ClusterPolicy \
  -i '{
    "name": "data-engineering-policy",
    "description": "Standard policy for data engineering teams",
    "definition": "{\"spark_version\":{\"type\":\"fixed\",\"value\":\"15.4.x-scala2.12\"},\"autotermination_minutes\":{\"type\":\"range\",\"maxValue\":120,\"defaultValue\":30}}"
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Data engineering cluster policy
  type: LibreDsc.Databricks/ClusterPolicy
  properties:
    name: data-engineering-policy
    description: Standard policy for data engineering teams
    definition: |
      {
        "spark_version": {
          "type": "fixed",
          "value": "15.4.x-scala2.12"
        },
        "autotermination_minutes": {
          "type": "range",
          "maxValue": 120,
          "defaultValue": 30
        }
      }
```

> **Note:** Export skips built-in default policies.

---

<a name="sqlwarehouse" />

### LibreDsc.Databricks/SqlWarehouse

Manage Databricks SQL warehouses.

**Properties:**

| Property                    | Type   | Required         | Description                                                                                            |
|-----------------------------|--------|------------------|--------------------------------------------------------------------------------------------------------|
| `name`                      | string | Yes (for create) | Warehouse name                                                                                         |
| `id`                        | string | No               | Warehouse ID (for lookup)                                                                              |
| `cluster_size`              | string | Yes (for create) | Size: `2X-Small`, `X-Small`, `Small`, `Medium`, `Large`, `X-Large`, `2X-Large`, `3X-Large`, `4X-Large` |
| `auto_stop_mins`            | int    | No               | Auto-stop minutes (0 = disabled)                                                                       |
| `min_num_clusters`          | int    | No               | Minimum clusters                                                                                       |
| `max_num_clusters`          | int    | No               | Maximum clusters                                                                                       |
| `enable_photon`             | bool   | No               | Enable Photon acceleration                                                                             |
| `enable_serverless_compute` | bool   | No               | Enable serverless                                                                                      |
| `spot_instance_policy`      | string | No               | Spot instance policy                                                                                   |
| `warehouse_type`            | string | No               | Warehouse type                                                                                         |
| `channel`                   | string | No               | Release channel                                                                                        |

**Read-only state properties:** `state`, `num_clusters`.

**Create** a SQL warehouse:

```bash
dsc-databricks set -r LibreDsc.Databricks/SqlWarehouse \
  -i '{
    "name": "analytics-warehouse",
    "cluster_size": "Small",
    "auto_stop_mins": 15,
    "max_num_clusters": 1,
    "enable_photon": true
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Analytics SQL warehouse
  type: LibreDsc.Databricks/SqlWarehouse
  properties:
    name: analytics-warehouse
    cluster_size: Small
    auto_stop_mins: 15
    max_num_clusters: 1
    enable_photon: true
```

> **Behavior notes:**
> * Editing a running warehouse triggers a restart.
> * Delete gracefully stops the warehouse before deleting it.
> * Setting `auto_stop_mins: 0` explicitly disables auto-stop.

---

<a name="sqlwarehousepermission" />

### LibreDsc.Databricks/SqlWarehousePermission

Manage permissions on Databricks SQL warehouses. Each resource instance
represents a single principal's direct permission on a warehouse.

**Properties:**

| Property                 | Type   | Required      | Description                                                              |
|--------------------------|--------|---------------|--------------------------------------------------------------------------|
| `warehouse_id`           | string | Conditional   | Warehouse ID (provide this or `warehouse_name`)                          |
| `warehouse_name`         | string | Conditional   | Warehouse name (resolved to ID automatically)                            |
| `user_name`              | string | Conditional   | User to grant permission to (provide one principal)                      |
| `group_name`             | string | Conditional   | Group to grant permission to                                             |
| `service_principal_name` | string | Conditional   | Service principal to grant permission to                                 |
| `permission_level`       | string | Yes (for set) | `CAN_MANAGE`, `CAN_MONITOR`, `CAN_USE`, `CAN_VIEW`, or `IS_OWNER`       |

You must provide either `warehouse_id` or `warehouse_name`, and exactly one of
`user_name`, `group_name`, or `service_principal_name`.

**Grant** a group CAN_USE on a warehouse:

```bash
dsc-databricks set -r LibreDsc.Databricks/SqlWarehousePermission \
  -i '{
    "warehouse_name": "analytics-warehouse",
    "group_name": "data-analysts",
    "permission_level": "CAN_USE"
  }'
```

**Get** the current permission for a user:

```bash
dsc-databricks get -r LibreDsc.Databricks/SqlWarehousePermission \
  -i '{"warehouse_id": "abc123", "user_name": "alice@example.com"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Grant analysts warehouse access
  type: LibreDsc.Databricks/SqlWarehousePermission
  properties:
    warehouse_name: analytics-warehouse
    group_name: data-analysts
    permission_level: CAN_USE
```

With a dependency on the warehouse:

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: analytics_warehouse
  type: LibreDsc.Databricks/SqlWarehouse
  properties:
    name: analytics-warehouse
    cluster_size: Small
    auto_stop_mins: 15

- name: analysts_permission
  type: LibreDsc.Databricks/SqlWarehousePermission
  properties:
    warehouse_name: analytics-warehouse
    group_name: data-analysts
    permission_level: CAN_USE
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SqlWarehouse', 'analytics_warehouse')]"
```

**Export** all direct permissions across all warehouses:

```bash
dsc-databricks export -r LibreDsc.Databricks/SqlWarehousePermission
```

> **Behavior notes:**
> * **Set** uses PATCH (`UpdatePermissions`) to add or update a single
>   principal's permission without affecting other entries.
> * **Delete** reads the current ACL, removes the target principal, and
>   replaces the entire ACL via PUT (`SetPermissions`).
> * Only **direct** (non-inherited) permissions are returned. Inherited
>   permissions from the root object are not included.

---

<a name="unitycatalog" />

## Unity Catalog Resources

<a name="catalog" />

### LibreDsc.Databricks/Catalog

Manage Unity Catalog catalogs.

**Properties:**

| Property                         | Type   | Required | Description                        |
|----------------------------------|--------|----------|------------------------------------|
| `name`                           | string | Yes      | Catalog name                       |
| `comment`                        | string | No       | Description                        |
| `owner`                          | string | No       | Owner                              |
| `isolation_mode`                 | string | No       | `ISOLATED` or `OPEN`               |
| `storage_root`                   | string | No       | Storage root location              |
| `connection_name`                | string | No       | Connection name (foreign catalogs) |
| `provider_name`                  | string | No       | Provider name (shared catalogs)    |
| `share_name`                     | string | No       | Share name (shared catalogs)       |
| `enable_predictive_optimization` | string | No       | `DISABLE`, `ENABLE`, or `INHERIT`  |
| `properties`                     | map    | No       | Custom properties                  |
| `options`                        | map    | No       | Options                            |

**Read-only state properties:** `storage_location`, `catalog_type`,
`metastore_id`.

**Create** a catalog:

```bash
dsc-databricks set -r LibreDsc.Databricks/Catalog \
  -i '{
    "name": "analytics",
    "comment": "Production analytics catalog",
    "isolation_mode": "OPEN"
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Analytics catalog
  type: LibreDsc.Databricks/Catalog
  properties:
    name: analytics
    comment: Production analytics catalog
    owner: data-platform-team
    isolation_mode: OPEN
    enable_predictive_optimization: ENABLE
```

> **Note:** Delete uses `force: true`, which deletes the catalog and all its
> contents (schemas, tables, etc.).

---

<a name="workspace" />

## Workspace Resources

<a name="repo" />

### LibreDsc.Databricks/Repo

Manage Databricks Git folders (repos).

**Properties:**

| Property   | Type   | Required         | Description                                                                                                                                                  |
|------------|--------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `path`     | string | Yes              | Workspace path for the repo                                                                                                                                  |
| `url`      | string | Yes (for create) | Git repository URL                                                                                                                                           |
| `provider` | string | Yes (for create) | Git provider: `gitHub`, `gitHubEnterprise`, `bitbucketCloud`, `bitbucketServer`, `azureDevOpsServices`, `gitLab`, `gitLabEnterpriseEdition`, `awsCodeCommit` |
| `branch`   | string | No               | Branch to check out                                                                                                                                          |

**Read-only state properties:** `id`, `head_commit_id`.

**Create** a repo linked to GitHub:

```bash
dsc-databricks set -r LibreDsc.Databricks/Repo \
  -i '{
    "path": "/Repos/production/my-project",
    "url": "https://github.com/myorg/my-project.git",
    "provider": "gitHub",
    "branch": "main"
  }'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Production repo
  type: LibreDsc.Databricks/Repo
  properties:
    path: /Repos/production/my-project
    url: https://github.com/myorg/my-project.git
    provider: gitHub
    branch: main
```

> **Note:** On create, if the desired branch differs from the default branch,
> a follow-up update switches to it.

---

<a name="workspaceconf" />

### LibreDsc.Databricks/WorkspaceConf

Manage workspace configuration keys (advanced settings).

**Properties:**

| Property | Type   | Required      | Description            |
|----------|--------|---------------|------------------------|
| `key`    | string | Yes           | Configuration key name |
| `value`  | string | Yes (for set) | Configuration value    |

**Known keys:**

| Key                                       | Description                            |
|-------------------------------------------|----------------------------------------|
| `enableTokensConfig`                      | Enable personal access tokens          |
| `maxTokenLifetimeDays`                    | Maximum token lifetime in days         |
| `enableIpAccessLists`                     | Enable IP access lists                 |
| `enableDeprecatedClusterNamedInitScripts` | Enable deprecated cluster init scripts |
| `enableDeprecatedGlobalInitScripts`       | Enable deprecated global init scripts  |
| `enableDbfsFileBrowser`                   | Enable DBFS file browser               |
| `enableWebTerminal`                       | Enable web terminal                    |
| `enableWorkspaceFilesystem`               | Enable workspace filesystem            |

**Set** a configuration:

```bash
dsc-databricks set -r LibreDsc.Databricks/WorkspaceConf \
  -i '{"key": "maxTokenLifetimeDays", "value": "90"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Limit token lifetime
  type: LibreDsc.Databricks/WorkspaceConf
  properties:
    key: maxTokenLifetimeDays
    value: "90"
```

> **Important:** Workspace configuration keys cannot be deleted. The `delete`
> command is a no-op.

---

<a name="workspacesetting" />

### LibreDsc.Databricks/WorkspaceSetting

Manage workspace-level settings via the Databricks Settings API.

**Properties:**

| Property       | Type   | Required      | Description        |
|----------------|--------|---------------|--------------------|
| `setting_name` | string | Yes           | Setting identifier |
| `value`        | string | Yes (for set) | Setting value      |

**Read-only state properties:** `etag` (used for optimistic concurrency).

**Supported settings:**

| Setting Name                             | Value Type | Description                                     |
|------------------------------------------|------------|-------------------------------------------------|
| `default_namespace`                      | string     | Default catalog/schema namespace                |
| `default_warehouse_id`                   | string     | Default SQL warehouse ID                        |
| `restrict_workspace_admins`              | enum       | `RESTRICT_TOKENS_AND_JOB_RUN_AS` or `ALLOW_ALL` |
| `enhanced_security_monitoring`           | bool       | Enable enhanced security monitoring             |
| `compliance_security_profile`            | bool       | Enable compliance security profile              |
| `automatic_cluster_update`               | bool       | Enable automatic cluster updates                |
| `dashboard_email_subscriptions`          | bool       | Enable dashboard email subscriptions            |
| `disable_legacy_access`                  | bool       | Disable legacy access                           |
| `disable_legacy_dbfs`                    | bool       | Disable legacy DBFS                             |
| `llm_proxy_partner_powered`              | bool       | Enable LLM proxy partner powered                |
| `sql_results_download`                   | bool       | Enable SQL results download                     |
| `aibi_dashboard_embedding_access_policy` | enum       | Dashboard embedding access policy               |
| `enable_export_notebook`                 | bool       | Enable notebook export                          |
| `enable_notebook_table_clipboard`        | bool       | Enable notebook clipboard                       |
| `enable_results_downloading`             | bool       | Enable results downloading                      |

**Set** a workspace setting:

```bash
dsc-databricks set -r LibreDsc.Databricks/WorkspaceSetting \
  -i '{"setting_name": "restrict_workspace_admins", "value": "RESTRICT_TOKENS_AND_JOB_RUN_AS"}'
```

**DSC configuration:**

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Restrict workspace admins
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: restrict_workspace_admins
    value: RESTRICT_TOKENS_AND_JOB_RUN_AS

- name: Enable security monitoring
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: enhanced_security_monitoring
    value: "true"
```

> **Important:** Workspace settings cannot be deleted. The `delete` command is
> a no-op. Settings are updated with optimistic concurrency using the etag.

**Export** all settings (silently skips settings where you lack permissions):

```bash
dsc-databricks export -r LibreDsc.Databricks/WorkspaceSetting
```

<!-- Link references -->
[auth-account]: https://github.com/LibreDsc/dsc-databricks/wiki/Authentication#account-level
