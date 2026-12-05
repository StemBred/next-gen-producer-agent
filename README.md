# Next-Gen Producer Agent

**Build your own coding agent that's an expert on *your* MPC.**

This is the starter kit for the StemBred series *Hello World: Make Your Own MPC Mods*. You set up a coding agent, it learns your Akai MPC Sample, and together you make the MPC do new things, one small feature at a time, in plain language. You stay the producer: you direct and approve, your agent builds, tests and reports back.

## 📺 Start with the video
- **Part 1: Get your primary agent set up**: *video link coming soon*

## What you need
- **A computer** (Windows, Mac or Linux) and a **Claude Pro** plan (or higher).
- **Claude Code**, installed and logged in. **We're starting with Claude Code:** [Claude Code quickstart](https://code.claude.com/docs/en/quickstart). Log in with your plan. If your computer has an `ANTHROPIC_API_KEY` set, Claude Code can bill that instead, so check with `/status`.
- **An MPC Sample on 1.4.** Not on 1.4 yet? Your agent offers to download Akai's updater for you, or get it yourself from [Akai's MPC Sample downloads page](https://www.akaipro.com/downloads-and-support/downloads/?product=MPC%20Sample). Either way, **you** run it, following [Akai's update steps](https://support.akaipro.com/en/support/solutions/articles/69000877649-mpc-sample-firmware-update). Updating your MPC is your call.
- **Developer Mode turned on** before you start: **MIDI Config** (SHIFT + PAD 8) → **Dev Enhancements (Beta)** → read Akai's warning → **Developer Mode** on.
- **A USB-C cable that carries data**, not just charge.
- *For later parts:* a spare SD card you can erase. Your first feature doesn't touch the card.

## Set up (2 minutes)
1. **Make one folder for your agent**, for example `My-MPC-Agent`. This is your agent's home.
2. **Want a backup?** Put the folder inside OneDrive, Google Drive or iCloud Drive, and keep it **available offline**, so the files are always on your computer:
   - OneDrive: right-click the folder → **Always keep on this device**
   - Google Drive (desktop app): right-click → **Available offline**
   - iCloud Drive: right-click → **Keep Downloaded**
3. **Download the starter kit** into that folder: **[My-MPC-Agent.zip](https://github.com/StemBred/next-gen-producer-agent/releases/latest/download/My-MPC-Agent.zip)**, and unzip it there (or let your agent do it in step 6). Your agent downloads **Akai's user guide** (PDF) from Akai's site for you, so you don't need to.

Once unzipped, your folder has:
```
My-MPC-Agent/                 ← your folder
├─ seed.md                    ← turns a fresh agent into your MPC agent
└─ inputs/
    ├─ MPC Sample user guide (PDF)   ← your agent downloads it from Akai
    ├─ mpc-sample-proven.md   ← what our agent already proved, so yours doesn't start from zero
    └─ akai-sources.md        ← official links and 1.4 notes
```
4. **Plug in your MPC** with the data cable, on its normal screen (**not in SD Card mode**).
5. **Start Claude Code in your folder**: open a terminal in the folder that has `seed.md` (or the zip) and type `claude`. Always start it from this same folder, so your agent finds its rules and memories every time.
6. Tell it:

> Unzip My-MPC-Agent.zip here. Then read seed.md. You're my MPC agent now. Set yourself up.

(Already unzipped? Leave out the first sentence.)

Your agent downloads Akai's user guide, builds out the rest of the folder with you, checks your MPC, and then you're ready for your first feature. Talk to it in your own words.

## The idea
- **You describe, your agent builds.** Your agent researches, shows you a plan, and builds and tests it once you approve.
- **Layer by layer, like a beat.** Part 1 makes small changes to the MPC's **stock** software. A reboot always brings back stock.
- **Your agent grows with you.** Its rules, memories and features live in your project folder. Every session picks up where the last one stopped.
- **Open prompt, roll your own.** The goal is that you build *your* ideas.

## Official sources
- Akai: [MPC Sample downloads](https://www.akaipro.com/downloads-and-support/downloads/?product=MPC%20Sample) · [1.4.0 release notes](https://cdn.inmusicbrands.com/akai/sample/MPC%20Sample%201.4.0%20Release%20Notes.pdf) · [MPC Plugin SDK](https://github.com/inmusic-software/mpc-plugin-builder-sdk)
- Akai's videos: [1.4 Walkthrough](https://youtu.be/o71y_569CtE) · [1.4 Developer Enhancements](https://youtu.be/0g5Hacwkqkg)
- Community: [open-mpc](https://github.com/open-mpc), an open-source (MIT) map of how MPC devices work. Helpful, not official, so your agent checks its claims.

## Safety
- This series starts from MPC Sample **1.4**. Treat the update as one-way: we haven't tested going back.
- **Developer Mode gives full control of your MPC over USB, and it accepted a login with no password on ours.** Use it only on your own computer, and turn it off when you're done. It stays on through a reboot.
- What we try live runs from memory, so a restart clears it. Mods you keep (later parts) load from the SD card: power off and remove it, and none of them load.
- Back up your projects and your card before experimenting. You use this at your own risk.

---
StemBred is an independent creator. This project is **not affiliated with, endorsed by, or supported by Akai Professional or inMusic.** MPC and MPC Sample are trademarks of their respective owners.

License: [MIT](LICENSE)
