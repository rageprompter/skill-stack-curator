# Installing and removing

Only after the user approves the specific action:

- Install just the parts the user needs, not the whole bundle.
- Use the method the agent documents, linked as the official source in your file in `references/agents/`. If there is none, copy the skill folder into the agent's skills folder. To remove a skill, use the agent's own removal method or delete only the folder you installed.
- Check an installer's accepted options in its source before passing flags. Some installers ignore unknown options without a warning.
- Skills that are synced from an account or managed by an app or marketplace: don't edit their folders. Ask the user to manage them where they were added.
- Don't edit other people's skills, because updates can overwrite the changes. Put usage limits in the agent's rules file instead, after showing the user the change.
- Never ask the user to paste an API key or other secret into the chat. If a skill needs one, tell them where to set it themselves, such as an environment variable or the tool's own login.
- After installing, confirm that the skill appears in a new session. A "loaded" status alone isn't enough.
- If the operating system or a security tool blocks a step, stop and report it. Don't change security settings.
- Update the registry, including the commit you reviewed. If the Primary changed, offer to update any related rules in the agent's rules file.
