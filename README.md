# er-skills

Personal GitHub Copilot skills and dotfiles.

This repository has two roles:

- **Plugin marketplace:** `.github/plugin/marketplace.json`
- **Plugin package:** `.copilot/plugin.json` and `.copilot/skills/`
- **Cloud dotfiles source:** GitHub settings for Copilot Cloud

## Add or update a skill

Create a directory under `.copilot/skills/`:

```text
.copilot/skills/<skill-name>/SKILL.md
```

Each `SKILL.md` must have `name` and `description` YAML frontmatter. Supporting scripts and reference files can live beside it in the same skill directory.

When adding a skill to the plugin package, keep the existing plugin and marketplace versions in mind. Bump the plugin `version` in `.copilot/plugin.json` and the matching catalog entry in `.github/plugin/marketplace.json` for meaningful releases.

## Use locally

Clone this repository on each PC, then expose the local skill directory as the Copilot personal skill directory.

PowerShell example:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.copilot"
cmd /c mklink /J "$env:USERPROFILE\.copilot\skills" "D:\dotfiles\er-skills\.copilot\skills"
```

Replace `D:\dotfiles\er-skills` with the actual repository path. Pull changes on each PC after pushing them here.

## Use in GitHub Copilot Cloud

In your GitHub personal settings:

1. Open **Copilot > Cloud**.
2. Enable dotfiles.
3. Select `eruvalca/er-skills`.

The repository must retain its root `.copilot` directory. Changes are applied when a cloud sandbox is created or resumed, not while one is already running.

## Register as a plugin marketplace

In a supported Copilot client, add `eruvalca/er-skills` as a marketplace and install or enable `personal-tools@er-skills`.
