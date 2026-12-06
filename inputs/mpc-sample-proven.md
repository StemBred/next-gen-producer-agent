# What StemBred's agent has proven on the MPC Sample (1.4)

> **Learner:** put this file in your `inputs` folder. It's what our agent learned the hard way, so yours doesn't start from zero. Your agent proves each item on *your* MPC before it relies on it.
> **Agent:** every item is **reported by StemBred**: proven on StemBred's own MPC Sample on **1.4.0.8**, unless it says otherwise. Label it "reported" until it works here, then "proven on the device". Add what *you* prove to the learner's own memories. Older 1.3 recipes found online (`/dev/fb0`, `autorun/autorun.json`, `autorun.check`) may not work on 1.4.

## Checking the version
1. With the MPC on its normal screen and connected by USB, `http://mpc-sample.local/version.json` (or `http://192.168.155.1/version.json`) returns the version. Only read that page. Never click or start an update there.

## Developer Mode (the learner turns it on)
2. **MIDI Config** (SHIFT + PAD 8), scroll to **Dev Enhancements (Beta)**, accept the warning (B3 = OK, per Akai's guide), then **Developer Mode**. Have the learner read Akai's warnings. Leave the other switches off unless a feature needs them.
3. It turns on SSH over USB at once: `ssh root@192.168.155.1`. Off = port closed.
4. **It accepted root with no password on our device**, though Akai's 1.4.0 guide says one is needed. So anything that can reach the MPC over its USB network has full control. Only use it on the learner's own computer.
5. It **stays on after a reboot**, even with the card out. Remind the learner to **turn it off when the session is over**.
6. The card is at `/media/<card name>` and is mounted `noexec`: copy programs to `/run` (memory, cleared at every reboot) before running them.
7. It's BusyBox: there is no `timeout` command, and `head -c` and `head -N` failed for us.
8. To run something that must finish even if the connection drops, start it with `systemd-run`.

## Drawing on the screen
9. The screen is **320 x 240**. **There is no `/dev/fb0` on 1.4.** Use Akai's own tool.
10. The working sequence, over SSH:
    - copy a **320 x 240 PNG (8-bit RGB)** to `/run`
    - run a script that sets a `trap` to **always** run `systemctl start ac50.service` on exit
    - `systemctl stop ac50.service` (the MPC app). **This closes the project: save first.**
    - `az0x-splashctl show-image --drop /run/logo.png`
    - `sleep` for as long as the logo should show, then exit (the trap restarts the app)
11. **Use only `show-image`.** The same splash service also contains code that writes firmware.
12. Restarting the app makes the MPC **ask again** about any `autorun.sh` on the card.

## Running a script at power-on (autorun)
13. Put `autorun.sh` at the **top of the card**. Developer Mode must be on (per Akai's release notes). No JSON or check file is needed.
14. At boot the MPC asks: "The drive ... contains an autorun script. Do you want to run it now?" **Yes = B1, No = B3.** No runs nothing.
15. Yes runs it as root, in `/`, with few environment variables. Set `PATH` yourself. Save it with **LF** line endings.
16. Only say Yes to a script the learner and you wrote. It has full control of the MPC.

## Working safely
17. Card out: no prompt, and none of our mods load. Developer Mode is an MPC setting, so it stays as it was.
18. Finding MIDI ports: use names ("Control Surface"), not numbers. The numbers can change between versions.

## When the MPC won't answer over USB
19. **Seen on ours several times (first on 2026-11-30, and after restarts on 2026-12-05):** the MPC showed up over USB, but its network came up **with no address**, so `192.168.155.1` didn't answer. The MPC's log said `usb0: Failed to configure DHCPv6 client: No medium found`. Our guess: it happens when the computer connects late, after the MPC has booted.
20. What worked for us: the MPC still answered on its **IPv6 link-local address** (`fe80::...`, found in the computer's neighbour table for the MPC's USB network adapter). Over SSH on that address, `ip addr add 192.168.155.1/28 dev usb0` put the normal address back, and we gave the computer `192.168.155.2/28` by hand. A reboot clears the MPC side.
21. **Try the simple fix first. It worked for us every time so far (2026-12-04, and twice on 2026-12-05, once right after a restart):** unplug the USB cable **at the MPC end**, wait a few seconds, plug it back in, then check `192.168.155.1` again. If that doesn't help, restarting the MPC with the computer already connected is a guess we haven't tested. Changing the computer's network settings is the learner's decision: ask first, and set it back to automatic afterwards.
22. Check the cable and the hub port before blaming the MPC: on ours, a hub moved to a different laptop port gave the same "no answer" symptom.

## Writing to the card
23. **We write to the card over USB** (Developer Mode on, MPC on its normal screen, nothing being saved), then `sync` and read the files back. SD Card mode isn't needed.
24. **Never mix the two ways.** On ours, the MPC side wrote to the card while the computer had it open in SD Card mode, and the card got corrupted (2026-11-06). One way at a time, always.
