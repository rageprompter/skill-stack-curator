# Installing and removing

Only after the user approves the specific action:

- Install just the parts the user needs, not the whole bundle.
- For plugins, run `claude plugin marketplace add <owner/repo>`, then `claude plugin install <plugin>@<marketplace>`. To remove one, run `claude plugin uninstall <plugin>`.
- Check an installer's accepted options in its source before passing flags. Some installers ignore unknown options without a warning.
- Plugins marked `@synced` come from the user's Claude account. Don't edit their folders. Ask the user to manage them from the Claude app.
- Don't edit other people's skills, because updates can overwrite the changes. Put usage limits in the user's `CLAUDE.md` instead, after showing them the change.
- Never ask the user to paste an API key or other secret into the chat. If a skill needs one, tell them where to set it themselves, such as an environment variable or the tool's own login.
- After installing, confirm that the skill appears in a new session. A "loaded" status alone isn't enough.
- If the operating system or a security tool blocks a step, stop and report it. Don't change security settings.
- Update the registry, including the commit you reviewed. If the Primary changed, offer to update any related rules in `CLAUDE.md`.
