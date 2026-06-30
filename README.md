# claude-skills

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Skills](https://img.shields.io/badge/skills-1-orange.svg)
![Format](https://img.shields.io/badge/format-SKILL.md-informational.svg)
![Open Standard](https://img.shields.io/badge/Agent%20Skills-open%20standard-success.svg)

Personal collection of [Claude Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) — reusable instruction packages that teach an AI agent a workflow once instead of re-explaining it every conversation. Built for Claude (Claude.ai, Claude Code, the API), but skills are now an open, cross-platform standard — see [Works beyond Claude](#works-beyond-claude).

## Contents

- [Skills in this repo](#skills-in-this-repo)
- [How a skill works](#how-a-skill-works)
- [How Claude decides to use a skill](#how-claude-decides-to-use-a-skill)
- [Skills vs other context mechanisms](#skills-vs-other-context-mechanisms)
- [Works beyond Claude](#works-beyond-claude)
- [Installing a skill](#installing-a-skill)
- [Adding a new skill to this repo](#adding-a-new-skill-to-this-repo)
- [Repo conventions](#repo-conventions)
- [Further reading](#further-reading)
- [License](#license)

## Skills in this repo

| Skill | What it does | Triggers on |
|---|---|---|
| [`humanizer`](./humanizer) | Strips AI vocabulary tells, robotic sentence structures, em-dash overuse, and mechanical formatting out of prose, without overcorrecting into forced typos or performed quirkiness. | Emails, posts, comments, essays, articles, scripts, any prose written for a human reader. Skips code and structured technical docs. |

## How a skill works

A skill is a folder with a `SKILL.md` file at minimum. The YAML frontmatter (`name` + `description`) is what Claude scans to decide whether the skill is relevant to the current task — that scan costs roughly 30–50 tokens per skill and stays resident for the whole session. The body only loads into context once the skill actually triggers, and any `references/` files only load after that, if the body points to them. That's progressive disclosure:

```mermaid
flowchart LR
    A["Frontmatter only<br/>name + description<br/>~30-50 tokens"] -->|"always resident in context"| B{"Task matches the description?"}
    B -->|"no"| C["Skill stays dormant<br/>zero added context cost"]
    B -->|"yes"| D["SKILL.md body loads<br/>full instructions"]
    D --> E{"Body points to a reference file?"}
    E -->|"no"| F["Claude executes using the body alone"]
    E -->|"yes, and it's needed"| G["references/*.md loads on demand"]
    G --> F
```

This is why `humanizer/references/banned-words.md` is split out from `SKILL.md` instead of being inlined — the full word list only costs context when a draft actually needs the detailed scan, not on every single response.

## How Claude decides to use a skill

Concretely, inside one turn of a conversation:

```mermaid
sequenceDiagram
    participant U as You
    participant C as Claude
    participant S as SKILL.md
    participant R as references/

    U->>C: "make this sound less like an AI wrote it"
    C->>C: scan resident skill descriptions
    C->>S: description matches -> load body
    S-->>C: rules, banned patterns, examples
    C->>R: full banned-words list needed?
    R-->>C: banned-words.md loaded
    C->>U: rewritten draft
```

No slash command, no manual invocation required — Claude matches your request against every loaded skill's `description` field and pulls in the ones that fit. You can still force it with `/humanizer` if you want to skip the guesswork.

## Skills vs other context mechanisms

Skills aren't the only way to shape what an agent does — they're the one built for *reusable, on-demand* procedural knowledge specifically:

| Mechanism | What it's for | Context cost | Persists across sessions? |
|---|---|---|---|
| One-off prompt | A single task, typed fresh each time | Full text, paid every time you paste it | No |
| Project / custom instructions | Always-on preferences and persona | Loaded every single turn, used or not | Yes |
| MCP server | Wires the agent to external tools and live data (Slack, GitHub, a database) | Tool schemas loaded; data fetched per call | Yes, as a connection |
| Subagent | An independent task with its own isolated context window | Spawned fresh per task, discarded after | No |
| **Skill** | Reusable procedural knowledge, applied automatically when relevant | ~30–50 tokens until triggered, full body only then | Yes |

They compose, too — a skill can tell Claude how to use an MCP server correctly, or hand work off to a subagent for a sub-task.

## Works beyond Claude

On December 18, 2025, Anthropic published **Agent Skills as an open, platform-agnostic standard** — same idea as MCP: define the format once, let any agent runtime implement it. The spec lives at [agentskills.io](https://agentskills.io), with a reference implementation at [github.com/anthropics/skills](https://github.com/anthropics/skills).

A folder with a `SKILL.md` file is no longer a Claude-only artifact. As of mid-2026 the standard has been adopted by 26+ agent platforms, including:

- **OpenAI** — Codex CLI and ChatGPT
- **Google** — Gemini CLI and Antigravity
- **GitHub Copilot** / VS Code
- **Cursor**, **Windsurf**, **OpenCode**, **Roo Code**, **Goose**, **Amp**

Some platforms layer on optional extensions (Claude Code's `context: fork` for subagent execution, Codex's `openai.yaml` metadata), but a skill that sticks to the base format — frontmatter + markdown body — needs zero changes to run elsewhere. If a skill in this repo *does* depend on something Claude-specific, note it with a `compatibility` field in the frontmatter so other agents know what to expect.

```mermaid
flowchart TD
    Repo["itachi-re/claude-skills"] --> CA["Claude.ai / Desktop<br/>zip upload, Settings -> Skills"]
    Repo --> CC["Claude Code<br/>~/.claude/skills or .claude/skills/"]
    Repo --> API["Claude API<br/>Skills API, skill_id in container"]
    Repo --> CLI["npx skills CLI<br/>cross-platform installer"]
    CLI --> CX["OpenAI Codex"]
    CLI --> CUR["Cursor"]
    CLI --> COP["GitHub Copilot / VS Code"]
    CLI --> GC["Gemini CLI / Antigravity"]
    CLI --> ETC["Windsurf, Goose, OpenCode, 20+ more"]
```

For scale: a February 2026 analysis by Bosch Research and Carnegie Mellon (arXiv:2602.08004) counted the public skill ecosystem growing from ~2,200 to over 40,000 listed skills in 20 days after the standard shipped. This isn't a niche format.

## Installing a skill

### Claude.ai (web / desktop)

1. Go to **Settings → Capabilities** and make sure *Code execution and file creation* is on.
2. Zip the skill folder (e.g. `humanizer/`) so the zip's root is the folder itself, not a parent directory.
3. Go to **Customize → Skills → "+" → "+ Create skill"** and upload the zip.
4. Toggle it on. Custom skills you upload this way are private to your account unless you're on a Team/Enterprise plan with sharing enabled by an org owner.

### Claude Code

```bash
# Personal — available in every project on this machine
git clone https://github.com/itachi-re/claude-skills.git
cp -r claude-skills/humanizer ~/.claude/skills/

# Project-scoped — committed to a specific repo, shared with anyone who clones it
cp -r claude-skills/humanizer /path/to/your/project/.claude/skills/
```

Restart the session, then run `/skills` to confirm it loaded. Claude auto-triggers it on matching tasks, or invoke it directly as `/humanizer`.

Optional — register this repo as a **plugin marketplace** instead of copying folders by hand (requires adding a `.claude-plugin/marketplace.json` manifest at the repo root first):

```
/plugin marketplace add itachi-re/claude-skills
/plugin install humanizer@claude-skills
```

### Claude API

Upload the skill once, then reference it by `skill_id` in any request:

```bash
ant beta:skills create \
  --display-title "Humanizer" \
  --file humanizer/SKILL.md \
  --file humanizer/references/banned-words.md \
  --beta skills-2025-10-02
```

```python
import anthropic

client = anthropic.Anthropic()
response = client.beta.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    betas=["code-execution-2025-08-25", "skills-2025-10-02"],
    container={
        "skills": [{"type": "custom", "skill_id": "skill_01AbCdEfGh...", "version": "latest"}]
    },
    messages=[{"role": "user", "content": "Clean up this draft so it doesn't read like AI wrote it."}],
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
)
```

Up to 8 skills per request, mixable with Anthropic's pre-built skills (`docx`, `pdf`, `pptx`, `xlsx`, etc.). Not eligible for Zero Data Retention. See the [Skills API guide](https://platform.claude.com/docs/en/build-with-claude/skills-guide) for the full request/response shape.

### Any other AI agent (Codex, Cursor, Copilot, Gemini CLI, …)

Fastest path is the community cross-platform installer, [`npx skills`](https://github.com/vercel-labs/skills) (Vercel Labs, MIT-licensed):

```bash
# Install to a specific agent
npx skills add itachi-re/claude-skills --skill humanizer -a cursor
npx skills add itachi-re/claude-skills --skill humanizer -a codex

# Or let it detect every agent installed locally and install to all of them
npx skills add itachi-re/claude-skills --all
```

If your tool isn't covered by the CLI, it's still just a folder and a markdown file — drop `humanizer/` wherever that tool scans for skills, or paste `SKILL.md`'s body straight into a system prompt / custom-instructions field. You lose automatic triggering that way, but the instructions still work as static guidance. Known default skill directories (verify against the tool's own docs, since these move):

| Tool | Personal / global | Project-scoped |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex CLI | `~/.codex/skills/` | enabled via `--enable skills` |
| Kiro CLI | `~/.kiro/skills/` | `.kiro/skills/` |
| Google Antigravity | `~/.gemini/antigravity/skills/` | `.agent/skills/` |
| Cursor | — | project-level directory, invoked manually |

## Adding a new skill to this repo

```bash
mkdir -p new-skill-name/references
# write new-skill-name/SKILL.md with YAML frontmatter (name + description)
# or scaffold it: npx skills init new-skill-name
git add new-skill-name
git commit -m "Add new-skill-name skill"
git push
```
Update the [Skills in this repo](#skills-in-this-repo) table with the new skill's row.

## Repo conventions

- One top-level folder per skill, named in lowercase-kebab-case, matching the `name:` field in its `SKILL.md`.
- `name`: lowercase letters, numbers, and hyphens only, 64 characters max, no leading/trailing/double hyphens.
- `description`: describe both *what* the skill does and *when* to use it — this is the only thing scanned for triggering, so keyword choice matters more than prose quality. Keep it tight; Claude's skill creator surfaces roughly the first 200 characters, the open spec allows up to 1024.
- Add a `compatibility:` note in frontmatter if a skill leans on a Claude-specific feature (code execution, a particular tool) rather than the base format.
- Keep `SKILL.md` lean (instructions Claude needs on every trigger); push long reference material — word lists, style guides, schemas — into `references/` so it only loads when actually needed.
- Changes are tracked per [Keep a Changelog](https://keepachangelog.com/) conventions once this repo has more than one skill worth versioning.

## Further reading

- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — Claude Platform docs
- [Skills API guide](https://platform.claude.com/docs/en/build-with-claude/skills-guide) — Claude Platform docs
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) — Claude Code docs
- [Claude Code plugins reference](https://code.claude.com/docs/en/plugins-reference)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) — Claude Help Center
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) — Claude Help Center
- [github.com/anthropics/skills](https://github.com/anthropics/skills) — official examples, template skill, plugin marketplace
- [agentskills.io](https://agentskills.io) — the open standard specification
- [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) — the `npx skills` cross-platform CLI

## License

MIT — see [`LICENSE`](./LICENSE).
