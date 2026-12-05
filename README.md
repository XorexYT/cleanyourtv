# Clean Your TV: Xorex's Home edition

Strip the ads and bloat from an Android TV or Google TV, and replace its home screen with
**[Xorex's Home](https://github.com/XorexYT/xorex-home)**: your apps, 26 wallpapers, weather, an Inputs switcher
and a Customisation screen, with no ads and no tracking. Made and tested on a Dawlance Android TV.

Based on [Clean Your TV](https://github.com/Gathin23/cleanyourtv) by Gathin (MIT licence). Nothing is
uninstalled and nothing needs root: apps are only *disabled*, and `tools/restore.sh` puts everything back.

| Home | Inputs | Customisation |
|---|---|---|
| ![Xorex's Home on a Dawlance TV: clock, weather, top pills and the dock](docs/screenshots/home.jpg) | ![The Inputs menu listing HDMI 1-3 and AV](docs/screenshots/inputs.jpg) | ![The Customisation screen: apps per row, rows below the dock, dock opacity](docs/screenshots/customisation.jpg) |

## What you need

1. A computer (Mac, Linux or Windows) on the same Wi-Fi as the TV.
2. On the TV: Settings → Device Preferences → About → press OK on **Build** seven times. Go back →
   **Developer options** → turn on **USB debugging** (and **Network debugging** if your TV has it).
   Note the TV's IP address from Settings → Network.
3. A coding agent that can run commands, such as [Claude Code](https://claude.com/claude-code), Codex or Gemini CLI.

## Debloat and install, with a coding agent

Paste this into your agent. Fill in the two `<...>` first.

```text
Clean up my Android TV and install Xorex's Home as its home screen.
My TV model is: <MODEL NAME HERE>. Its IP address is: <tv ip>.

1. Clone https://github.com/XorexYT/cleanyourtv and work inside it. Read AGENTS.md and PROMPT.md first and
   follow PROMPT.md step by step on the real TV, with all its safety rules: back up first, disable with
   tools/disable.sh (never uninstall, never root), small batches with a screenshot between them, and ask me
   before touching anything my family uses (streaming apps, voice assistant, Chromecast, firmware updater).
2. For the launcher, install the released Xorex's Home APK instead of building one. First ask me whether I want
   the TV's own (stock) launcher disabled: tell me it gives a smoother experience (it stops running in the
   background and stops taking Home back) and that tools/restore.sh undoes it. Then download the newest
   XorexsHome-*.apk from https://github.com/XorexYT/xorex-home/releases/latest and run
   `TV_HOST=<tv ip> APK=<path to the downloaded apk> launcher/build-and-install.sh`
   (on Windows: `$env:APK='<path>'; launcher\build-and-install.ps1 -TvHost <tv ip>`).
   If I said no, add `STOCK_LAUNCHER=none` (Windows: `-StockLauncher none`) so the stock launcher stays enabled.
   The script installs the launcher, checks it really starts, and only then hands Home over, with a rollback if
   it fails. Keep PROMPT.md's Home rules: on a CVTE board (any com.cvte.* package) or when setupwraith owns the
   Wi-Fi network, leave the stock launcher enabled whatever I answered, and tell me why.
   Its package is com.xorex.home. If the download or install fails, stop and show me the error.
3. Ask me to press Home on the real remote and tell you what I see. Reboot once and confirm Home and ADB come back.
4. Show me where Customisation is (the pills at the top of the home screen) and how to turn on Phone upload,
   which shows the TV's address there.
5. Finish as PROMPT.md says: USB debugging and Network debugging off, authorisations revoked, reboot, and
   tools/adb-closed.py <tv ip> must report the port closed.
```

## Just the launcher

Download `XorexsHome-1.0.apk` from [Releases](https://github.com/XorexYT/xorex-home/releases/latest), then
(with your TV's IP, pressing *Allow* on the TV when it asks):

```bash
adb connect 192.168.1.50:5555
```

```bash
adb install -r XorexsHome-1.0.apk
```

```bash
adb shell cmd package set-home-activity --user 0 com.xorex.home/com.gathin.tvhome.MainActivity
```

Press Home on the remote. The [Xorex's Home README](https://github.com/XorexYT/xorex-home#install-it-about-10-minutes)
has the full steps.

## Customisation

Move up to the pills at the top of the home screen and open **Customisation** for apps per row, dock opacity,
wallpaper, animations and weather. Turn on **Phone upload** there to see the TV's address, then open it on a
phone on the same Wi-Fi to send your own wallpapers.

## Undo everything

Pass the same list the agent disabled with (it tells you which; usually `work/` or `examples/<your tv>/debloat.txt`):

```bash
TV_HOST=192.168.1.50 tools/restore.sh examples/<your tv>/debloat.txt
```

It re-enables what was disabled and gives Home back to the launcher that had it before (Windows:
`tools/restore.ps1`).

## More

- [PROMPT.md](PROMPT.md): the full step-by-step procedure the agent follows, with its safety rules.
- [examples/](examples/README.md): tested debloat lists for hundreds of TV models.
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md): when something goes wrong.
- [themes/](themes/README.md): ready-made looks for the launcher.
- Build the launcher from source: leave `APK=` out and `launcher/build-and-install.sh` builds `launcher/`
  (JDK 17, Android SDK 34). A build signed with another key can't update the release APK in place.

## Licence

MIT, see [LICENSE](LICENSE). Originally by Gathin ([Clean Your TV](https://github.com/Gathin23/cleanyourtv)).
Wallpaper photos are CC BY / CC BY-SA from Wikimedia Commons, credited in
[launcher/app/src/main/assets/credits.txt](launcher/app/src/main/assets/credits.txt).
