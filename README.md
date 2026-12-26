# Polyvox releases

Public builds of [Polyvox](https://getpolyvox.com), a VRChat translator that
helps you learn a language, from HGM LLC. The app's source is private; this
repository holds the releases, the update packages the app installs, and the
endpoint list the app reads at start.

## Download

| Platform | File |
|---|---|
| Windows 10 and 11 | [`PolyvoxVRC-Setup.exe`](https://github.com/linkstar612/polyvox-releases/releases/latest/download/PolyvoxVRC-Setup.exe), about 2.4 MB. It fetches the build for your processor while it installs. |
| Linux and Steam Deck | [`PolyvoxVRC-linux-Setup.AppImage`](https://github.com/linkstar612/polyvox-releases/releases/latest/download/PolyvoxVRC-linux-Setup.AppImage), for x86-64 with AVX2 and glibc 2.39 or newer |
| Older processors | The `-compat-` files on the [latest release](https://github.com/linkstar612/polyvox-releases/releases/latest) |
| Mainland China | The [Chinese download page](https://getpolyvox.com/zh-hans/download), which links the ModelScope mirror (no VPN needed) |

After it is installed, Polyvox updates itself. Setup and every feature are
covered in the [docs](https://getpolyvox.com/docs/).

## Check a download

Each release has `SHA256SUMS.txt` and `SIGNATURES.txt`. To check that a file
arrived whole, put `SHA256SUMS.txt` next to it and run this

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt    # Linux, Git Bash or WSL
```

On Windows PowerShell, compare `Get-FileHash .\PolyvoxVRC-win-Setup.exe` with
that file's line in `SHA256SUMS.txt`.

A checksum shows the file is intact, not who made it. The full Windows
installers (`PolyvoxVRC-win-Setup.exe` and its `-avx512` and `-compat`
versions) also have a `.minisig` signature beside them. Check one with
[minisign](https://jedisct1.github.io/minisign/) and the release key like this

```sh
minisign -Vm PolyvoxVRC-win-Setup.exe -P RWTkkh+mJu83k9mVbgiLAm/RGNvGvksFMl6hJ/MWDnFR3gyYqYY1HVe6
```

The same key signs the update packages, and the app checks that signature
before it installs an update.

## What is in this repository

| Path | What it is |
|---|---|
| Releases | The installers, the update packages (`.nupkg`) and `latest.json`, which the in-app updater reads |
| `url-overrides.json` | The translation endpoints the app tries, healthiest first |
| `endpoint-health.json` | Which endpoints are up, written by the endpoint watch |
| `tools/endpoint-watch/`, `.github/workflows/endpoint-watch.yml` | Probes every endpoint every 30 minutes and reorders `url-overrides.json` |

## Help

Ask in the [Discord](https://discord.gg/r89VPEyQme), or email
support@getpolyvox.com with your Polyvox version from Settings > About.

## License

Polyvox is proprietary software from HGM LLC, licensed under the end user
license agreement the installer shows. The [terms](https://getpolyvox.com/terms)
and the [privacy policy](https://getpolyvox.com/privacy) are on the website.
