# First use: setting up the registry

Follow this when the registry doesn't exist, before doing anything else:

1. **Check what's installed.** Run `claude plugin list`, and look in `~/.claude/skills/` and the project's `.claude/skills/` for skills installed by hand. Only read at this stage.
2. **Ask what the user needs, then stop and wait for the answer.** Ask about:
   - their main goals and the apps or tools they rely on
   - how they pay for the model: a subscription, a pay-per-token API, or a local model, plus any budget or quota limits
   - the registry language
   - whether you may check their system specs with read-only commands

   Ask only for what they haven't already told you. Until they answer, don't open the skill they want reviewed, score anything, or suggest categories, even if their first message asks for a review.
3. **Check system specs, if the user allowed it.** Use read-only commands for their OS, for example:
   - Windows (PowerShell): `Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version`, `Get-CimInstance Win32_VideoController | Select-Object Name`, `Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory`
   - macOS: `sw_vers`, `sysctl -n hw.memsize`, `system_profiler SPDisplaysDataType`
   - Linux: `cat /etc/os-release`, `free -h`, `lspci | grep -iE 'vga|3d'`
   - Installed tools: `<tool> --version` for the tools the user named or their skills depend on

   On NVIDIA GPUs, `nvidia-smi --query-gpu=name,memory.total --format=csv` gives the video memory. Record only what affects which skills will work, such as the OS, GPU and video memory, RAM, and tool versions. Leave out serial numbers, usernames, hostnames, and personal paths.
4. **Propose a draft.** Suggest categories based on their goals and installed skills. List each installed skill with its category, purpose, and source, and flag it "Not checked". Write "unknown" if you can't find the source. Suggest a status only where the role is clear, and ask about the rest.
5. **Wait for approval.** Let the user correct the draft. Create the registry from `registry-template.md` in this skill's folder only after they agree.

If the user declines, continue with their request using the answers they gave, and don't create the file.

Setting up the registry doesn't include scoring, installing, or removing skills.
