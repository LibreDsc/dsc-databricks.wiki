## Contents

1. <a href="#overview">Overview</a>
1. <a href="#env-vars">Option 1: Environment Variables</a>
1. <a href="#config-profile">Option 2: Configuration Profile</a>
1. <a href="#azure-cli">Option 3: Azure CLI</a>
1. <a href="#service-principal">Option 4: Service Principal (M2M OAuth)</a>
1. <a href="#account-level">Account-Level Authentication</a>
1. <a href="#verify">Verifying Authentication</a>

<a name="overview" />

## Overview

`dsc-databricks` uses [Databricks unified authentication][01] via the Databricks
SDK for Go. The SDK evaluates credentials in a fixed order and uses the first
valid configuration it finds.

You do **not** pass credentials to `dsc-databricks` directly. Instead, you
configure them through environment variables, configuration files, or cloud
provider identity &mdash; exactly as you would for the Databricks CLI or any
other SDK-based tool.

<a name="env-vars" />

## Option 1: Environment Variables

The simplest method. Set your workspace URL and a personal access token:

**Linux / macOS:**

```bash
export DATABRICKS_HOST="https://<workspace-id>.cloud.databricks.com"
export DATABRICKS_TOKEN="dapi..."
```

**Windows (PowerShell):**

```powershell
$env:DATABRICKS_HOST = "https://<workspace-id>.cloud.databricks.com"
$env:DATABRICKS_TOKEN = "dapi..."
```

<a name="config-profile" />

## Option 2: Configuration Profile

Create or edit `~/.databrickscfg`:

```ini
[DEFAULT]
host  = https://<workspace-id>.cloud.databricks.com
token = dapi...
```

The SDK uses the `DEFAULT` profile automatically. To use a named profile, set
the `DATABRICKS_CONFIG_PROFILE` environment variable:

```bash
export DATABRICKS_CONFIG_PROFILE="my-profile"
```

This is useful when you manage multiple workspaces:

```ini
[dev]
host  = https://dev-workspace.cloud.databricks.com
token = dapi...

[prod]
host  = https://prod-workspace.cloud.databricks.com
token = dapi...
```

```bash
export DATABRICKS_CONFIG_PROFILE="prod"
dsc-databricks export --resource LibreDsc.Databricks/User
```

<a name="azure-cli" />

## Option 3: Azure CLI

If you are running on Azure, you can authenticate using the Azure CLI. The SDK
picks up Azure CLI credentials automatically:

```bash
az login
export DATABRICKS_HOST="https://<workspace-id>.azuredatabricks.net"
```

**Windows (PowerShell):**

```powershell
az login
$env:DATABRICKS_HOST = "https://<workspace-id>.azuredatabricks.net"
```

This method works well in CI/CD pipelines that use Azure federated identity
or managed identity.

<a name="service-principal" />

## Option 4: Service Principal (M2M OAuth)

For non-interactive environments (CI/CD, automation), use a Databricks service
principal with OAuth client credentials:

```bash
export DATABRICKS_HOST="https://<workspace-id>.cloud.databricks.com"
export DATABRICKS_CLIENT_ID="<client-id>"
export DATABRICKS_CLIENT_SECRET="<client-secret>"
```

**Windows (PowerShell):**

```powershell
$env:DATABRICKS_HOST = "https://<workspace-id>.cloud.databricks.com"
$env:DATABRICKS_CLIENT_ID = "<client-id>"
$env:DATABRICKS_CLIENT_SECRET = "<client-secret>"
```

See the [Databricks documentation on M2M OAuth][02] for instructions on
creating a service principal and generating credentials.

<a name="account-level" />

## Account-Level Authentication

The `LibreDsc.Databricks/AccountUser` resource operates at the **account
level**, not the workspace level. Account-level authentication requires:

```bash
export DATABRICKS_HOST="https://accounts.cloud.databricks.com"
export DATABRICKS_ACCOUNT_ID="<account-id>"
export DATABRICKS_TOKEN="dapi..."
```

Replace the host with the appropriate accounts console URL for your cloud:

| Cloud | Accounts Console URL                    |
|-------|-----------------------------------------|
| AWS   | `https://accounts.cloud.databricks.com` |
| Azure | `https://accounts.azuredatabricks.net`  |
| GCP   | `https://accounts.gcp.databricks.com`   |

> **Note:** Workspace-level resources and account-level resources use different
> hosts. If you need both in the same configuration, run them separately with
> different credential sets.

<a name="verify" />

## Verifying Authentication

Run a quick export to confirm your credentials are working:

```bash
dsc-databricks export --resource LibreDsc.Databricks/User
```

If authentication is configured correctly, this returns a JSON array of users.
If not, you will see an error message from the SDK indicating which credentials
are missing or invalid.

<!-- Link references -->
[01]: https://docs.databricks.com/en/dev-tools/auth/unified-auth.html
[02]: https://docs.databricks.com/en/dev-tools/auth/oauth-m2m.html
