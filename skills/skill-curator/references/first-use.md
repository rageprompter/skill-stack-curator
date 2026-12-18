# First use: setting up the registry

Follow this when the registry doesn't exist, before doing anything else:

1. **Check what's installed.** Use the method in your file in `references/agents/` to list installed skills and plugins, and look in the agent's skills folder and the project's skills folder. Only read at this stage. If you run in the cloud and can't see the user's computer, ask the user for the list.
2. **Ask what the user needs, then stop and wait for the answer.** Ask about:
   - their main goals and the apps or tools they rely on
   - how they pay for the model: a subscription, a pay-per-token API, or a local model, plus any budget or quota limits
   - the registry language
   - where to keep the registry. Suggest `skill-registry.md` next to the agent's skills folder, in its parent folder
   - whether you may check their system specs with read-only commands

   Ask only for what they haven't already told you. Until they answer, don't open the skill they want reviewed, score anything, or suggest categories, even if their first message asks for a review.
3. **Check system specs, if the user allowed it and you can run commands on their computer.** Use read-only commands for their OS, for example:
   - Windows (PowerShell): `Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version`, `Get-CimInstance Win32_VideoController | Select-Object Name`, `Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory`
   - macOS: `sw_vers`, `sysctl -n hw.memsize`, `system_profiler SPDisplaysDataType`
   - Linux: `cat /etc/os-release`, `free -h`, `lspci | grep -iE 'vga|3d'`
   - Installed tools: `<tool> --version` for the tools the user named or their skills depend on

   On NVIDIA GPUs, `nvidia-smi --query-gpu=name,memory.total --format=csv` gives the video memory. Record only what affects which skills will work, such as the OS, GPU and video memory, RAM, and tool versions. Leave out serial numbers, usernames, hostnames, and personal paths.
4. **Propose a draft.** Suggest categories based on their goals and installed skills. List each installed skill with its category, purpose, and source, and flag it "Not checked". Write "unknown" if you can't find the source. Suggest a status only where the role is clear, and ask about the rest.
5. **Wait for approval.** Let the user correct the draft. Create the registry from `registry-template.md` in this skill's folder, at the location they chose, only after they agree.

If the user declines, continue with their request using the answers they gave, and don't create the file.

Setting up the registry doesn't include scoring, installing, or removing skills.
