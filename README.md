# Elden Ring DualSense

[**Download OneClick · 0.2.0-alpha.23**](https://github.com/webberkami/elden-ring-dualsense-releases/releases/download/v0.2.0-alpha.23/ERDualSense-OneClick-0.2.0-alpha.23.zip) · [Download Plugin · 0.2.0-alpha.23](https://github.com/webberkami/elden-ring-dualsense-releases/releases/download/v0.2.0-alpha.23/ERDualSense-Plugin-0.2.0-alpha.23.zip) · [Release notes and SHA-256](https://github.com/webberkami/elden-ring-dualsense-releases/releases/tag/v0.2.0-alpha.23)\n\nFeel charged attacks, jump attacks, spells, hits, rolls and Torrent's hoofbeats. Adaptive triggers add resistance to charged attacks and supported held skills. The light bar tracks your health. Supports USB and experimental Bluetooth. The launcher detects the Windows system language automatically. Chinese uses Chinese. Other languages use English.

## Installation

Windows x64 · Steam · Offline play only. Choose one edition. OneClick includes portable ME3 and the optional DualSense button icon replacement. Plugin is for an existing ME2 or ME3 installation and leaves UI files untouched. ME3 is for an existing ME3 installation. GitHub's Code download only contains this guide.

### OneClick — portable ME3 included

1. Extract the full OneClick ZIP to a fresh folder. Close Elden Ring and sign in to Steam.
2. Run `Start.cmd`. Use `Settings.cmd` to test or adjust feedback.

### Plugin — for an existing ME2 or ME3 installation

1. Extract the full Plugin ZIP. For ME2, place the `ERDualSense` folder beside `config_eldenring.toml` and register `ERDualSense/ERDualSense.dll` in `external_dlls`. For ME3, place the plugin folder beside your offline profile or use the included `ERDualSense.me3`.
2. Sign in to Steam and run `ERDualSense\Start-ME3.cmd` for the included ME3 profile.

**ME3 Manager:** Open `ERDualSense\Settings.cmd` first. Keep it open while launching the offline profile in Manager. You can close it after startup. See `INSTALL-ME3.txt` or `02-ME3/INSTALL.txt` for custom profiles.

## Native vibration and troubleshooting

You don't need to change **Vibration** during installation. By default, the mod tries to set it to **0** once when the game settings load. It won't restore the previous value on exit.

**Feeling two rumbles for a single hit?** Check `feedback.log` next to `feedback.json`. The mod skips the change if it can't identify a single standard save and matching settings. If **Vibration** is still above **0**, set it to **0** in the game.

**Upgrading with an older configuration?** If `block_native_rumble` is `false` in `feedback.json`, change it to `true` to enable automatic setup on the next launch.

If Steam still shows Elden Ring as running after exit, wait for it to finish syncing. Check `launcher.log` for leftover processes. The launcher does not terminate them automatically.

## Feedback

- 中文反馈请加入 QQ 群 **1141260097**
- For feedback in other languages, [join our Discord](https://discord.gg/86A4wCeYEM).

[Report an issue](https://github.com/webberkami/elden-ring-dualsense-releases/issues) with your mod version, launch method, controller connection and steps to reproduce.
