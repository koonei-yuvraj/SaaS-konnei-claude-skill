# Koonei Claude skills

Version-controlled home of the **Koonei Product Factory** skill.

## Layout

| Path | What it is |
|---|---|
| `versions/vX.Y.Z/<skill-name>/SKILL.md` | Every released version of the skill, kept side by side |
| `.claude-plugin/marketplace.json` | Plugin catalog; its `version` and `skills` path point at the current release |
| `CHANGELOG.md` | What changed in each version |
| Branches `release/vX.Y.Z` | The exact repo state of each release |

## Versions

| Version | Skill name | Folder |
|---|---|---|
| 1.0.0 | `koonei-product-factory` | `versions/v1.0.0/koonei-product-factory` |
| 2.0.0 | `koonei-product-factory-v2` | `versions/v2.0.0/koonei-product-factory-v2` |
| 2.1.0 | `koonei-product-factory-v2` | `versions/v2.1.0/koonei-product-factory-v2` |
| 2.2.0 | `koonei-product-factory-v2` | `versions/v2.2.0/koonei-product-factory-v2` |
| 2.2.1 | `koonei-product-factory-v2` | `versions/v2.2.1/koonei-product-factory-v2` |

## Install in Claude Code

```
/plugin marketplace add koonei-yuvraj/SaaS-konnei-claude-skill
/plugin install koonei-product-factory@koonei-skills
```

## Use in Claude (claude.ai)

Zip the folder of the version you want and upload it as a skill:

```
cd versions/v2.0.0 && zip -r koonei-product-factory-v2.skill koonei-product-factory-v2
```

## Releasing a new version

1. Copy the latest folder to `versions/vX.Y.Z/<skill-name>/` and edit it there. Never change an older version's folder.
2. In `.claude-plugin/marketplace.json`, set `version` to X.Y.Z and point `skills` at the new folder (patch = wording fix, minor = new step or file, major = renamed skill or changed flow).
3. Add an entry to `CHANGELOG.md`.
4. Commit, push, and create a `release/vX.Y.Z` branch (or `git tag vX.Y.Z && git push --tags`).

Claude Code only updates an installed plugin when the version number changes.
