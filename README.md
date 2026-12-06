<div align="center">

<img src="banner.svg" alt="Anish, self-taught builder of automation and Windows tooling" width="100%"/>

<img src="stack.svg" alt="Skills scrolling past in two lanes: Python, PowerShell, Windows internals, Git, Linux, SQLite, FFmpeg, pywebview, LiteLLM, Claude Code" width="100%"/>

</div>

<img src="hd-flow.svg" alt="Flow" width="100%"/>

A Windows optimizer that checks your hardware first, then only applies tweaks that make sense for your machine. Click the demo to open the repo.

<a href="https://github.com/Anish-132/Flow-Win-Opt"><img src="flow.svg" alt="Live demo of Flow: hardware fingerprint, restore point, a cursor flipping gated tweaks on" width="100%"/></a>

<details>
<summary><b>What Flow actually does</b> (click to open)</summary>

<br>

- Fingerprints CPU, RAM, disk type and GPU before touching anything
- 200+ researched tweaks, gated by OS and hardware
- Restore point first, every change logged and revertible
- Background daemon that runs safe daily cleans and blocks tweaks that keep failing
- Python, PowerShell, pywebview. MIT, no longer maintained: [Anish-132/Flow-Win-Opt](https://github.com/Anish-132/Flow-Win-Opt)

</details>

<img src="hd-claudebridged.svg" alt="ClaudeBridged" width="100%"/>

Run Claude Code on free NVIDIA NIM and OpenRouter models, on Windows. One command, and you pick a permanent install or a temporary one that lives in a single folder. Click the card to open the repo.

<a href="https://github.com/Anish-132/ClaudecodeBridged"><img src="claudebridged.svg" alt="ClaudeBridged: install permanently or run temporarily from one Desktop folder, with checked downloads" width="100%"/></a>

<details>
<summary><b>What ClaudeBridged actually does</b> (click to open)</summary>

<br>

- One command downloads the newest release and checks its SHA256 before running anything
- Install mode is per Windows user with no admin rights and adds a `cc` command. Temporary mode installs nothing: one Desktop folder with its own key store, delete it to remove everything
- Starts a local LiteLLM bridge on 127.0.0.1 for one session and stops it when Claude Code exits. Does not edit Claude Code's settings
- Keys are typed hidden, tested against the provider before they are saved, and stored encrypted for the Windows user (DPAPI)
- PowerShell and LiteLLM. MIT, unofficial, not made or endorsed by Anthropic: [Anish-132/ClaudecodeBridged](https://github.com/Anish-132/ClaudecodeBridged)

</details>
<img src="stats.svg" alt="Bars morphing from before to after: 2.85 GiB to 475 KB, 1 model to 21 combos, blind tweaks to 200+ gated" width="100%"/>

<img src="hd-how.svg" alt="How I work" width="100%"/>

<details>
<summary><b>Measure first</b></summary>

<br>

Flow fingerprints the hardware before it changes anything. I do the same with bugs: run a probe, read the real output, then fix the cause instead of the symptom.

</details>

<details>
<summary><b>Everything reversible</b></summary>

<br>

Restore point first, every change logged. If I can't undo it, I don't ship it.

</details>

<details>
<summary><b>Agent reports are claims, not evidence</b></summary>

<br>

After an unattended Claude Code session reported its own fixes, I diffed it. Files it called unchanged had changed. I audit before I trust.

</details>

<img src="hd-lab.svg" alt="The lab" width="100%"/>

Two laptops, one cable, no router. The HP 15 Notebook was a disposable agent sandbox with key-only SSH and no sudo, and it came back from every power cut until its failing HDD finally gave out. This is a tribute to it. The ASUS is still here, and so is the cable.

<img src="homelab.svg" alt="Tribute to the HP 15 Notebook: its heartbeat flatlines, a candle is lit, and the ASUS keeps running" width="100%"/>

<details>
<summary><b>How the HP came back from a power cut</b></summary>

<br>

1. Mains drops
2. HP shuts down cleanly after a 25 second grace period
3. It leaves a flag file on the ASUS
4. Mains returns
5. The ASUS sends a Wake-on-LAN packet
6. HP boots and the flag clears

</details>

<img src="hd-contact.svg" alt="Contact" width="100%"/>

[![GitHub](https://img.shields.io/badge/GitHub-Anish--132-100d1f?style=for-the-badge&logo=github&logoColor=9d7bff)](https://github.com/Anish-132)
[![Email](https://img.shields.io/badge/Email-Poudelanish051@gmail.com-100d1f?style=for-the-badge&logo=gmail&logoColor=ff4fd8)](mailto:Poudelanish051@gmail.com)
