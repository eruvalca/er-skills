# er-skills

Personal GitHub Copilot skills, plugin package, and dotfiles.

This repository has three roles:

- **GitHub Copilot plugin marketplace:** `.github/plugin/marketplace.json`
- **Agent plugin package:** `.copilot/plugin.json` and `.copilot/skills/`
- **Copilot Cloud dotfiles source:** `.copilot/` at the repository root

The included skills are:

- `skill-authoring` - author or improve personal Agent Skills
- `csharp-14` - work with C# 14-specific features and diagnostics
- `csharp-15` - work with C# 15-specific features and diagnostics
- `fluentui-blazor-usage` - build and troubleshoot Fluent UI Blazor v5 apps

The plugin package is currently version `0.3.0`.

## GitHub Copilot App

The repository provides the `personal-tools` plugin through the `er-skills`
marketplace.

Adding a marketplace only makes its plugins available to browse. It does not
install or enable the plugin.

### Install the plugin

1. Open the GitHub Copilot App.
2. Click **Customize** in the app sidebar.
3. Next to the marketplace dropdown, open the marketplace settings control.
4. Follow the prompts and add `eruvalca/er-skills` as a GitHub repository
   marketplace.
5. Use the Browse or search view to find `personal-tools`.
6. Click **Install**.
7. Open **Customize > Installed** and confirm that `personal-tools` is enabled.

The plugin identifier is `personal-tools@er-skills`. A plugin must be both
installed and enabled before Copilot can use its components.

### Use the skills

The plugin contributes these Agent Skills:

- `/csharp-14` for C# 14 features, diagnostics, and compatibility work
- `/csharp-15` for C# 15 features, diagnostics, and compatibility work
- `/fluentui-blazor-usage` for Fluent UI Blazor v5 setup, components, theming,
  data grids, and v4-to-v5 migration
- `skill-authoring` for creating or improving Agent Skills

Open **Customize > Skills** to inspect the skills available in the app.
Copilot can load a skill automatically when the prompt matches its description.
To make the request explicit, use a prompt such as:

```text
Use the csharp-14 skill to review this extension member and compile it
against net10.0.
```

Or, in an app build that exposes skills as slash commands:

```text
/csharp-14 Review this extension member and compile it against net10.0.
```

### Open the app from the CLI

After installing and authenticating Copilot CLI, run this from a repository
directory:

```powershell
copilot app
```

It opens the GitHub Copilot App and deep-links to a new session in the current
directory.

## Copilot CLI

### Install and authenticate Copilot CLI

On Windows, install Copilot CLI with WinGet:

```powershell
winget install GitHub.Copilot
```

Node.js 22 or later can also use the npm package:

```powershell
npm install -g @github/copilot
```

Launch Copilot CLI and use `/login`, or authenticate from the terminal with:

```powershell
copilot login
```

An active GitHub Copilot subscription or supported account/provider is
required. Organization or enterprise policy may disable Copilot CLI.

### Install the plugin

```powershell
copilot plugin marketplace add eruvalca/er-skills
copilot plugin marketplace browse er-skills
copilot plugin install personal-tools@er-skills
```

Useful marketplace and plugin commands:

```powershell
copilot plugin marketplace list
copilot plugin marketplace update er-skills
copilot plugin list
copilot plugin update personal-tools@er-skills
copilot plugin enable personal-tools@er-skills
copilot plugin disable personal-tools@er-skills
copilot plugin uninstall personal-tools@er-skills
```

For JSON-compatible plugin inspection:

```powershell
copilot plugin list --json
```

Start a new Copilot CLI session after installing or updating a plugin.

### Use the skills in the CLI

Inside an interactive session:

```text
/skills list
/skills get csharp-14
/skills get csharp-15
/skills get fluentui-blazor-usage
/skills reload
```

Then invoke or request a skill explicitly:

```text
Use /csharp-14 to review this C# 14 extension property.
Use /csharp-15 to review this collection expression with with(...).
Use /fluentui-blazor-usage to migrate this dialog from Fluent UI Blazor v4 to v5.
Use /skill-authoring to improve this skill.
```

Copilot also loads an applicable skill automatically from its `description`
when the task matches.

The same operations are available outside interactive CLI sessions:

```powershell
copilot skill list
copilot skill disable csharp-14
copilot skill enable csharp-14
```

Plugin-contributed skills should be managed through the plugin; do not use
`copilot skill remove` to remove a skill that belongs to `personal-tools`.

## Install or test the plugin directly

To install the plugin package directly by GitHub subdirectory:

```powershell
copilot plugin install eruvalca/er-skills:.copilot
```

For a local change that must not be published or installed, start a new
Copilot CLI session with the plugin directory:

```powershell
copilot --plugin-dir "D:\repos\er-skills\.copilot"
```

Replace the path with the absolute path to this repository. Start a fresh
session after each change, or use `/restart` in an interactive session.

To register only one skill for local testing without installing the plugin:

```powershell
copilot skill add "D:\repos\er-skills\.copilot\skills\csharp-14"
copilot skill add "D:\repos\er-skills\.copilot\skills\csharp-15"
copilot skill add "D:\repos\er-skills\.copilot\skills\fluentui-blazor-usage"
```

Plugin and personal skill installations may expose the same skill name. Avoid
installing both forms in the same session if you are testing only one source.

## Enable the marketplace and plugin for a repository

Repository defaults can register this marketplace and enable
`personal-tools` for everyone working in a repository. Create
`.github/copilot/settings.json` in the target repository:

```json
{
  "extraKnownMarketplaces": {
    "er-skills": {
      "source": {
        "source": "github",
        "repo": "eruvalca/er-skills"
      }
    }
  },
  "enabledPlugins": {
    "personal-tools@er-skills": true
  }
}
```

Commit the file to share the repository default.

- In the GitHub Copilot App and Copilot CLI, members may be able to turn off
  repository defaults locally where the surface supports it.
- In Copilot Cloud, repository plugin settings have no local override.
- Enterprise managed settings can require or block the marketplace or plugin;
  managed policy takes precedence over repository defaults.
- The marketplace repository must be readable and the user must be signed in.

## Use locally as personal skills

Clone this repository on each PC, then expose `.copilot\skills` as the Copilot
personal skills directory.

PowerShell example:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.copilot"
cmd /c mklink /J "$env:USERPROFILE\.copilot\skills" "D:\repos\er-skills\.copilot\skills"
```

Back up or move an existing `$env:USERPROFILE\.copilot\skills` directory before
creating the junction. Replace `D:\repos\er-skills` with the repository's actual
absolute path. Pull or fetch changes in the repository to update the linked
skills.

This local setup is separate from plugin installation. A local junction is
convenient for development, while the marketplace version is what other people
or other machines should install.

## Use as dotfiles in Copilot Cloud

This repository is also a dotfiles repository for Copilot Cloud sessions.
Cloud dotfiles require the repository to be owned by or accessible to your
GitHub account and require a root `.copilot` directory.

1. Commit and push changes to `eruvalca/er-skills`.
2. Open GitHub personal settings.
3. Open **Copilot > Cloud**.
4. Enable dotfiles.
5. Select `eruvalca/er-skills`.
6. Start a new cloud sandbox, or resume a sandbox after creating it.

When Copilot creates or resumes a cloud sandbox, it copies the repository
contents into the sandbox home directory. The `.copilot` directory then provides
personal instructions, skills, and custom agents to the cloud session.

Cloud dotfiles do not run installation scripts such as `install.sh` or
`bootstrap.sh`. Keep customization files in the repository's `.copilot`
directory. Changes are not applied to a sandbox that is already running; start
or resume the sandbox after pushing them.

Do not commit secrets or credentials to this repository.

## Add or update a skill

Create a directory under `.copilot/skills/`:

```text
.copilot/skills/<skill-name>/SKILL.md
.copilot/skills/<skill-name>/references/
.copilot/skills/<skill-name>/scripts/
.copilot/skills/<skill-name>/assets/
```

Each `SKILL.md` must have `name` and `description` YAML frontmatter. The `name`
should normally match the directory name and use a lowercase kebab-case
identifier. Supporting scripts and reference files should live beside it.

When adding or changing a skill for a meaningful plugin release:

1. Update the plugin `version` in `.copilot/plugin.json`.
2. Update the matching plugin `version` in
   `.github/plugin/marketplace.json`.
3. Commit and push the manifest, catalog, and skill changes.
4. Refresh and update the plugin in supported clients.

## Official documentation

- [Customizing the GitHub Copilot App](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)
- [Plugins for GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/plugins)
- [Installing GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
- [Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Configuring plugins for Copilot in the cloud](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/configuring-agent-settings)
- [Personalizing Copilot Cloud sessions with dotfiles](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions)
