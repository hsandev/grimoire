<div align="center">

<img src="./banner.svg" width="100%" alt="Grimoire. Security tools, written one at a time. Nothing is listed as built until it works.">

**[Bound](#bound)** &nbsp;/&nbsp; **[In the forge](#in-the-forge)** &nbsp;/&nbsp; **[Rules](#rules)** &nbsp;/&nbsp; **[Site](https://hsandev.vercel.app)**

</div>

Small security tools by [Hsan Ghorbel](https://github.com/hsandev), a telecommunications student who plays pwn and reverse engineering. Each one exists because I wanted to understand something, and building it was the way in.

## Bound

Finished and working.

| Tool | What it does | Made in | Source |
|---|---|---|---|
| **aur-check** | Checks every package on an Arch machine against the CVE tracker, then looks at the AUR ones for what no tracker covers: orphans, strangers, sudden arrivals | Bash | [Open](https://github.com/hsandev/dotfiles/blob/main/dot_local/bin/executable_aur-check) |
| **nta** | Opens a packet capture, rebuilds every flow, and names port scans, SYN floods and attack strings. Built by a team of four students | C | Not public yet |

## In the forge

Planned, in this order. **None of these is built yet.** Each gets its own folder here on the day it works.

| | Tool | What it will do | What it teaches |
|---|---|---|---|
| I | **omen** | Read the diff of an AUR package before you install it, and say what a stranger just changed | Supply chain attacks, static analysis |
| II | **marrow** | Open an ELF file: protections, dangerous calls, gadgets | Binary formats, exploit mitigations |
| III | **lure** | Let attackers into an SSH server that gives them nothing, and write down everything they try | Honeypots, attack data |
| IV | **possess** | Attack an AI agent with hidden instructions, and score how many it obeyed | Prompt injection, AI security |
| V | **wraith** | Watch processes with eBPF and report the strange ones | Linux kernel, detection |

## Rules

- A tool is done when it has a one-line install, tests, a README with real output, and a writeup of what was hard.
- These are for learning and defence. Point them only at machines you own, or have written permission to test.

<sub>Print: Utagawa Kuniyoshi, <i>Takiyasha the Witch and the Skeleton Spectre</i>, about 1844. Public domain.</sub>
