## Contents

1. <a href="#prerequisites">Prerequisites</a>
1. <a href="#install">Installation</a>
1. <a href="#authenticate">Authenticate</a>
1. <a href="#verify">Verify It Works</a>
1. <a href="#first-config">Your First Configuration</a>

<a name="prerequisites" />

## Prerequisites

- **A Databricks workspace** &mdash; you need a running workspace with
  permissions to manage the resources you want to configure.
- **Microsoft DSC** &mdash; install the DSC engine. See the
  [official installation guide][01].
- **Credentials** &mdash; any authentication method supported by
  [Databricks unified authentication][02]. The simplest option is a personal
  access token.

<a name="install" />

## Installation

Download the latest release for your platform from the
[GitHub Releases][03] page.

Extract the archive and place the `dsc-databricks` binary (or
`dsc-databricks.exe` on Windows) in a directory on your `PATH`.

Verify the installation:

```bash
dsc-databricks --help
```

You should see a list of available commands (`get`, `set`, `test`, `delete`,
`export`, `schema`, `manifest`).

<a name="authenticate" />

## Authenticate

The fastest way to get started is with environment variables. Set your
workspace URL and a personal access token:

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

For all authentication options, see [[Authentication]].

<a name="verify" />

## Verify It Works

Run an export to confirm your credentials are working:

```bash
dsc-databricks export --resource LibreDsc.Databricks/User
```

This should return a JSON array of all users in your workspace. If you see
output, you are ready to go.

<a name="first-config" />

## Your First Configuration

Create a file called `user.dsc.yaml`:

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
- name: Create test user
  type: LibreDsc.Databricks/User
  properties:
    user_name: testuser@example.com
    display_name: Test User
    active: true
```

**Test** the configuration to see what would change:

```bash
dsc config test --file user.dsc.yaml
```

The output shows whether the user already exists and which properties differ
from your desired state.

**Apply** the configuration:

```bash
dsc config set --file user.dsc.yaml
```

DSC creates or updates the user to match your desired state.

**Get** the current state to confirm:

```bash
dsc config get --file user.dsc.yaml
```

You can also call the resource directly:

```bash
dsc-databricks get --resource LibreDsc.Databricks/User \
  --input '{"user_name": "testuser@example.com"}'
```

> **Next steps:** Learn about all [[Authentication]] methods, explore the
> [[CLI Reference]], or browse the full [[Resource Documentation]].

<!-- Link references -->
[01]: https://learn.microsoft.com/en-us/powershell/dsc/installation?view=dsc-3.0
[02]: https://docs.databricks.com/en/dev-tools/auth/unified-auth.html
[03]: https://github.com/LibreDsc/dsc-databricks/releases
