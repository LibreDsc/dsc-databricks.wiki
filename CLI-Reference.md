## Contents

1. <a href="#overview">Overview</a>
1. <a href="#get">get</a>
1. <a href="#set">set</a>
1. <a href="#test">test</a>
1. <a href="#delete">delete</a>
1. <a href="#export">export</a>
1. <a href="#schema">schema</a>
1. <a href="#manifest">manifest</a>
1. <a href="#dsc-engine">Using With the DSC Engine</a>

<a name="overview" />

## Overview

`dsc-databricks` is a standalone executable. You can call it directly to manage
individual resources, or let the Microsoft DSC's engine call it automatically 
when processing configuration documents.

All commands accept input via the `--input` / `-i` flag (inline JSON) or
through **stdin** (piped JSON). Resource type is specified with `--resource` /
`-r`.

```bash
dsc-databricks <command> --resource <type> --input '<json>'
```

Or via stdin:

```bash
echo '{"user_name": "alice@example.com"}' | dsc-databricks get -r LibreDsc.Databricks/User
```

<a name="get" />

## get

Retrieve the current state of a resource instance.

```bash
dsc-databricks get --resource LibreDsc.Databricks/User \
  --input '{"user_name": "alice@example.com"}'
```

**Output:** JSON object with the `actualState` of the resource. If the resource
does not exist, `_exist` is `false`.

```json
{
  "actualState": {
    "id": "12345",
    "user_name": "alice@example.com",
    "display_name": "Alice",
    "active": true,
    "_exist": true
  }
}
```

<a name="set" />

## set

Create or update a resource to match the desired state.

```bash
dsc-databricks set --resource LibreDsc.Databricks/User \
  --input '{"user_name": "alice@example.com", "display_name": "Alice Cooper"}'
```

**Output:** JSON object with `beforeState`, `afterState`, and
`changedProperties`.

```json
{
  "beforeState": {
    "display_name": "Alice",
    "...": "..."
  },
  "afterState": {
    "display_name": "Alice Cooper",
    "...": "..."
  },
  "changedProperties": ["display_name"]
}
```

If the resource does not exist, `set` creates it. If it already exists and
matches the desired state, no changes are made.

<a name="test" />

## test

Compare desired state against actual state and report differences.

```bash
dsc-databricks test --resource LibreDsc.Databricks/User \
  --input '{"user_name": "alice@example.com", "display_name": "Alice Cooper"}'
```

**Output:** JSON object with `desiredState`, `actualState`, `inDesiredState`
(boolean), and `differingProperties` (list of property names that differ).

```json
{
  "desiredState": {
    "user_name": "alice@example.com",
    "display_name": "Alice Cooper"
  },
  "actualState": {
    "user_name": "alice@example.com",
    "display_name": "Alice"
  },
  "inDesiredState": false,
  "differingProperties": ["display_name"]
}
```

<a name="delete" />

## delete

Remove a resource instance.

```bash
dsc-databricks delete --resource LibreDsc.Databricks/User \
  --input '{"user_name": "alice@example.com"}'
```

The command exits with code `0` on success, including when the resource did not
exist. Some resources (like `WorkspaceConf` and `WorkspaceSetting`) cannot be
deleted &mdash; delete is a no-op for those.

<a name="export" />

## export

Export all instances of a resource type.

```bash
dsc-databricks export --resource LibreDsc.Databricks/User
```

**Output:** A JSON array of all user instances in the workspace. This is useful
for discovering existing configuration or bootstrapping new configuration
documents.

The `export` command does **not** require `--input`.

<a name="schema" />

## schema

Return the JSON schema for a resource type.

```bash
dsc-databricks schema --resource LibreDsc.Databricks/User
```

**Output:** A JSON Schema document describing all properties, their types, and
valid values. Useful for validation and editor autocomplete.

<a name="manifest" />

## manifest

Return the DSC manifest(s) that describe the resources provided by this
executable.

```bash
# All resources
dsc-databricks manifest

# Single resource
dsc-databricks manifest --resource LibreDsc.Databricks/User
```

The DSC engine uses the manifest to discover which resources are available and
how to invoke them. You typically do not need to call this directly.

<a name="dsc-engine" />

## Using With the DSC Engine

When you run `dsc config set --file databricks.dsc.config.yaml`, the DSC engine
reads the manifest, identifies that `LibreDsc.Databricks/*` resources are
handled by the `dsc-databricks` executable, and calls it automatically.

Below is a complete example that provisions a SQL warehouse, grants a group
permission to use it, and stores a connection secret &mdash; all with proper
dependency ordering:

```yaml
# databricks.dsc.config.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: app_secret_scope
    type: LibreDsc.Databricks/SecretScope
    properties:
      scope: app-config

  - name: db_password
    type: LibreDsc.Databricks/Secret
    properties:
      scope: app-config
      key: db-password
      string_value: s3cret!
    dependsOn:
      - "[resourceId('LibreDsc.Databricks/SecretScope', 'app_secret_scope')]"

  - name: analytics_warehouse
    type: LibreDsc.Databricks/SqlWarehouse
    properties:
      name: analytics-warehouse
      cluster_size: 2X-Small
      auto_stop_mins: 10
      min_num_clusters: 1
      max_num_clusters: 1

  - name: warehouse_users_permission
    type: LibreDsc.Databricks/SqlWarehousePermission
    properties:
      warehouse_name: analytics-warehouse
      group_name: users
      permission_level: CAN_USE
    dependsOn:
      - "[resourceId('LibreDsc.Databricks/SqlWarehouse', 'analytics_warehouse')]"

  - name: secret_acl_analysts
    type: LibreDsc.Databricks/SecretAcl
    properties:
      scope: app-config
      principal: users
      permission: READ
    dependsOn:
      - "[resourceId('LibreDsc.Databricks/SecretScope', 'app_secret_scope')]"
```

**Get the current state of the configuration document:**

```bash
dsc config get --file databricks.dsc.config.yaml
```

**Test whether the actual state matches desired state:**

```bash
dsc config test --file databricks.dsc.config.yaml
```

**Apply the desired state:**

```bash
dsc config set --file databricks.dsc.config.yaml
```

> For more information about Microsoft DSC commands, see the
> [Microsoft DSC documentation][01].

<!-- Link references -->
[01]: https://learn.microsoft.com/en-us/powershell/dsc/reference/cli/?view=dsc-3.0
