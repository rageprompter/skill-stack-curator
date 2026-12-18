# Skill Stack Curator

A Claude Code skill that helps you decide which agent skills are worth installing. It reads the files, scores them against a rubric, checks for overlap, and asks before changing anything.

> **Scores are estimates from reading files, not results from using the skill.**

## The problem

Skills are easy to add and hard to keep track of. Over time you can end up with:

- several skills that do the same job
- descriptions that compete for the same request
- hooks, downloads, or paid services you didn't notice
- no record of why you installed something

## How it works

1. **Screen:** clones the repo to a temporary folder and reads only the README and skill descriptions. If the skill fails a requirement or clearly duplicates one you have, it stops there.
2. **Read:** reviews the rest without running any code, through a lighter-model subagent when one is available. Large files are searched rather than read whole.
3. **Score:** rates four pillars, with evidence from named files, and flags skills that need a third-party account or paid API
4. **Compare:** looks for overlap with what you already have
5. **Ask:** recommends a status and waits for your decision

Decisions go into a Markdown registry that you own.

## Install

You need [Claude Code](https://claude.com/claude-code) and Git.

**macOS, Linux, or Git Bash**

```bash
git clone https://github.com/rageprompter/skill-stack-curator.git
mkdir -p ~/.claude/skills
cp -r skill-stack-curator/skills/skill-curator ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone https://github.com/rageprompter/skill-stack-curator.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skill-stack-curator\skills\skill-curator "$HOME\.claude\skills\"
```

If you already have a skill folder named `skill-curator`, move it first. Then start a new Claude Code session.

Optional: add the [CLAUDE.md snippet](examples/claude-md-snippet.md) to tell Claude when to use your curated skills.

### First use

If you don't have a registry yet, the skill will:

1. check which skills you already have installed
2. ask about your goals, tools, and how you pay (subscription, pay-per-token API, or a local model)
3. with your permission, check your OS, GPU, RAM, and installed tools using read-only commands, recording only what matters for skills, with no serial numbers, usernames, or personal paths
4. draft categories and entries for you to correct
5. create `~/.claude/skill-registry.md` from the [template](skills/skill-curator/registry-template.md) once you approve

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

| Pillar | Points | Looks for |
|---|---|---|
| Specificity | 30 | Concrete commands, pitfalls, and edge cases |
| Verification | 25 | Scripts, tests, or steps that check the result |
| Triggering & token cost | 25 | Clear boundaries and references loaded only when needed |
| Safety & maintenance | 20 | Transparent behavior, a clear license, and recent upkeep |

**75-100:** good enough for Primary or Supporting · **60-74:** Reserve · **Below 60:** Rejected

These are suggestions. You make the final call.

## Statuses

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
| Core `SKILL.md` | When the skill is used | 1,400 |
| One reference file | Only when its step comes up | 100-600 |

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
- **It's written for Claude Code.** Other agents haven't been tested.

## Contributing

Issues and pull requests are welcome. Please write in English, link to other people's skills instead of copying them, and include evidence for any claim about quality.

## License

[MIT](LICENSE)
