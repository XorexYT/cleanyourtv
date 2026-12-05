# AGENTS.md

Instructions for coding agents (Claude Code, Codex, Gemini CLI, Cursor, Copilot and others) working in
this repository. People should start with [README.md](README.md); this file repeats
the rules in the form an agent needs.

## First: which job are you doing?

| You were asked to | Do this |
|---|---|
| Clean up a TV: debloat it, install the launcher, push a theme | Read [PROMPT.md](PROMPT.md) and follow it exactly, on the real TV. Use the tools in `tools/` and the launcher in `launcher/` rather than writing new ones; the only file you need to change is `launcher/app/src/main/res/values/config.xml`, or a theme's `config.json`, for this TV. Do not edit the repo's docs, tests or other code, and do not open issues or pull requests unless the person asks you to. |
| Change this repo: a TV list, a fix, a translation, a theme, docs | Skip the next section and read on from [Repo map](#repo-map). |

### Cleaning a TV: the rules that are not negotiable

[PROMPT.md](PROMPT.md) is the procedure. Its safety rules, in brief:

- **Disable, never uninstall.** `pm disable-user --user 0`, one package per shell call. No
  `pm uninstall`, no root, nothing flashed. Every step must be undone by `tools/restore.sh`.
- **Back up first.** Package list, disabled list, `getprop` and settings into `backup/` before the first
  change. `tools/disable.sh` also writes its own record in `~/.cleanyourtv/`; keep the list you applied.
- **Leave alone what the TV needs to work:** the TV app and input services behind HDMI and the tuner,
  the input/source menu, remote and Bluetooth pairing, the on-screen keyboard, Play Store and Play
  Services. When a package name says nothing, read `dumpsys package <name>`, then ask.
- **Never disable Android's core packages:** the permission controller, package installer, ext
  services/shared and module metadata (`com.android.*` and `com.google.android.*`),
  `com.google.android.overlay.modules*`, `com.android.providers.*` (calendar, contacts, user dictionary
  and blocked numbers aside), `com.android.systemui`, `com.android.shell`, `com.android.phone`,
  `com.android.settings`, `com.android.tv.settings`, `android`. Without them Android may not boot (#884);
  `tools/disable.sh`, `disable.ps1` and `check.py --fix` refuse such a list, with no override.
- **Never start a factory or test package** (`com.cvte.tv.hkcfac`, `mediatek.factorymenu.ui` and the like),
  not even to look. On some boards that flips a factory-mode flag the shell cannot undo.
- **Keep the Home guard.** The stock launcher is disabled only after the new launcher is installed and
  confirmed as Home (`dumpsys activity activities | grep mFocusedApp`). On Google TV, check
  `dumpsys wifi | grep -o 'cname=[^ ]*'` before disabling setupwraith: if it owns the saved Wi-Fi
  network, disabling it takes the TV off Wi-Fi and ADB. `tools/disable.sh` and
  `launcher/build-and-install.sh` already enforce this. Use `FORCE_HOME=1` or `FORCE_SETUPWRAITH=1` only in
  the situation the script's own message describes, and only with the person's agreement.
  - On a CVTE board (any `com.cvte.*` package), leave its stock launcher (`com.cvte.tv.launcher.*`) enabled
    unless the `examples/` folder for that exact board disables it. Make the new launcher Home with
    `cmd package set-home-activity`, reboot once, and confirm Home and ADB come back before anything else.
    Don't enable a remote-key helper in the same pass: a JVC set hung on its boot animation with ADB gone
    after both were done before one reboot (#741).
- **Ask before anything the family uses.** Streaming apps, the voice assistant, Chromecast, Miracast and
  the firmware updater go into one checklist question; disable only what the person does not tick.
- **Disable in small batches** and screenshot between them (`tools/tv.py --screenshot shots/01.png`).
  Live TV, HDMI and some streaming apps give empty screenshots; that is the TV, not damage.
- **An injected key is not proof** for a remote button that goes through an accessibility helper: ask the
  person to press the real button. `am force-stop com.gathin.tvhome` switches those helpers off.
- **Close ADB afterwards.** USB debugging and Network/ADB debugging off, authorisations revoked, reboot,
  then `tools/adb-closed.py <tv ip>` must report the port closed. Port 5555 is plaintext.
- **Stop and say so** when the TV refuses: `pm disable-user` refused for every package, a sideload that
  fails verification, or an SDK below the launcher's `minSdk` 26. Do not retry in a loop, and do not lower
  `minSdk` or hand over an APK built elsewhere. The one exception in this fork: the Xorex's Home release APK from
  https://github.com/XorexYT/xorex-home/releases, installed with `APK=<file> launcher/build-and-install.sh`.

The person's backups (`backup/`), screenshots (`shots/`), notes (`work/`) and the ADB key
(`tools/adbkey/`) are listed in `.gitignore` and must never be committed. If the person wants to
share their TV's list afterwards, follow [`docs/workflows/tv-list.md`](docs/workflows/tv-list.md).

## Repo map

| Path | What it is |
|---|---|
| `PROMPT.md` | The procedure the agent follows on a real TV. Safety rules live here. |
| `README.md` | The short front page: what this fork is, the agent prompt, the launcher-only steps, undo. |
| `SECURITY.md`, `CODE_OF_CONDUCT.md` | Private vulnerability reporting; the rule against publishing device identifiers, Wi-Fi names and IPs. |
| `examples/` | One folder per tested TV model: `debloat.txt`, `tv.json`, sometimes a `README.md` and a `config.json`. Indexed in `examples/README.md`. |
| `docs/` | `docs/TROUBLESHOOTING.md`, the module-card contract (`docs/modules.md`), `docs/devices/` for models with notes but no tested list, and the [workflows](#workflows). |
| `launcher/` | Xorex's Home: package `com.xorex.home` (Java namespace `com.gathin.tvhome`), plain Java, AndroidX RecyclerView and DynamicAnimation, `minSdk` 26. Its release APK is at https://github.com/XorexYT/xorex-home/releases. |
| `themes/` | One folder per theme: `config.json` and optional wallpapers. Keys are documented in `themes/README.md`. |
| `tools/` | The ADB client (`tv.py`) and the scripts. Shell scripts have PowerShell twins. Each script's usage is in its first lines, and the larger ones have a guide beside them (`tools/*.md`): read it before running the script. The launcher tools take `LAUNCHER_PKG` (default `com.xorex.home`). |
| `tests/` | Python `unittest` suite: list format, themes, the Home guard and the tools against fake TVs. |
| `.github/workflows/ci.yml` | Tests, launcher build, APK size gate. |

## Workflows

Step-by-step methods in `docs/workflows/`. Read the one that fits before you start; each opens with when to
use it and ends with the check to run.

- [`tv-list.md`](docs/workflows/tv-list.md): add a tested TV's debloat list with its `tv.json`, or update one.
- [`launcher-switch.md`](docs/workflows/launcher-switch.md): add an off-by-default launcher switch, within the size gate.
- [`translation.md`](docs/workflows/translation.md): add a launcher language, or fill strings missing from one.
- [`theme.md`](docs/workflows/theme.md): add a theme from existing keys.
- [`docs-notes.md`](docs/workflows/docs-notes.md): add a troubleshooting entry or a `PROMPT.md` fix, keeping pinned facts.
- [`perf-ab.md`](docs/workflows/perf-ab.md): an optional check of a launcher change for performance regressions with
  `tools/bench.py`.

## Before committing a change

| Check | Command or rule |
|---|---|
| Tests | `python3 -m unittest discover -s tests -v` after `python3 -m venv tools/venv` and `tools/venv/bin/pip install -r tools/requirements.txt`. On Windows the suites that drive `tools/*.sh` report as skipped: they need a POSIX shell. |
| Launcher, if you touched `launcher/` | JDK 17, Android SDK platform 34, build-tools 34.0.0. In `launcher/`: `./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease`. Lint must stay at zero errors. |
| Real TV | Launcher changes are verified on a real TV: `tools/tv.py --screenshot shots/after.png DPAD_DOWN`. D-pad from every edge. A button handled by an accessibility helper needs a press on the real remote (`docs/TROUBLESHOOTING.md`). |

## Hard rules

- **No prebuilt APKs or binaries** in the tree. Release APKs go on GitHub Releases of `XorexYT/xorex-home`.
- **No uninstalling.** No `pm uninstall` in a list or a script. `pm hide` or `pm block` only with the matching
  undo written in the list header.
- **No analytics, telemetry or ads in the launcher.** Its only network use is the weather (Open-Meteo) and the
  optional phone-upload page on the local network. It targets TVs with 1 GB of RAM.
- **Keep the safety rules** in `PROMPT.md` and the Home guard and other checks in `tools/disable.sh`,
  `tools/check.py` and `launcher/build-and-install.sh`, and the list of packages the TV needs.
- **No changing a default for every TV** without a reason. New behaviour is off until a theme or `config.xml` turns it on.
- **Firmware updaters are better left enabled** (commented out in the list); a list that disables one says why.
- **No secrets or identifiers** in commits, lists or screenshots: no IP addresses, Wi-Fi names, account emails,
  serial numbers, Android IDs, MAC addresses or ADB keys. Use `<tv ip>` or `192.168.1.50` in docs.
- **No root and no getting around app-store protection.**
- **Don't relax `minSdk`** (26).
- **Blur or crop** Wi-Fi names, people's names and cities before a screenshot goes anywhere public. No TV Settings
  screenshots that show accounts, emails or device names. From `tools/tv.py --probe`, `getprop` and backups,
  quote only the model, Android version and firmware build.
- **Security problems are reported privately**, as [SECURITY.md](SECURITY.md) describes, never in a public issue.

## Commit style

- Titles are `area: what changed`, in plain words: `examples: add Dawlance 43" Android TV 11`,
  `Launcher: show_inputs_pill, to hide the Inputs pill`. The area is the folder or file the change is in:
  `examples`, `Launcher`, `docs`, `tools`, `tests`, `themes`, `README`.
- Contributions are released under the repo's MIT licence.

## Where to ask

Questions go to [GitHub Discussions](https://github.com/Gathin23/cleanyourtv/discussions); bugs, TV lists and
ideas that need a launcher change or a new dependency go to an issue first, with the templates in
`.github/ISSUE_TEMPLATE/`.
