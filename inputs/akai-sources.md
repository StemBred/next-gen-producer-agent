# Where the official information is (read 2026-11-24, updated 2026-12-05)

> **Learner:** put this file in your `inputs` folder. **Agent:** check dates, and re-read a source before relying on it.

| What | Where |
|---|---|
| User guide 1.4.0, and the updater if you need to get to 1.4 | [Akai's MPC Sample downloads page](https://www.akaipro.com/downloads-and-support/downloads/?product=MPC%20Sample) |
| User guide 1.4.0 (RevA), direct link: the agent downloads it into `inputs/` at setup | [PDF at Akai](https://cdn.inmusicbrands.com/akai/sample/MPC%20Sample%20-%20User%20Guide%20-%20v1.4.0%20(RevA).pdf) |
| 1.4.0 updater, direct links (about 240 MB): the agent may download one if the learner wants; the learner runs it | [PC (.exe)](https://cdn.inmusicbrands.com/akai/sample/SP2311CSAM/MPC%20Sample%201.4.0%20Updater.exe) · [Mac (.app.zip)](https://cdn.inmusicbrands.com/akai/sample/SP2311CSAM/MPC%20Sample%201.4.0%20Updater.app.zip) |
| Akai's update steps | [How to update your MPC Sample](https://support.akaipro.com/en/support/solutions/articles/69000877649-mpc-sample-firmware-update) |
| 1.4.0 release notes | [PDF at Akai](https://cdn.inmusicbrands.com/akai/sample/MPC%20Sample%201.4.0%20Release%20Notes.pdf) |

**Getting to 1.4.** The learner does this, following Akai's steps, plugged into power. The agent may download the updater for the learner's computer from the links above, but never runs it. Akai's notes say the web updater may miss 1.4. Treat it as one-way: we haven't tested going back.

**1.4 in short** (from Akai's notes): custom Knob FX effects through the SDK, access over USB, screenshots, screen sharing, a usage monitor, and rendering Knob FX into a pad's sample. Scripts need Developer Mode, sit at the top of the card, and the MPC asks before running them. OS modifications based on 1.3 must be rebuilt for 1.4.

**Akai's MPC Plugin SDK** (official, MIT): https://github.com/inmusic-software/mpc-plugin-builder-sdk. For **sound effects** on the MPC Sample: effects only, 6 knob parameters, no plugin screen. Not for screen, button or startup features. Download it only when a feature needs it, into its own folder, and follow its own `AGENTS.md` there (it forbids system modification). **Reported by StemBred (2026-11-30):** Akai's example Stereo Delay, built with the SDK's own flags, came out byte-identical whether built on a PC, on GitHub's arm64 builders, or on the MPC Sample itself (about 4.5 minutes, with the MPC app running), and it played on a sequence.

**Akai's videos** (official, worth watching):
- *MPC Sample 1.4 Update | Walkthrough*: https://youtu.be/o71y_569CtE
- *MPC Sample 1.4 Update | Developer Enhancements*: https://youtu.be/0g5Hacwkqkg (shows an AI coding agent building a plugin with the SDK)

**open-mpc** (community, not Akai): https://github.com/open-mpc. A helpful map. Check its claims against Akai's documents and the device.
