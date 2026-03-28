## Contents

1. <a href="#overview">Overview</a>
1. <a href="#single-resource">Single Resource</a>
1. <a href="#multiple-resources">Multiple Resources</a>
1. <a href="#dependencies">Dependencies Between Resources</a>
1. <a href="#parameters">Using Parameters</a>
1. <a href="#iam-setup">Full IAM Setup</a>
1. <a href="#secrets-setup">Secrets Management</a>
1. <a href="#compute-setup">Compute Infrastructure</a>
1. <a href="#security-hardening">Security Hardening</a>
1. <a href="#workspace-bootstrap">Complete Workspace Bootstrap</a>

<a name="overview" />

## Overview

Microsoft DSC configuration documents are YAML or JSON files that describe a list
of resources and their desired state. `dsc-databricks` resources can be combined
with each other and with other DSC resource providers in a single document.

All examples below use YAML. Save them as `.dsc.yaml` files and apply with:

```bash
dsc config set --file <filename>.dsc.yaml
```

<a name="single-resource" />

## Single Resource

The simplest configuration manages a single resource:

```yaml
# user.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Create analyst user
  type: LibreDsc.Databricks/User
  properties:
    user_name: analyst@example.com
    display_name: Data Analyst
    active: true
```

Test it first:

```bash
dsc config test --file user.dsc.yaml
```

Apply it:

```bash
dsc config set --file user.dsc.yaml
```

<a name="multiple-resources" />

## Multiple Resources

Declare several resources in one document. DSC processes them in order:

```yaml
# team-users.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Alice
  type: LibreDsc.Databricks/User
  properties:
    user_name: alice@example.com
    display_name: Alice
    active: true
    entitlements:
    - value: workspace-access
    - value: databricks-sql-access

- name: Bob
  type: LibreDsc.Databricks/User
  properties:
    user_name: bob@example.com
    display_name: Bob
    active: true
    entitlements:
    - value: workspace-access

- name: Charlie
  type: LibreDsc.Databricks/User
  properties:
    user_name: charlie@example.com
    display_name: Charlie
    active: true
    entitlements:
    - value: workspace-access
    - value: allow-cluster-create
```

<a name="dependencies" />

## Dependencies Between Resources

Use `dependsOn` to control ordering. This is essential when one resource must
exist before another can be configured:

```yaml
# secrets-with-deps.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Create secret scope
  type: LibreDsc.Databricks/SecretScope
  properties:
    scope: app-config

- name: Store database password
  type: LibreDsc.Databricks/Secret
  properties:
    scope: app-config
    key: db-password
    string_value: s3cret!
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Create secret scope')]"

- name: Grant read access
  type: LibreDsc.Databricks/SecretAcl
  properties:
    scope: app-config
    principal: data-engineers
    permission: READ
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Create secret scope')]"
```

The scope is created first, then the secret and ACL are applied.

<a name="parameters" />

## Using Parameters

Microsoft DSC supports parameters for making configurations reusable:

```yaml
# parameterized-user.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
parameters:
  userName:
    type: string
    description: Email address of the user to create
  displayName:
    type: string
    description: Display name for the user
    defaultValue: ""
resources:
- name: Managed user
  type: LibreDsc.Databricks/User
  properties:
    user_name: "[parameters('userName')]"
    display_name: "[parameters('displayName')]"
    active: true
    entitlements:
    - value: workspace-access
```

Apply with parameter values:

```bash
dsc config set --file parameterized-user.dsc.yaml \
  --parameters '{"userName": "dave@example.com", "displayName": "Dave"}'
```

<a name="iam-setup" />

## Full IAM Setup

A complete identity and access management configuration with users, a group,
and a service principal:

```yaml
# iam-setup.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
# --- Users ---
- name: Platform engineer
  type: LibreDsc.Databricks/User
  properties:
    user_name: platform-eng@example.com
    display_name: Platform Engineer
    active: true
    entitlements:
    - value: workspace-access
    - value: allow-cluster-create

- name: Data analyst
  type: LibreDsc.Databricks/User
  properties:
    user_name: analyst@example.com
    display_name: Data Analyst
    active: true
    entitlements:
    - value: workspace-access
    - value: databricks-sql-access

# --- Service Principal ---
- name: CI/CD service principal
  type: LibreDsc.Databricks/ServicePrincipal
  properties:
    display_name: ci-cd-bot
    active: true
    entitlements:
    - value: workspace-access

# --- Group ---
- name: Analytics team group
  type: LibreDsc.Databricks/Group
  properties:
    display_name: analytics-team
    entitlements:
    - value: workspace-access
    - value: databricks-sql-access
```

<a name="secrets-setup" />

## Secrets Management

Manage a complete secrets setup with scope, secrets, and access control:

```yaml
# secrets.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Application secrets scope
  type: LibreDsc.Databricks/SecretScope
  properties:
    scope: application

- name: API key
  type: LibreDsc.Databricks/Secret
  properties:
    scope: application
    key: api-key
    string_value: ak_live_1234567890
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Application secrets scope')]"

- name: Database connection string
  type: LibreDsc.Databricks/Secret
  properties:
    scope: application
    key: db-connection-string
    string_value: "Server=myserver.database.windows.net;Database=mydb;"
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Application secrets scope')]"

- name: Data engineers read access
  type: LibreDsc.Databricks/SecretAcl
  properties:
    scope: application
    principal: data-engineers
    permission: READ
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Application secrets scope')]"

- name: Platform team manage access
  type: LibreDsc.Databricks/SecretAcl
  properties:
    scope: application
    principal: platform-team
    permission: MANAGE
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Application secrets scope')]"
```

<a name="compute-setup" />

## Compute Infrastructure

Set up cluster policies and clusters for different team workloads:

```yaml
# compute.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
# --- Cluster Policy ---
- name: Standard policy
  type: LibreDsc.Databricks/ClusterPolicy
  properties:
    name: standard-compute-policy
    description: Standard policy with cost controls
    definition: |
      {
        "autotermination_minutes": {
          "type": "range",
          "maxValue": 120,
          "defaultValue": 30
        },
        "node_type_id": {
          "type": "allowlist",
          "values": [
            "Standard_D4s_v3",
            "Standard_D8s_v3"
          ]
        }
      }

# Create a development cluster
- name: Dev cluster
  type: LibreDsc.Databricks/Cluster
  properties:
    cluster_name: dev-interactive
    spark_version: 15.4.x-scala2.12
    node_type_id: Standard_D4s_v3
    num_workers: 0
    autotermination_minutes: 30
    data_security_mode: SINGLE_USER
    single_user_name: platform-eng@example.com
    custom_tags:
      Environment: Development
      CostCenter: Engineering

# --- Production Cluster ---
- name: Production cluster
  type: LibreDsc.Databricks/Cluster
  properties:
    cluster_name: prod-etl
    spark_version: 15.4.x-scala2.12
    node_type_id: Standard_D8s_v3
    autoscale_min_workers: 2
    autoscale_max_workers: 16
    autotermination_minutes: 60
    enable_elastic_disk: true
    spark_conf:
      spark.speculation: "true"
      spark.sql.adaptive.enabled: "true"
    custom_tags:
      Environment: Production
      CostCenter: DataPlatform

# --- SQL Warehouse ---
- name: Analytics warehouse
  type: LibreDsc.Databricks/SqlWarehouse
  properties:
    name: analytics-warehouse
    cluster_size: Small
    auto_stop_mins: 15
    max_num_clusters: 1
    enable_photon: true
```

<a name="security-hardening" />

## Security Hardening

Lock down workspace settings for security compliance:

```yaml
# security.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Limit token lifetime
  type: LibreDsc.Databricks/WorkspaceConf
  properties:
    key: maxTokenLifetimeDays
    value: "90"

- name: Disable deprecated init scripts
  type: LibreDsc.Databricks/WorkspaceConf
  properties:
    key: enableDeprecatedGlobalInitScripts
    value: "false"

- name: Disable DBFS browser
  type: LibreDsc.Databricks/WorkspaceConf
  properties:
    key: enableDbfsFileBrowser
    value: "false"

- name: Restrict workspace admins
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: restrict_workspace_admins
    value: RESTRICT_TOKENS_AND_JOB_RUN_AS

- name: Enable enhanced security monitoring
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: enhanced_security_monitoring
    value: "true"

- name: Disable legacy DBFS
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: disable_legacy_dbfs
    value: "true"

- name: Disable legacy access
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: disable_legacy_access
    value: "true"
```

<a name="workspace-bootstrap" />

## Complete Workspace Bootstrap

A comprehensive example that bootstraps a workspace from scratch &mdash; users,
groups, secrets, compute, catalog, repo, and security settings:

```yaml
# bootstrap.dsc.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
# ===== IAM =====
- name: Admin user
  type: LibreDsc.Databricks/User
  properties:
    user_name: admin@example.com
    display_name: Workspace Admin
    active: true
    entitlements:
    - value: workspace-access
    - value: allow-cluster-create

- name: Deploy bot
  type: LibreDsc.Databricks/ServicePrincipal
  properties:
    display_name: deploy-bot
    active: true
    entitlements:
    - value: workspace-access

# ===== Secrets =====
- name: Secrets scope
  type: LibreDsc.Databricks/SecretScope
  properties:
    scope: platform

- name: Deploy token
  type: LibreDsc.Databricks/Secret
  properties:
    scope: platform
    key: deploy-token
    string_value: token_value_here
  dependsOn:
  - "[resourceId('LibreDsc.Databricks/SecretScope', 'Secrets scope')]"

# ===== Compute =====
- name: Shared cluster
  type: LibreDsc.Databricks/Cluster
  properties:
    cluster_name: shared-compute
    spark_version: 15.4.x-scala2.12
    node_type_id: Standard_D4s_v3
    autoscale_min_workers: 1
    autoscale_max_workers: 4
    autotermination_minutes: 30

- name: SQL warehouse
  type: LibreDsc.Databricks/SqlWarehouse
  properties:
    name: default-warehouse
    cluster_size: Small
    auto_stop_mins: 10
    enable_photon: true

# ===== Unity Catalog =====
- name: Analytics catalog
  type: LibreDsc.Databricks/Catalog
  properties:
    name: analytics
    comment: Central analytics catalog
    isolation_mode: OPEN

# ===== Git Repos =====
- name: Platform repo
  type: LibreDsc.Databricks/Repo
  properties:
    path: /Repos/production/platform
    url: https://github.com/myorg/platform.git
    provider: gitHub
    branch: main

# ===== Security =====
- name: Token lifetime
  type: LibreDsc.Databricks/WorkspaceConf
  properties:
    key: maxTokenLifetimeDays
    value: "90"

- name: Enhanced monitoring
  type: LibreDsc.Databricks/WorkspaceSetting
  properties:
    setting_name: enhanced_security_monitoring
    value: "true"
```

> **Tip:** Run `dsc config test --file bootstrap.dsc.yaml` first to see exactly
> which resources need to be created or updated before applying.
