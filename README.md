# Polyvox releases

Public builds of [Polyvox](https://polyvox-1zg.pages.dev), live captions and
translation for VRChat, from HGM LLC. The app's source is private; this
repository holds the releases, the update packages the app installs, and the
endpoint list the app reads at start.

## Download

| Platform | File |
|---|---|
| Windows 10 and 11 | [`PolyvoxVRC-Setup.exe`](https://github.com/linkstar612/polyvox-releases/releases/latest/download/PolyvoxVRC-Setup.exe), about 2.4 MB. It fetches the build for your processor while it installs. |
| Linux and Steam Deck | [`PolyvoxVRC-linux-Setup.AppImage`](https://github.com/linkstar612/polyvox-releases/releases/latest/download/PolyvoxVRC-linux-Setup.AppImage), for x86-64 with AVX2 and glibc 2.39 or newer |
| Older processors | The `-compat-` files on the [latest release](https://github.com/linkstar612/polyvox-releases/releases/latest) |
| Mainland China | The [ModelScope mirror](https://www.modelscope.cn/models/linkstar612/polyvox-releases), no VPN needed |

After it is installed, Polyvox updates itself. Setup and every feature are
covered in the [docs](https://polyvox-1zg.pages.dev/docs/).

## Check a download

The full Windows installers (`PolyvoxVRC-win-Setup.exe` and its `-avx512` and
`-compat` versions) have a `.minisig` signature beside them on each release.
Check one with [minisign](https://jedisct1.github.io/minisign/) and this public
key:

```sh
minisign -Vm PolyvoxVRC-win-Setup.exe -P RWTkkh+mJu83k9mVbgiLAm/RGNvGvksFMl6hJ/MWDnFR3gyYqYY1HVe6
```

The update packages are signed with the same key, and the app checks that
signature before it installs an update.

## What is in this repository

| Path | What it is |
|---|---|
| Releases | The installers, the update packages (`.nupkg`) and `latest.json`, which the in-app updater reads |
| `url-overrides.json` | The translation endpoints the app tries, healthiest first |
| `endpoint-health.json` | Which endpoints are up, written by the endpoint watch |
| `tools/endpoint-watch/`, `.github/workflows/endpoint-watch.yml` | Probes every endpoint every 30 minutes and reorders `url-overrides.json` |

## Help

Ask in the [Discord](https://discord.gg/r89VPEyQme), or email
terry61295@gmail.com with your Polyvox version from Settings > About.

## License

Polyvox is proprietary software from HGM LLC, licensed under the end user
license agreement the installer shows. The [terms](https://polyvox-1zg.pages.dev/terms)
and the [privacy policy](https://polyvox-1zg.pages.dev/privacy) are on the website.
