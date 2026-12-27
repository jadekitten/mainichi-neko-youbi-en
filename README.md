# Every Day Is Cat Day (PS1) - English Translation Patch v1.0

English fan translation for **Mainichi Neko Youbi** (毎日猫曜日, PlayStation, Bandai, 1998, `SLPS-01249`), a game about living with a cat.

**This is an AI translation (AI + MTL).** The text and the spoken lines were translated from the Japanese by an AI and no person has checked every line, so expect some mistakes. The spoken lines were written down by ear, by software.

| | |
|---|---|
| ![Adopting a cat](screenshots/1-adopting.png) | ![Status](screenshots/2-status.png) |
| ![Encyclopedia](screenshots/3-encyclopedia.png) | ![Cat show](screenshots/5-cat-show.png) |

## Download

Get `EveryDayIsCatDay-EN-v1.0.zip` from the [releases page](https://github.com/jadekitten/mainichi-neko-youbi-en/releases/latest).

## What's translated

- **All text and menus:** the cat's room, shops, vet, notice board, status, naming, options, and memory card messages.
- **The books:** the cat encyclopedia and all 28 questions and answers.
- **Pictures:** signs, buttons, posters, labels and the contest's lettering, redrawn in the game's style.
- **Endings:** all eight ending texts.
- **Opening video:** the photo credits.
- **Speech:** English subtitles for the shop staff, the vet's office, the cat show commentary and a few others. The original game never showed these lines as text.

The Japanese voices are unchanged.

## Codes

The makers' test menu is still on the disc, and this patch switches it back on.

| What | How |
|---|---|
| **Makers' test menu, English version** | In the cat's room, hold **L1 + R1** and press **Select** to open or close it. **Up / Down** choose a page, **Start** opens it and goes back. |
| **Controls that need a second controller** | While the menu is open, hold **L1**. Controller 1 then acts as controller 2. |
| **The same menu in the unpatched Japanese version** (GameShark / emulator cheat) | Enter the eight lines below, then press **Select** on controller 2. |

```
80026164 A0CB
80026166 0C00
80026168 0000
8002616A 0000
8002616C 9857
8002616E 0800
80026170 0000
80026172 0000
```

The test menu can change or break the game while it runs. Save first.

## What you need

Your own copy of the Japanese disc as one `.bin` file with both tracks in it:

| | Size in bytes | MD5 | SHA-1 |
|---|---|---|---|
| Japanese original | 343,634,256 | `f0e8d02a5da87338a83b40eef2b5e065` | `fa26ff901664aaa828e5995bdf25d5b477feecd9` |
| After patching | 343,634,256 | `64f571a04fefcd44b6557bdb002842a3` | `d03ffa068caa09a01350f7a3b2eaef84e49cf553` |

If your copy is a `.chd`, turn it into a `.bin` first with MAME's `chdman`:

```
chdman extractcd -i "Mainichi Nekoyoubi (Japan).chd" -o "Mainichi Nekoyoubi (Japan).cue" -ob "Mainichi Nekoyoubi (Japan).bin"
```

## How to patch

Keep your original file; the patch makes a new one. You need about 350 MB of free space.

- **With a window:** open [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases), choose the Japanese `.bin` as the original file and `EveryDayIsCatDay-EN-v1.0.xdelta` as the patch, then apply.
- **Command line:**
  ```
  xdelta3 -d -s "Mainichi Nekoyoubi (Japan).bin" "EveryDayIsCatDay-EN-v1.0.xdelta" "Every Day Is Cat Day (English).bin"
  ```

Then put `Every Day Is Cat Day (English).cue` (included) next to the new `.bin` and open the `.cue`.

Start the game from the beginning rather than from an emulator save state made with the Japanese version: save states keep the old text.

## Tested, and not tested

Tested in one PlayStation emulator (the Beetle PSX core):

- start-up, a new game, naming, adopting a cat and shopping
- the room, status, toys, care items, books, album and the vet
- saving and loading, Save Guest and Load Guest, and one full game day into the next morning
- every memory card message, including the one for an empty card slot
- every page of the test menu
- every subtitle

The cat show, wedding, birth, runaway, endings and staff credits were reached with a test tool that jumps straight to them, not by playing up to them. Passing each round and winning were seen by forcing the judges' result, with all four ribbons and the winner's certificate. Only the start of each ending text was watched.

**Not tested:**

- the game played naturally from start to finish
- earning a pass or a win in the cat show by raising a cat well enough
- a real PlayStation, and other emulators

## Left as it was

- The word for "cat" on a decorative plate, a hanging scroll in the Japanese-style room, and the ending photos that show them.
- Real product packaging.
- The short words spoken to the cat (praise, scolding, calling) have no subtitles, because you pick them from a menu that already shows them in English.
- A hidden pet game shows some test numbers over the picture. The Japanese version does too.

## Credits

Unofficial and free. The game belongs to its owners. This patch contains no full copy of the game, and you need your own disc to use it. Please don't share the patched disc.
