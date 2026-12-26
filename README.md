# Mega Man X4 3D PLUS

**English** · [Español](LEEME.es.md)

Play **Mega Man X4** on your **New Nintendo 3DS** with real 3D, widescreen, a touch menu, two new boss fights and eight new versions of X and Zero.

Free fan project by **jzpgames**. Not affiliated with Capcom or Nintendo.

![Four steps: download and extract, double-click file 1 and pick your disc, copy the 3ds folder to your SD card, scan the QR with FBI and play](img/steps-en.png)

## Before you start

You need **all five**:

| ✔ | What | How to check |
| --- | --- | --- |
| 1 | **New** 3DS, **New** 3DS XL or **New** 2DS XL | It has **ZL and ZR** buttons and a small **C-Stick** above the X button. No ZL/ZR = it will not work. |
| 2 | Homebrew on the console (Luma3DS) | You can open **FBI** or the **Homebrew Launcher**. If not, follow [3ds.hacks.guide](https://3ds.hacks.guide) first. |
| 3 | Your own **Mega Man X4 (USA)** disc, as a **.bin** file | About 565 MB. European and Japanese discs do not work. |
| 4 | A PC with **Windows 10 or 11** | 64-bit, Intel or AMD, with internet and 15 GB free. |
| 5 | **700 MB free** on the SD card | |

**The game is not included, and we cannot give it to you.** Please don't ask.

## Step 1. Download

### ➡️ [Download MMX4-3D-PLUS-1.0.5.zip](https://github.com/jzpgames/MMX4-3D-Plus-Releases/releases/download/v1.0.5/MMX4-3D-PLUS-1.0.5.zip)

Right-click the zip > **Extract All** > type `C:\X4` > **Extract**.

⚠️ Do not run it from inside the zip.

## Step 2. Create your game

1. Open `C:\X4`, then the `MMX4-3D-PLUS` folder.
2. Double-click **`1 CREATE GAME - CREAR JUEGO`**.
3. Choose your `.bin` file.
4. Wait **20 to 60 minutes**. Do not close the black window.

You may see one of these. Both are normal:

| You see | Do this |
| --- | --- |
| A blue window: *Windows protected your PC* | Click **More info**, then **Run anyway** |
| It asks to turn on **WSL** | Type **Y**, press Enter, accept, **restart the PC** ("Shut down" is not enough), and double-click file 1 again |

When it finishes, a new folder called **`MY GAME - MI JUEGO`** appears. Your game is in there.

## Step 3. Copy it to the SD card

1. Turn the console off and put its SD card in the PC.
2. Open `MY GAME - MI JUEGO` and copy the **`3ds`** folder to the SD card. If Windows asks, merge the folders.
3. Eject the SD card, put it back and turn the console on.

It should look like this:

```
SD:/3ds/mmx4/
   52-m3g-x-4.bin        your disc
   openbios.bin
   carga.bin
   x_cm.png
   x4-runtime-3d.3dsx    the game
   fotos/
   musica/
```

If the SD card is already in the PC when step 2 ends, the tool offers to copy it for you.

## Step 4. Play

Choose **one**:

### Option A: icon on the HOME Menu (recommended)

1. On the PC, double-click **`2 SHOW QR - VER QR`**. A QR code opens in your browser.
2. If Windows asks about the firewall, click **Allow**.
3. On the console, open **FBI** > **Remote Install** > **Scan QR Code**.
4. Point the camera at the code and accept.

The PC and the console must be on the **same WiFi**. No WiFi? Copy `mmx4.cia` from `MY GAME - MI JUEGO` to the SD card and install it with FBI.

### Option B: nothing to install

Open the **Homebrew Launcher** > `mmx4` > **`x4-runtime-3d.3dsx`**.

⏳ **A bar shows the loading.** If the first start needs to check your whole disc, it tells you how long is left. That takes a few minutes and only happens once.

## Something is wrong

| Problem | Solution |
| --- | --- |
| **No sound** | Run the [DSP1](https://github.com/zoogie/DSP1/releases) app once on your console. |
| *This file is not the disc the port uses* | Your `.bin` is another version or a bad copy. It must be the USA disc in one file. |
| *Windows could not start WSL* | Restart the PC. Still the same? Turn on **virtualization** (Intel VT-x or AMD SVM) in the BIOS. |
| The console cannot open the QR link | Same WiFi for both, keep the black window open, and allow the firewall. |
| A black error screen when you close it from HOME | It was a bug: **update to 1.0.5**. Your saves are safe. |
| It closes when it starts | Using 1.0.1? Its HOME Menu icon closes at start: **update to the latest version**. Otherwise check that your console is a **New** model and that all the files above are on the SD card. |
| It looks frozen the first time | Look at the bar on the bottom screen: it is checking your disc, only once. On 1.0.1 and 1.0.2 there is no bar: wait about 5 minutes. |
| It runs slowly all the time | You need a real **New** 3DS / New 2DS XL. Emulators and old models are not supported. The game already sets the faster CPU speed by itself. |
| The game cannot find the disc | The file must be named exactly `52-m3g-x-4.bin`. |

Still stuck? [Open an issue](https://github.com/jzpgames/MMX4-3D-Plus-Releases/issues) and attach a photo and one of these files: `registro.txt` (in `MY GAME - MI JUEGO`) if the PC part failed, or `3ds/mmx4/runtime.log` (on the SD card) if the console part failed. **Never attach your disc.**

## Questions

**Why isn't there a .3dsx or .cia to download?** Because it would contain Capcom's game. The tool makes yours from your own disc.

**How do I update?** Download the new version and repeat the steps. If you did not use `3 FREE SPACE`, step 2 now takes only a few minutes. Your saves, options, pictures and music are kept.

**It used a lot of space on my PC.** When you are done, double-click `3 FREE SPACE - LIBERAR ESPACIO`. Your game is not deleted.

**What language is the menu in?** The one of your console: Spanish, or English for all the others. To change it: press **START**, open the **OPTIONS** page (**OPCIONES** in Spanish), select the first line and press **A**.

## Controls

| Button | Action |
| --- | --- |
| D-Pad or Circle Pad | Move |
| **B** | Jump |
| **Y** | Shoot / slash |
| **A** or **L** | Dash |
| **X** | Special weapon |
| **ZL** / **R** | Change weapon |
| **START** | Pause |
| **ZR** | Saber (Command Mission X only): press it 3 times |
| **SELECT + START + L + R** | Quit |

Change them in **Pause > Controls**.

## What is new, and how to unlock it

<details>
<summary><b>Show me (spoilers)</b></summary>

**New fights**
- **X vs X Kai:** Magma Dragoon's stage, area 2, on the ledge with the heart.
- **Zero vs VIA:** Cyber Peacock's stage. Cross the third gate with **rank S**.
- Beat them once and you can fight them again in **Pause > EXTRAS**.

**New versions**

| Character | How to get it |
| --- | --- |
| X Kai, Fourth Kai | Beat X Kai |
| VIA | Beat VIA |
| Golden Fourth, Golden Zero | Beat X Kai and VIA |
| Ultimate AC (Shadow Armor) | Frozen capsule in Frost Walrus' stage |
| Nightmare Zero | Dark capsule in Web Spider's stage |
| Command Mission X | **CHEATS** menu |

**Your own music and pictures:** replace the files in `musica` and `fotos` on the SD card, keeping their names. Music: `ffmpeg -i song.mp3 -ar 32000 -ac 2 -f s16le xkai.pcm`.

**Known limits:** the speed can drop below 100 % in busy scenes. After many teleports in a row in the Jungle, a block of sky may look wrong.
</details>

<details>
<summary><b>Accepted discs (SHA-256) and Linux</b></summary>

Mega Man X4 (USA), SLUS-00561, one `.bin` of 2352 bytes per sector:

- `3ceab06ac99add4035f912188bcbf5b16c02056f46a33d38ff0c8dbce6cb613b`
- `cc4afafd489d517b6ec28c058d820f4fbbf596cdf6cdfa5a9c5a5b4dd7c53e9e`

Ubuntu 24.04: `sudo X4_LANG=en bash creador/crear.sh your-disc.bin output-folder`
</details>

## Credits

New characters, cover, portraits, capsules and music by **jzpgames**. Built on [PSXRecomp](https://github.com/mstan/psxrecomp) and [MegaManX4Recomp](https://github.com/mstan/MegaManX4Recomp) by Matthew Stanley (mstan). Full list, including the Command Mission X sprite artists: [CREDITOS.md](CREDITOS.md).

Always free: selling it is not allowed. PSXRecomp is used under [PolyForm Noncommercial 1.0.0](LICENSE) ([permissions](PERMISSIONS.md)); the other licences are in the zip. Mega Man X4, its characters, art and music © Capcom.
