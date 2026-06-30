# claude-skills

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Skills](https://img.shields.io/badge/skills-1-orange.svg)
![Format](https://img.shields.io/badge/format-SKILL.md-informational.svg)

Personal collection of [Claude Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) — reusable instruction packages that teach Claude a workflow once instead of re-explaining it every conversation. Works across Claude.ai, Claude Code, and the API.

## Skills in this repo

| Skill | What it does | Triggers on |
|---|---|---|
| [`humanizer`](./humanizer) | Strips AI vocabulary tells, robotic sentence structures, em-dash overuse, and mechanical formatting out of prose, without overcorrecting into forced typos or performed quirkiness. | Emails, posts, comments, essays, articles, scripts, any prose written for a human reader. Skips code and structured technical docs. |

## How a skill works

A skill is a folder with a `SKILL.md` file at minimum. The YAML frontmatter (`name` + `description`) is what Claude scans to decide whether the skill is relevant to the current task — the body only gets loaded into context once it's actually triggered, and any `references/` files only get loaded after that, if the skill body points to them. That's the progressive disclosure model:

```mermaid
flowchart LR
    A["Frontmatter: name + description"] -->|"always visible to Claude"| B{"Does the task match?"}
    B -->|"no"| C["Skill stays dormant — zero context cost"]
    B -->|"yes"| D["SKILL.md body loads"]
    D --> E["Body points to references/ as needed"]
    E --> F["Reference file loads on demand"]
```

This is why `humanizer/references/banned-words.md` is split out from `SKILL.md` instead of being inlined — the full word list only costs context when a draft actually needs the detailed scan, not on every single response.

## Installing a skill

**Claude.ai (web/desktop):**
1. Go to **Settings → Capabilities** and make sure *Code execution and file creation* is on.
2. Zip the skill folder (e.g. `humanizer/`) so the zip's root is the folder itself, not a parent directory.
3. Go to **Customize → Skills → "+" → "+ Create skill"** and upload the zip.
4. Toggle it on. Custom skills you upload this way are private to your account unless you're on a Team/Enterprise plan with sharing enabled.

**Claude Code:**
```bash
# Personal — available in every project
git clone https://github.com/<your-username>/claude-skills.git
cp -r claude-skills/humanizer ~/.claude/skills/

# Project-scoped — committed to a specific repo, shared with anyone who clones it
cp -r claude-skills/humanizer /path/to/your/project/.claude/skills/
```
Restart the session, then run `/skills` to confirm it loaded. Claude will auto-trigger it on matching tasks, or you can invoke it directly as `/humanizer`.

**API:** pass the skill folder via the Skills field in your `/v1/messages` request — see the [API skills documentation](https://docs.claude.com) for the current request shape.

## Adding a new skill to this repo

```bash
mkdir -p new-skill-name/references
# write new-skill-name/SKILL.md with YAML frontmatter (name + description)
git add new-skill-name
git commit -m "Add new-skill-name skill"
git push
```
Update the table above with the new skill's row.

## Repo conventions

- One top-level folder per skill, named in lowercase-kebab-case, matching the `name:` field in its `SKILL.md`.
- Keep `SKILL.md` lean (instructions Claude needs on every trigger); push long reference material — word lists, style guides, schemas — into `references/` so it only loads when actually needed.
- Changes are tracked per [Keep a Changelog](https://keepachangelog.com/) conventions once this repo has more than one skill worth versioning.

## License

MIT — see [`LICENSE`](./LICENSE).
