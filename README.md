# Skill Stack Curator

**Review agent skills before you install them: read, score, compare, then ask.**

An agent skill that helps you decide which skills are worth installing. It reads the files, scores them against a rubric, checks for overlap, and asks before changing anything.

> **Scores are estimates from reading files, not results from using the skill.**

## The problem

Skills are easy to add and hard to keep track of. Over time you can end up with:

- several skills that do the same job
- descriptions that compete for the same request
- hooks, downloads, or paid services you didn't notice
- no record of why you installed something

## How it works

Each review moves through five steps, and stops early when a skill clearly doesn't fit.

```mermaid
flowchart TD
    A[Read] --> B{Screen}
    B -- fails entry requirements --> X[Stop and report]
    B -- passes --> C[Score]
    C --> D[Compare]
    D --> E[Ask]
```

1. **Read:** clones the repo to a temporary folder and reads only the README and skill descriptions, without running any code.
2. **Screen:** checks the entry requirements. If the skill fails one or clearly duplicates one you have, it stops and reports why.
3. **Score:** reads the rest, through a lighter-model subagent when one is available, and rates four pillars with evidence from named files. Large files are searched rather than read whole.
4. **Compare:** looks for overlap with what you already have, and flags any third-party account or paid API it needs.
5. **Ask:** recommends a status and waits for your decision.

Decisions go into a Markdown registry that you own.

## Where it works

The same rubric runs in three kinds of setups, and each one can do a different amount.

```mermaid
flowchart TD
    R[Skill curator rubric] --> L[Local agents]
    R --> C[Chat apps]
    R --> S[Server bots]
    L --> L1[Check your system and install after your approval]
    C --> C1[Review only]
    S --> S1[Review and keep a registry per user]
```

- **Local agents** run on your computer, so they can check your system and install a skill once you approve. See [Install](#install).
- **Chat apps** can't run commands, so they only review. See the [chat-only prompt](prompts/chat-only.md).
- **Server bots** review and compare, and keep a separate registry for each user. See the [bot prompt](prompts/bot.md).

## Install

> **Tested so far only in Claude Code.** The other agents below follow the same open skill format, but this skill hasn't been run in them yet.

**With the skills CLI** (not tested yet; the CLI collects anonymous usage data unless you set `DO_NOT_TRACK=1`)

```bash
npx skills add rageprompter/skill-stack-curator
```

**By hand:** copy `skills/skill-curator/` into your agent's skills folder from the table below. For Claude Code on macOS, Linux, or Git Bash:

```bash
git clone https://github.com/rageprompter/skill-stack-curator.git
mkdir -p ~/.claude/skills
cp -r skill-stack-curator/skills/skill-curator ~/.claude/skills/
```

For Claude Code in Windows PowerShell:

```powershell
git clone https://github.com/rageprompter/skill-stack-curator.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skill-stack-curator\skills\skill-curator "$HOME\.claude\skills\"
```

If you already have a skill folder named `skill-curator`, move it first. Then start a new session.

### Agents

Each row comes from one or two official pages, checked on 2026-12-18. "Not verified" means those pages didn't say. The skill reads the matching file at the start of a session.

| Agent | Skills folder | Rules file | Check installed skills | Runs | Can check the user's computer | Official source |
|---|---|---|---|---|---|---|
| [Claude Code](skills/skill-curator/references/agents/claude-code.md) | `~/.claude/skills/`, project `.claude/skills/` | `CLAUDE.md` (`~/.claude/CLAUDE.md`, project `CLAUDE.md`) | `claude plugin list`, then list the skills folders | Local | Yes | [docs](https://code.claude.com/docs/en/skills) |
| [Codex](skills/skill-curator/references/agents/codex.md) | `~/.agents/skills/`, repo `.agents/skills/` | `AGENTS.md` (`~/.codex/AGENTS.md`, repo `AGENTS.md`) | `/skills` in the CLI | Local | Yes | [docs](https://developers.openai.com/codex/skills) |
| [Copilot](skills/skill-curator/references/agents/copilot.md) | `~/.copilot/skills/`, repo `.github/skills/` | Not verified | Not verified | Local (CLI, VS Code) and cloud (cloud agent) | Yes for local use, no for the cloud agent | [docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| [Cursor](skills/skill-curator/references/agents/cursor.md) | Project `.cursor/skills/`; user-level path not verified | Not verified | Type `/` in Agent chat | Local | Yes | [docs](https://cursor.com/docs/skills) |
| [Gemini CLI](skills/skill-curator/references/agents/gemini-cli.md) | `~/.gemini/skills/`, project `.gemini/skills/` (experimental, must be enabled) | `GEMINI.md` (`~/.gemini/GEMINI.md`, project `GEMINI.md`) | `/skills` or `gemini skills list` | Local | Yes | [docs](https://geminicli.com/docs/cli/skills/) |
| [Grok Bot](skills/skill-curator/references/agents/grok-bot.md) | Managed in the Grok Bot app, no local folder | Not verified | Type `/` in a Bot conversation | Cloud | No | [docs](https://docs.x.ai/grok-bot/skills-routines-and-automations) |
| [Grok Build](skills/skill-curator/references/agents/grok-build.md) | `~/.grok/skills/`, project `.grok/skills/` | `AGENTS.md`, project `.grok/rules/*.md` | Not verified | Local | Yes | [docs](https://docs.x.ai/build/features/skills-plugins-marketplaces) |
| [Hermes Agent](skills/skill-curator/references/agents/hermes-agent.md) | `~/.hermes/skills/` | Project `AGENTS.md` | `/skills` or `hermes skills` (exact listing syntax not verified) | Local | Yes | [docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) |
| [Muse](skills/skill-curator/references/agents/muse.md) | Unofficial: `skills/<name>/SKILL.md` via `read_skill`, or pasted into the chat | Unofficial: `CLAUDE.md` or `AGENTS.md` | Not verified | Not verified | Not verified | Unofficial only: [superpowers](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/references/muse-tools.md), [awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) |
| [OpenCode](skills/skill-curator/references/agents/opencode.md) | `~/.config/opencode/skills/`, project `.opencode/skills/` | Not verified | Not verified | Local | Yes | [docs](https://opencode.ai/docs/skills) |
| [Windsurf](skills/skill-curator/references/agents/windsurf.md) | `~/.codeium/windsurf/skills/`, workspace `.windsurf/skills/` | `.windsurf/rules/*.md`, `.windsurf/global_rules.md` | Not verified | Local | Yes | [docs](https://docs.windsurf.com/windsurf/cascade/skills) |

### Without a skills folder

- [Chat-only prompt](prompts/chat-only.md): for chat assistants that can't run commands. It reviews only.
- [Bot prompt](prompts/bot.md): for a bot on a server or in a chat app. It reviews, compares, and keeps a registry per user.

Optional: add the [rules file snippet](examples/claude-md-snippet.md), written for Claude Code's `CLAUDE.md`, to tell the agent when to use your curated skills.

### First use

If you don't have a registry yet, the skill will:

1. check which skills you already have installed
2. ask about your goals, tools, how you pay (subscription, pay-per-token API, or a local model), and where to keep the registry
3. with your permission, check your OS, GPU, RAM, and installed tools using read-only commands, recording only what matters for skills, with no serial numbers, usernames, or personal paths
4. draft categories and entries for you to correct
5. create the registry from the [template](skills/skill-curator/registry-template.md) once you approve, at the location you choose. The default is `skill-registry.md` next to your agent's skills folder

Your registry is built from your own needs. Nothing is preloaded from my stack.

Before a head-to-head test or an audit, the skill estimates the cost or quota it will use. It never asks you to paste an API key into the chat.

## Usage

Ask in plain language, or start with `/skill-curator`:

| Goal | Example |
|---|---|
| Review | `Review this skill: <repo link>` |
| Compare | `Compare <repo link> with the skill I use now` |
| Audit | `Audit one category of my skills` |
| Install | `Install the one you recommended` |
| Remove | `Remove the duplicate` |

The skill replies in your language. Registry entries use the language you choose.

## Rubric

Every review scores four pillars, weighted out of 100 points.

```mermaid
pie showData
    title Rubric weights (points)
    "Specificity" : 30
    "Verification" : 25
    "Triggering & token cost" : 25
    "Safety & maintenance" : 20
```

| Pillar | Points | Looks for |
|---|---|---|
| Specificity | 30 | Concrete commands, pitfalls, and edge cases |
| Verification | 25 | Scripts, tests, or steps that check the result |
| Triggering & token cost | 25 | Clear boundaries and references loaded only when needed |
| Safety & maintenance | 20 | Transparent behavior, a clear license, and recent upkeep |

**75-100:** good enough for Primary or Supporting · **60-74:** Reserve · **Below 60:** Rejected

These are suggestions. You make the final call.

## Statuses

A skill starts as Not checked, and moves only when a review or your approval moves it.

```mermaid
stateDiagram-v2
    direction LR
    NC: Not checked
    [*] --> NC
    NC --> Rejected: fails a requirement
    NC --> Duplicate: job already covered
    NC --> Reserve: passes review
    Reserve --> Supporting: installed with approval
    Reserve --> Replacement: wins head-to-head
    Replacement --> Primary: you approve
```

| Status | Meaning |
|---|---|
| Primary | Installed, and the default for its category |
| Supporting | Installed, and covers something the Primary doesn't |
| Reserve | Recorded but not active |
| Replacement | Beat the Primary in a head-to-head test |
| Duplicate | Its job is already covered |
| Rejected | Unsafe, unmaintained, or a poor fit |

Two flags can sit next to a status: **Not ready** (installed, but something it needs is missing) and **Not checked** (not reviewed yet).

For a sample setup, see [my stack](examples/my-stack.md). The skill doesn't use that file.

## Example review

> **This example is fictional.** The skills, files, and numbers are invented to show the format.

**paper-lantern-csv** cleans up messy CSV files before import.

| Pillar | Score | Evidence |
|---|---|---|
| Specificity | 22/30 | `SKILL.md` covers delimiters and encodings, but not quoted line breaks |
| Verification | 13/25 | `check_rows.py` compares row counts, but not cell values |
| Triggering & token cost | 19/25 | The description is clear, but a long reference file always loads |
| Safety & maintenance | 14/20 | MIT license and no hooks, but no changelog |
| **Total** | **68/100** | **Estimate from reading files** |

- **Stars:** 41
- **Last update:** 3 months ago
- **Status:** Reserve
- **Deciding reason:** it can't tell you when a cell value was changed by mistake.
- **Overlap:** partly covers the same job as `copper-kettle-tables`, the current Primary.
- **Worth installing when:** you often receive files with mixed encodings.
- **Not checked:** behavior on files over 1 GB.

Nothing was installed.

## Cost

These figures are rough estimates from file sizes, at about 4 characters per token. Your actual usage depends on the model, the repo, and the conversation.

| What | When it loads | Approximate tokens |
|---|---|---|
| Skill description | Every session | 70 |
| Core `SKILL.md` | When the skill is used | 1,500 |
| Your agent's file | Once per session | 100-150 |
| One other reference file | Only when its step comes up | 100-700 |

The cost of a review depends mostly on the repo being read. To keep it down, the skill:

- stops after the screen when a skill fails a requirement or is a clear duplicate
- hands the reading to a lighter-model subagent when available, so only a short summary with evidence reaches the main session (the subagent still uses your quota)
- searches large files instead of reading them whole
- reads only the registry rows for the relevant category
- records the reviewed commit and skips repos that haven't changed

## Limitations

- **Scores are judgment calls.** Different models or runs may score the same skill differently.
- **It isn't a security audit.** Reading files can miss malicious or unsafe behavior.
- **Large packages are sampled.** The report should list what was skipped.
- **Approval is an instruction, not a technical lock.** Keep Claude Code's permission prompts on.
- **The skill hasn't been benchmarked.** There is no measured evidence yet that it leads to better choices.
- **Tested only in Claude Code.** The agent table and the two prompts haven't been tried in other agents or apps.

## Contributing

Issues and pull requests are welcome. Please write in English, link to other people's skills instead of copying them, and include evidence for any claim about quality.

## License

[MIT](LICENSE)
