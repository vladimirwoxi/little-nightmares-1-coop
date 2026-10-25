# Little Nightmares Coop — split-screen co-op for Little Nightmares (2017)

> На создание второй части: [donationalerts.com/r/woxi](https://www.donationalerts.com/r/woxi)
> Towards the second part: [donationalerts.com/r/woxi](https://www.donationalerts.com/r/woxi)

Same-PC couch co-op for **Little Nightmares Enhanced Edition**: two local players, split
screen, two gamepads, no networking involved.

> Status: playable prototype. The main story path has been played with two players; see
> [Known issues](#known-issues) before you start.

**[Download the latest release](../../releases/latest).** `AtlasCoop-<version>-with-UE4SS.zip`
carries UE4SS and the mod in one archive, co-op already switched on: unpack it, start the
game. It bundles the UE4SS experimental build, which is MIT licensed and not part of this
project — thanks to the [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) team for it.

## What it does

- Adds a second local player at the main menu and keeps both players through level loads.
- Splits the screen for exactly two players. Each half keeps a true 16:9 frame, so the
  composition the game was designed for is preserved (black side bars inside each half).
- Each gamepad drives its own character; both walk, run, jump, climb and interact.
- Makes the game's single-player machinery cope with two players: enemies target whichever
  player is closest, and doors that close behind player 1 do not strand player 2.
- Co-op is on by default at launch. A row in the main menu turns it off and on
  («Совместная игра: включена / отключена», or `Coop Game: On/Off` if the game UI is not
  Russian).

## Requirements

- **Little Nightmares (2017) Enhanced Edition**, Unreal Engine 4.27.2. The tested build is a
  non-Steam Enhanced Edition release whose `Atlas-Win64-Shipping.exe` has SHA-256
  `F7E42C865253A277FE754EF3646AE134CC367728F38BAAC42987E605514E3397`. The regular edition is
  not tested.
- **UE4SS experimental build.** Stable UE4SS 3.0.1 does not load this mod correctly. The
  tested build is `v3.0.1-1181-g83330635`.
- **Two XInput gamepads** (tested: 8BitDo Ultimate 2 and 8BitDo Ultimate 2C).
- Windowed mode is what has been tested (1280×720 client).

## Install

Two things get installed: **UE4SS** (the Lua mod loader) and **the mod** itself.

### Quick install

1. Download `AtlasCoop-<version>-with-UE4SS.zip` from [Releases](../../releases/latest).
2. Unpack it into `<game>\Atlas\Binaries\Win64\` — the folder that holds
   `Atlas-Win64-Shipping.exe`. Everything is already in place inside the archive: `dwmapi.dll`
   and `ue4ss\` at its root, the mod in `ue4ss\Mods\AtlasCoop\`.
3. Start the game. `AtlasCoop : 1` is already in `ue4ss\Mods\mods.txt`, so co-op is on and the
   menu row described below is there.

Only the mod is needed (UE4SS is installed already)? Take
`AtlasCoop-<version>-mod-only.zip` instead — it is just the `AtlasCoop` folder.

### Advanced / manual install

The same two parts, installed by hand — for a different UE4SS build, or to place the files
yourself.

#### 1. UE4SS

1. Download the **experimental** build of UE4SS from
   [its releases page](https://github.com/UE4SS-RE/RE-UE4SS/releases) (the ordinary
   `UE4SS_v3.0.1-...zip`, not the `zDEV` one). The stable 3.0.1 release does not work with
   this mod; the tested build is `v3.0.1-1181-g83330635`.
2. Open the folder that contains `Atlas-Win64-Shipping.exe` — for Little Nightmares that is
   `<game>\Atlas\Binaries\Win64\`.
3. From the zip copy into that folder:
   - `dwmapi.dll`
   - `UE4SS.dll`
   - the whole `ue4ss` folder

   The result must look like this:

   ```
   Atlas\Binaries\Win64\
     Atlas-Win64-Shipping.exe
     dwmapi.dll                  <- UE4SS loader
     ue4ss\
       UE4SS.dll
       UE4SS-settings.ini
       Mods\
         mods.txt
   ```

4. Open `ue4ss\UE4SS-settings.ini` in a text editor and set `HookInitGameState = 0`. With the
   default `1` the game dies on startup with an access violation at
   `Atlas-Win64-Shipping.exe+0x29E93F2`, before the menu appears. `AtlasCoop-<version>-with-UE4SS.zip`
   from [Releases](../../releases/latest) already ships this value.
5. Start the game once and close it. If UE4SS is in place it creates
   `Atlas\Binaries\Win64\ue4ss\UE4SS.log`.

#### 2. The mod

1. Download `AtlasCoop-<version>-mod-only.zip` from [Releases](../../releases/latest), then
   unpack it.
2. Copy the `AtlasCoop` folder (the one that contains `Scripts\main.lua`) into
   `<game>\Atlas\Binaries\Win64\ue4ss\Mods\`.
3. Open `<game>\Atlas\Binaries\Win64\ue4ss\Mods\mods.txt` in a text editor and add this line
   at the end:

   ```
   AtlasCoop : 1
   ```

   The file is a plain list of `name : 0/1` lines; `1` enables a mod, `0` disables it.
4. Start the game. The main menu gains a row: «Совместная игра: включена»
   (or `Coop Game: On` if the game UI is not Russian). Co-op is already on, and both
   characters spawn when the level starts.

### First launch checklist

- Both gamepads connected **before** the game starts.
- Windowed mode (the tested setup is a 1280×720 client).
- The menu row exists and says «включена».
- After the level starts the screen is split in two and each character answers to its own
  pad.

### Uninstall

Set `AtlasCoop : 0` in `mods.txt` (or delete the `Mods\AtlasCoop` folder). To remove UE4SS
completely, delete `dwmapi.dll`, `UE4SS.dll` and the `ue4ss` folder.

### If something does not work

| Symptom | What to check |
|---|---|
| No extra row in the menu | `AtlasCoop : 1` is in `Mods\mods.txt`; open `ue4ss\UE4SS.log` and look for `Error loading script`. |
| `Error loading script` in the log | Wrong UE4SS build: install the experimental one, not stable 3.0.1. |
| No split screen | The row says «отключена»: press it once. |
| Only one character moves | Both pads connected before launch; if not, relaunch the game. |
| Players control the wrong characters | The game handed the pads out in the other order: relaunch (see Known issues). |
| The game crashes right after launch, `EXCEPTION_ACCESS_VIOLATION` at `Atlas-Win64-Shipping.exe+0x29E93F2` | `HookInitGameState` is still `1` in `ue4ss\UE4SS-settings.ini`: set it to `0` (step 4 of the manual install). The with-UE4SS archive already has it. |
| The game does not start at all | Delete `dwmapi.dll` and the `ue4ss` folder to check the game alone; make sure no other mod loader is installed. |

## How it works (short version)

The mod is a UE4SS Lua script. It creates a second `ULocalPlayer` with
`UGameplayStatics::CreatePlayer` while the front end is up, enables `bUseSplitscreen`, gives
player 2 the other gamepad id, forces `bConstrainAspectRatio` + `AspectRatio = 16:9` on every
camera component (the only framing lever this game does not overwrite), and each tick it
retargets enemies, holds doors open for the second player, and re-creates player 2 if a level
load drops it.

Player 1 keeps the controller id the game gave it; only player 2's id is written. Writing
player 1's id is reverted by the game within about two seconds, and fighting it makes the
pads swap characters every two seconds.

## Known issues

Reported by players, roughly in the order they are hit:

1. **Running on diagonal ladders breaks the left stick.** Sprinting up a diagonal ladder can
   leave that player's movement rotated (for example, the stick pushed right walks up).
   Walking the same ladder is fine. Restarting the level clears it. Not fixed yet.
2. **Crash when both players grab the same hook.** In the hook sequences (the Chef escape)
   the game can crash when both players hook onto the same object. Workaround: each player
   takes a different hook, the sequence can then be finished.
3. **A door blocks the view of the first lever.** In the opening area with the lever and the
   grate, the door in front of the lever hides it on one of the screens; the lever can still
   be flipped blind.
4. **Closing doors and lifts can leave player 2 behind.** Both players have to go through at
   the same time, otherwise the second character stays outside.
5. **Turning co-op off leaves player 2 in the level.** The view goes back to a single window,
   but the second character is still there.
6. **Recolouring player 2's raincoat is not implemented.** The material has no colour
   parameter and a texture swap reads back but renders unchanged.
7. **The game picks the pad for player 1.** If the two pads reconnect in the other order, the
   players swap pads. Relaunching the game is the current workaround.
8. The mod is a prototype: co-op is only tested in windowed mode and on the builds listed
   above.

## Tested on

| | |
|---|---|
| Game | Little Nightmares Enhanced Edition (2017), Unreal Engine 4.27.2 |
| Executable | `Atlas-Win64-Shipping.exe`, SHA-256 `F7E42C865253A277FE754EF3646AE134CC367728F38BAAC42987E605514E3397` |
| UE4SS | experimental-latest `v3.0.1-1181-g83330635` |
| OS / video | Windows, windowed 1280×720 client |
| Gamepads | 8BitDo Ultimate 2 (player 1), 8BitDo Ultimate 2C (player 2) |

## Development helpers

The mod reads one-line commands from `Mods/AtlasCoop/test.cmd` (for example `lpinfo`,
`unpause`, `movwatch 30`). They are diagnostics used while building the mod; they are not
needed to play and are documented in the script itself.

## Credits and legal

- Built with [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).
- No game files, assets or code are included or redistributed. The mod only calls the game's
  own Blueprint/native API at runtime, so you need your own copy of the game.
- This is a single-player game; the mod does not touch any online service or anti-cheat.
- License: see [LICENSE](LICENSE).

## Support the mod

If you like the mod and want to say thanks:
**[donationalerts.com/r/woxi](https://www.donationalerts.com/r/woxi)**

---

## По-русски

Кооператив на одном ПК для **Little Nightmares Enhanced Edition**: два игрока, разделённый
экран, два геймпада, без сети.

**Установка.**

Быстрый способ: скачайте `AtlasCoop-<версия>-with-UE4SS.zip` из
[релизов](../../releases/latest), распакуйте в `<игра>\Atlas\Binaries\Win64\` — рядом с
`Atlas-Win64-Shipping.exe` — и запустите игру: UE4SS и мод уже на месте, кооп включён. Ниже —
ручная установка, если нужна она.

1. Скачайте **experimental**-сборку UE4SS со
   [страницы релизов](https://github.com/UE4SS-RE/RE-UE4SS/releases) (обычный zip,
   не `zDEV`). Стабильная 3.0.1 не подходит.
2. Скопируйте из архива `dwmapi.dll`, `UE4SS.dll` и папку `ue4ss` в
   `<игра>\Atlas\Binaries\Win64\` — туда, где лежит `Atlas-Win64-Shipping.exe`.
   В `ue4ss\UE4SS-settings.ini` поставьте `HookInitGameState = 0`: с `1` игра падает при
   запуске (в архиве `with-UE4SS` это уже выставлено).
3. Запустите игру один раз и закройте: если появился `ue4ss\UE4SS.log`, загрузчик встал.
4. Скачайте `AtlasCoop-<версия>-mod-only.zip` из [релизов](../../releases/latest) и скопируйте
   папку `AtlasCoop` в `<игра>\Atlas\Binaries\Win64\ue4ss\Mods\`.
5. В `...\ue4ss\Mods\mods.txt` добавьте строку `AtlasCoop : 1`.
6. Запустите игру: в главном меню появится строка «Совместная игра: включена», кооп уже
   включён.

Подключайте оба геймпада до запуска игры. Если строки в меню нет — смотрите
`ue4ss\UE4SS.log` (чаще всего стоит стабильная UE4SS вместо experimental).

**Известные проблемы.**

1. Бег по диагональным лестницам ломает левый стик: направление движения поворачивается
   (стик вправо — персонаж идёт вверх). Пешком по той же лестнице всё нормально; помогает
   перезапуск уровня. Не исправлено.
2. Краш, если оба игрока цепляются за один и тот же крюк (погоня от Поваров). Обходится так:
   каждый цепляется за свой крюк, и момент проходится.
3. В начале, у рубильника за решёткой, дверь закрывает обзор на одном из экранов; рубильник
   можно включить вслепую.
4. Закрывающиеся двери и лифты: заходите одновременно, иначе второй игрок остаётся снаружи.
5. Если выключить совместную игру, остаётся одно окно, но второй персонаж в уровне остаётся.
6. Перекраска плаща второго игрока не реализована.
7. Геймпад для первого игрока выбирает игра: если переподключить геймпады в другом порядке,
   игроки меняются местами — перезапустите игру.

**Поддержать мод.** Если хочется отблагодарить:
[donationalerts.com/r/woxi](https://www.donationalerts.com/r/woxi)
