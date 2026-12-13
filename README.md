# macsimize

Turn a Mac into an always-on, [Tailnet](https://tailscale.com)-reachable server — then flip it back to a normal laptop with one command.

If you have a macOS machine you want to **act like a server** — and especially a **laptop** you want to leave running headless without it going to sleep or dropping off the network — this makes it behave like one. It stays awake (even with the lid shut), stays reachable over your private tailnet, and your remote sessions survive disconnects. Small, reversible, no OS wipe. Works on a spare MacBook today and a Mac mini later.

What you run the server *for* is up to you — see [Suggested setup](#suggested-setup) for the agentic-coding stack it was originally built for.

## Quick start

Install the `macsimize` command, then run setup:

```sh
curl -fsSL https://raw.githubusercontent.com/jaxondk/macsimize/main/install.sh | bash
macsimize setup            # installs + configures everything, asks a few preference questions
macsimize setup --dry-run  # or: see exactly what it would do, change nothing
macsimize setup --yes      # or: take the recommended default for every prompt
```

The installer only puts the `macsimize` command on your PATH (into `~/.local/share/macsimize`, linked from `~/.local/bin`) — it changes no power or network settings. All of `macsimize setup`'s work happens later, when you run it and approve each step. Prefer to read before you pipe? Clone instead:

```sh
git clone https://github.com/jaxondk/macsimize ~/src/macsimize
~/src/macsimize/bin/macsimize setup
```

**Updating:** run `macsimize update` (or re-run the same `curl … | bash` one-liner). It installs the latest release and keeps your mode and saved power settings. If you've installed the boot agent, the installer points it at the new copy too.

`macsimize setup` is turnkey: it installs and configures **Tailscale** (private address + SSH), installs **mosh** (resilient mobile sessions), enables **Remote Login**, asks about a couple of reboot-related preferences (below), flips the machine into server mode, and optionally installs a boot agent that re-asserts that mode after every reboot. Anything it can't do for you (a browser login, one GUI approval, a sudo grant) it prints at the end as a numbered checklist.

## Expected behavior

Once in server mode **on AC power**, the machine stays awake and reachable while you:

- **lock the screen**, let the **display sleep / turn off**, or **close the lid** (true clamshell — no external display needed).

Power and reboots:

- **Plugged in (AC):** never sleeps — that's the point. Most settings are applied with `pmset -c` (**AC only**).
- **On battery (unplugged):** ⚠️ **server mode keeps the machine awake on battery too.** The lid-closed-stay-awake flag (`disablesleep` / `SleepDisabled`) is **global in macOS** — it can't be scoped to AC, so `pmset -c` doesn't confine it. An unplugged laptop left in server mode (especially lid-shut in a bag) stays fully awake, runs the battery down, and heats up until macOS's critical-battery failsafe finally hibernates it near empty. **Flip to `bin/macsimize laptop` before you unplug and stash it** — that clears the flag so it sleeps like a normal laptop. (While plugged in, the battery still acts as a built-in UPS against brief power blips — part of why a laptop makes a forgiving server; a Mac mini has no battery, see the mini playbook.)
- **After a reboot:** the box powers back on and the boot agent re-applies whichever mode you were last in (server stays server). **But** if FileVault is on, it waits at the unlock screen until someone types the password — SSH and daemons don't start until then. For a *planned* reboot that comes back reachable without a keyboard: `sudo fdesetup authrestart`.

What it does **not** do: it won't turn your display on, and won't change SSH, FileVault, or network settings beyond what you choose during setup. It does **not** currently keep server mode from running the battery down when unplugged — that's a known limitation (a power-source-aware toggle is the planned fix); for now, flip to laptop mode before going unplugged and mobile.

## Preferences you choose at setup

A few things are personal-taste trade-offs between security and convenience, so `setup` asks instead of deciding for you (`--yes` takes the recommended default for each):

- **Disable automatic macOS updates** *(default: yes)* — auto-installed OS updates reboot the machine, which is the main cause of a surprise reboot that then stalls at the FileVault unlock screen. Security "rapid response" updates don't reboot and stay on.
- **FileVault** *(default: keep as-is; recommended ON for a laptop)* — ON means the disk is encrypted but a reboot needs a manual unlock; OFF means genuinely unattended reboots but an unencrypted boot disk. `setup` explains the trade-off and, because flipping it re-encrypts the whole disk, **prints the command** rather than doing it for you.
- **Boot re-assert agent** *(default: yes)* — a user-level LaunchAgent (no sudo) that re-applies your mode after every reboot/update, so you don't drift out of server mode.

## What this repo does — and what it doesn't

This repo is **only about making a machine behave like a server**. It is intentionally narrow, and it stands alone — you get a reachable, always-on box with no dev tools yet.

| ✅ This repo owns | ❌ Not this repo (your dotfiles own it) |
|---|---|
| Stay awake / lid-closed / survive reboots (`pmset`, caffeinate, boot re-assert) | Packages, Homebrew, shell, editors |
| Reachability: Tailscale server config, SSH, `mosh-server` | git identity, agent config (Claude Code etc.) |
| The reversible `server` ⇄ `laptop` toggle | Your terminal multiplexer of choice (tmux / herdr / phux) |
| Portability to a Mac mini | Anything about *what you do once you're connected* |

Where something straddles the line (Tailscale, mosh), this repo owns the **server-side configuration** and installs the binary if it's missing, so a clone-and-run works on a bare Mac. If your dotfiles already installed it, `setup` just detects it and moves on.

## Suggested setup

Your server can run anything — a build box, a home service, a media job. My main use case in this setup, though, is **agentic coding you drive from your phone**: kick off a long Claude Code / Codex / agent run on a machine you own, walk away, and check in, answer its prompts, and steer it from anywhere — sessions that survive disconnects.

For that, three pieces fit together:

1. **this repo** → the machine stays on and reachable.
2. **a dotfiles repo** → your dev environment (packages, shell, editors, agents). Use something like [chezmoi](https://chezmoi.io); drive persistent sessions with a multiplexer like [herdr](https://github.com/steveyegge/herdr) or phux so agents keep running after you disconnect. Example: [github.com/jaxondk/dotfiles](https://github.com/jaxondk/dotfiles).
3. **a mobile client** → [**Moshi**](https://getmoshi.app) ([App Store](https://apps.apple.com/app/id6757859949)) is purpose-built for this: a phone terminal for long-running coding agents on your own machine, with an approvals inbox and push notifications. It connects over the tailnet using the **mosh** transport this repo installs. (Any mosh/SSH client works — e.g. [Blink](https://blink.sh) — Moshi is just the most on-point for agent workflows. If you use Moshi's agent inbox, also install its `moshi-hook` on the host per [their docs](https://getmoshi.app/docs/introduction).).

## Commands

```sh
bin/macsimize server    # stay awake (even lid-closed), keep-awake guard, remember the mode
bin/macsimize laptop    # restore your original sleep/battery behavior
bin/macsimize toggle    # flip to whichever mode you're not in
bin/macsimize status    # what mode am I in?  (read-only, no sudo)
macsimize update        # update to the latest release (keeps your mode + settings)
macsimize --version     # which release is installed
```

`macsimize setup` runs the full first-time setup; `macsimize server` / `macsimize laptop` is the day-to-day toggle once reachability is configured.

## How it works

Server mode, on AC power only:

- A `pmset` profile that prevents sleep — including **lid-closed** (`disablesleep`) — keeps disk/network awake and enables power-on-after-failure. Note: the `sleep`/`disksleep`/etc. keys are set **AC-only** (`pmset -c`), but `disablesleep` is a **global** macOS flag (`SleepDisabled`) that can't be scoped to a power source, so it keeps the machine awake on battery too (see Expected behavior).
- A user-level `caffeinate` LaunchAgent as a second keep-awake guard (no sudo).
- The chosen mode is recorded in `~/.local/state/macsimize/desired-mode` (outside the install, so updates keep it); a boot LaunchAgent re-applies *that* mode on every boot, so a reboot or a macOS update that resets `pmset` doesn't drift you out of the mode you were in.

The only privileged actions are `pmset` and (if you opt in) the auto-update toggle. FileVault is never changed automatically.

## Safe & reversible

- Your original power settings are snapshotted (to `~/.local/state/macsimize/`) before any change; `bin/macsimize laptop` restores them exactly.
- Every script has a `--dry-run` (prints commands, changes nothing) and a read-only `status` / `--check`.
- To undo everything:

  ```sh
  bin/macsimize laptop
  bin/macsimize boot-agent remove
  sudo rm /etc/sudoers.d/macsimize-pmset   # if you installed the grant
  ```

## Portability

The repo *is* the portability story — clone it on another Mac and run `bin/macsimize setup`. It detects laptop vs desktop (e.g. a Mac mini) and applies the right profile. See [`docs/mac-mini-playbook.md`](docs/mac-mini-playbook.md) for the mini's extra bits (power-failure restart, FileVault trade-offs).

More detail: [`docs/PLAN.md`](docs/PLAN.md) (design + decisions), [`docs/PROGRESS.md`](docs/PROGRESS.md) (build log), [`docs/go-live-runbook.md`](docs/go-live-runbook.md) (the human-gated steps).

## Contributing

Heads up: this was built for one person's setup, so it is **not** written to be highly general yet — some things still assume specifics (a few macOS-version behaviors, Apple-Silicon-leaning power settings, Homebrew for installs). That's exactly where help is most valuable: **if you hit a spot that assumes something specific to its author's machine, please open an issue or PR to make it more general** (parameterize it, detect it, document it). Smallest useful contribution: point at the line that wouldn't work on your machine and say why.
