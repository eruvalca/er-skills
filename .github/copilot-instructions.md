# Copilot instructions

## Repository model

This repository is a plugin and dotfiles source, not an application project. The
root `.copilot` directory serves two purposes:

- `.copilot/plugin.json` packages the `personal-tools` Agent Plugin.
- `.copilot/skills/` is copied into Copilot Cloud as the user's personal
  dotfiles configuration and is discovered from the plugin when the plugin is
  installed.

`.github/plugin/marketplace.json` is the marketplace catalog. Its
`plugins[].source` points back to `./.copilot`. Keep these three surfaces
consistent: skill changes belong under `.copilot/skills/`, package metadata
belongs in `.copilot/plugin.json`, and marketplace metadata belongs in
`.github/plugin/marketplace.json`.

## Local validation

Use an absolute plugin path when testing all skills from the working tree:

```powershell
copilot --plugin-dir "D:\repos\er-skills\.copilot"
```

Replace the path with the current repository path. Start a fresh session after
each change. In an interactive session, inspect the available skills with:

```text
/skills list
/skills get <skill-name>
```

To isolate one skill instead of loading the complete plugin:

```powershell
copilot skill add "D:\repos\er-skills\.copilot\skills\<skill-name>"
```

Do not install the isolated skill and the plugin simultaneously when validating
which source supplies the skill. `/skills reload` updates an interactive
session, but a fresh Copilot CLI session is the reliable check after plugin
changes.

## Skill architecture and authoring

Each skill is a self-contained directory:

```text
.copilot/skills/<skill-name>/
  SKILL.md
  references/
  scripts/
  assets/
```

`SKILL.md` is the activation and workflow entry point. It starts with YAML
frontmatter containing `name` and `description`; the `name` must be a lowercase
kebab-case identifier and normally match the directory name. Descriptions are
routing metadata, not prose summaries. State the skill's positive triggers and
its important exclusion boundaries, using explicit `USE FOR` and
`DO NOT USE FOR` language for skills with overlapping domains.

Keep the main skill focused on selection, workflow, core rules, and validation.
Move detailed topic material into files under `references/`, then link to those
files from the relevant workflow step using relative Markdown links. Scripts and
assets also belong inside the owning skill directory. This separation lets
Copilot read only the material needed for a task while preserving one coherent
skill package.

Preserve domain boundaries already encoded by the C# skills:

- `csharp-14` owns C# 14-era syntax and compatibility, including that syntax when
  compiled under a newer SDK.
- `csharp-15` owns the C# 15 delta; do not select it from `net11.0` or a preview
  language version alone.
- `fluentui-blazor-usage` owns Fluent UI Blazor v5, not v4 or other component
  libraries.

When a task crosses skill boundaries, identify the changed or failing feature
first, keep one primary route, and consult another skill only for that boundary.

## Release consistency

For a meaningful plugin release, update the plugin version in both
`.copilot/plugin.json` and the matching entry under `plugins` in
`.github/plugin/marketplace.json`. Keep the two values equal. The marketplace's
top-level `metadata.version` is catalog metadata and is separate from the plugin
version.

When changing a skill, inspect every relative link, referenced file name, and
frontmatter `name`/description. When changing package metadata, parse both JSON
files and confirm the marketplace source remains `./.copilot`. The README
describes installation and cloud-dotfiles behavior; keep its skill list and
documented version synchronized with actual contents when those change.

Copilot Cloud applies the root `.copilot` directory to new or resumed sandboxes;
it does not run bootstrap or installation scripts. Do not put credentials in
skills, references, scripts, or plugin metadata.
