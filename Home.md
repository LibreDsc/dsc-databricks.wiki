## dsc-databricks

[[images/dsc-databricks-logo-640.png]]

`dsc-databricks` is a [Microsoft Desired State Configuration (DSC)][01] resource
provider for managing Databricks workspace and account resources. It ships as a
single Go executable that implements resources through the standard DSC
interface.

1. <a href="#what">What Is dsc-databricks?</a>
2. <a href="#why">Why Use DSC for Databricks?</a>
3. <a href="#resources">Available Resources</a>
4. <a href="#how">How Does It Work?</a>

<a name="what" />

## What Is dsc-databricks?

`dsc-databricks` is a command-line tool that lets you declare Databricks
resources &mdash; users, groups, clusters, secrets, catalogs, and more &mdash;
as configuration documents. Microsoft DSC reads your desired state, compares it
against the actual state in your workspace, and applies only the changes needed.

You write YAML or JSON documents that describe **what** your workspace should
look like. `dsc-databricks` handles the **how**.

<a name="why" />

## Why Use DSC for Databricks?

- **Declarative** &mdash; define the end state, not the steps to get there.
- **Idempotent** &mdash; run the same configuration repeatedly without side
  effects. Resources that already match are left untouched.
- **Composable** &mdash; combine Databricks resources with OS, Azure, Windows,
  and other DSC resources in a single configuration document.
- **Test and drift detection** &mdash; the `test` operation reports exactly
  which properties differ between desired and actual state.
- **Export** &mdash; export every instance of a resource type to discover
  existing configuration or bootstrap new documents.

<a name="resources" />

## Available Resources

| Resource Type                          | Category      | Description                         |
|----------------------------------------|---------------|-------------------------------------|
| `LibreDsc.Databricks/User`             | IAM           | Manage workspace users              |
| `LibreDsc.Databricks/AccountUser`      | IAM           | Manage account-level users          |
| `LibreDsc.Databricks/Group`            | IAM           | Manage groups and memberships       |
| `LibreDsc.Databricks/ServicePrincipal` | IAM           | Manage service principals           |
| `LibreDsc.Databricks/Secret`           | Workspace     | Manage secrets                      |
| `LibreDsc.Databricks/SecretScope`      | Workspace     | Manage secret scopes                |
| `LibreDsc.Databricks/SecretAcl`        | Workspace     | Manage secret ACL permissions       |
| `LibreDsc.Databricks/Cluster`          | Compute       | Manage compute clusters             |
| `LibreDsc.Databricks/ClusterPolicy`    | Compute       | Manage cluster policies             |
| `LibreDsc.Databricks/SqlWarehouse`     | SQL           | Manage SQL warehouses               |
| `LibreDsc.Databricks/Catalog`          | Unity Catalog | Manage catalogs                     |
| `LibreDsc.Databricks/Repo`             | Workspace     | Manage Git folders (repos)          |
| `LibreDsc.Databricks/WorkspaceConf`    | Workspace     | Manage workspace configuration keys |
| `LibreDsc.Databricks/WorkspaceSetting` | Workspace     | Manage workspace-level settings     |

<a name="how" />

## How Does It Work?

`dsc-databricks` is a standard Microsoft DSC resource provider. It receives
commands from the DSC engine (`dsc resource get`, `dsc resource set`, etc.) and
translates them into Databricks REST API calls via the
[Databricks SDK for Go][02].

The typical workflow is:

1. **Authenticate** &mdash; configure credentials using any method supported by
   [Databricks unified authentication][03].
2. **Write a configuration** &mdash; declare resources in a YAML or JSON
   document.
3. **Apply** &mdash; run `dsc config set` to bring your workspace to the
   desired state.

<div align="center">

[[images/dsc-databricks-how-flow.png]]

</div>

Learn more in [[Getting Started]] and [[Authentication]].

<!-- Link references -->
[01]: https://learn.microsoft.com/en-us/powershell/dsc/overview?view=dsc-3.0
[02]: https://github.com/databricks/databricks-sdk-go
[03]: https://docs.databricks.com/en/dev-tools/auth/unified-auth.html
