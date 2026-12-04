# er-skills

Personal GitHub Copilot skills, plugin package, and dotfiles.

This repository has two roles:

- **GitHub Copilot plugin marketplace:** `.github/plugin/marketplace.json`
- **Agent plugin package:** `.copilot/plugin.json` and `.copilot/skills/`
- **Copilot Cloud dotfiles source:** `.copilot/` at the repository root

The included skills are:

- `skill-authoring` - author or improve personal Agent Skills
- `csharp-14` - work with C# 14-specific features and diagnostics
- `csharp-15` - work with C# 15-specific features and diagnostics

## Install from the plugin marketplace

The repository is registered as the `er-skills` marketplace and publishes the
`personal-tools` plugin.

### GitHub Copilot CLI

From a terminal:

```powershell
copilot plugin marketplace add eruvalca/er-skills
copilot plugin marketplace browse er-skills
copilot plugin install personal-tools@er-skills
```

Start a new Copilot session after installation. To refresh or update the
marketplace and plugin later:

```powershell
copilot plugin marketplace update er-skills
copilot plugin update personal-tools@er-skills
```

The plugin identifier is formed from the plugin name and marketplace name:
`personal-tools@er-skills`.

### Visual Studio Code or another supported Copilot client

Add the GitHub repository `eruvalca/er-skills` as a plugin marketplace in the
client's plugin or marketplace interface, then install
`personal-tools@er-skills`. Plugin installation and refresh behavior may differ
by client. See the client-specific plugin documentation if its UI does not
expose marketplace commands.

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
