# vendor

Third-party files that the release workflow packs into `AtlasCoop-<tag>-with-UE4SS.zip`.
Nothing here is built by this repository.

## UE4SS — `UE4SS_v3.0.1-1181-g83330635.zip`

| | |
|---|---|
| Source | <https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest> |
| Asset | `UE4SS_v3.0.1-1181-g83330635.zip` (the plain asset, not `zDEV`) |
| Size | 8 748 315 bytes |
| SHA-256 | `B9A166A756605B21058A64CDE93BCAAB1A855DBA3553E5C7E6CE0FA8FDFAD7B9` |
| Taken on | 2026-10-25 |
| License | MIT, Copyright (c) 2022 Narknon — see `UE4SS-LICENSE` |

The zip is committed on purpose. `experimental-latest` is a moving tag: the asset disappears
from it as soon as the next experimental build is published, so the release build must not
download it at build time. It also has to be exactly this build — the UE4SS 3.0.1 stable
release does not load AtlasCoop correctly.

`UE4SS-LICENSE` is the MIT license text from that repository; the same license is also
inside the zip as `ue4ss/LICENSE`.

Check the committed file against the hash above:

```powershell
Get-FileHash vendor/UE4SS_v3.0.1-1181-g83330635.zip -Algorithm SHA256
```

Archive layout, which the release build relies on: `dwmapi.dll` and the `ue4ss\` folder
(`UE4SS.dll`, `UE4SS-settings.ini`, `Mods\`, `UE4SS_SDK_Backends\`, `LICENSE`) at the root.

The release build also rewrites one line of `ue4ss/UE4SS-settings.ini`: `HookInitGameState`
goes from `1` to `0`. With that hook on, this UE4SS build kills the game at startup —
`EXCEPTION_ACCESS_VIOLATION` at `Atlas-Win64-Shipping.exe+0x29E93F2`, before the menu — with or
without any mod loaded, so the fix is applied in staging, not in the zip
(`.github/workflows/release.yml`).
