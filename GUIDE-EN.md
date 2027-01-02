# BODYCAM VR

The full guide.

[Back to the download page](README.md) · [The same guide as a PDF](GUIDE-EN.pdf) · [Français](GUIDE-FR.md)

## What you need

- **Bodycam bought on Steam.** No need to have it installed.
- **A VR headset** plugged into the PC, or wireless (Virtual Desktop, Steam Link, Air Link).
- **180 GB free** on the Steam drive, but only during the installation: version 0.9 has to be downloaded to get the zombie mode out of it. The installer keeps only the zombie mode and deletes the rest: **in the end, 85 GB stay used.** Without the zombie mode: 65 GB.
- **Internet**: Steam downloads 60 GB for the game, then 62 for the zombie mode. The zip itself is small.

## Install

1. Open Steam and sign in.
2. Right-click the zip > **"Extract All"**. Do not start anything from inside the zip.
3. Double-click `INSTALL-BODYCAM-VR.bat`. Blue Windows warning? "More info" > "Run anyway".
4. **Choose your language** (English or Français) on the first screen: this also sets the language of the in-game menu.
5. Choose your headset. If you do not want the zombie mode, untick its box. Click **INSTALL**: everything follows by itself.
6. At the end, put your headset on and click **PLAY**.

## Choosing the drive of the game

By default, the game goes to the Steam drive. You can pick another one: **Choose the drive** before installing, **Change drive** afterwards. Steam always downloads to its own drive (about 60 GB) and still needs that room there during the download; the game is then moved.

## You already have the old Bodycam (0.8.12)

Same file, same INSTALL button: it is not downloaded again. If the installer does not find it by itself, click **I already have the old Bodycam** and show its folder.

- If it is in place of the Steam game (`steamapps\common\Bodycam`), it is copied elsewhere, so that Steam does not update it. The copy takes 60 GB; yours is not touched.
- If it is in the download folder of the Steam console (`steamapps\content`), it is moved to `Bodycam_VR`, at the root of the drive.
- Anywhere else, it is used where it is. Uninstalling never deletes it.

## What the installation does

| Step | What happens | Time |
|---|---|---|
| Check the PC | The zip is complete, Steam is there, there is enough space. Nothing is changed. | 1 min |
| Old Bodycam | Steam downloads version 0.8.12, without anti-cheat, with your account (60 GB). It goes into its own folder. | your connection |
| VR mod | MGEN, the VR profile and the BODYCAM VR icon: **you can already play**. Your own VR profile, if any, is kept aside. If Windows lacks Microsoft components, they are installed: click Yes. | 1 min |
| Zombie mode files | Steam downloads version 0.9 (62 GB). It is only a source of files: never started, never modified. | your connection |
| Zombie mode | It is built on your PC from these files. No game file is in the zip. | 10 to 30 min |
| Clean-up | The 62 GB source is deleted, unless you unticked the box. | 1 min |

You can stop at any time: it resumes where it was next time. If the zombie mode cannot be installed, VR works anyway.

## Play

- Before your first VR game: open **Bodycam without VR**, in the graphics options turn the game's frame generation off if it is on, quit, then start **BODYCAM VR**.
- Always with the **BODYCAM VR** icon on the Desktop. **Never from Steam**: that is the other version, the one with the anti-cheat.
- The zombie mode: see [How to play zombies](#how-to-play-zombies).
- VR mod menu: press both sticks at the same time, or the `Insert` key. **MGEN Zeus** is the frame generation. It picks x2, x3 or x4 by itself. It needs the OpenXR choice.

## Play together

- **Not tested yet.** Everyone must install this package, in the same version (it is in the name of the zip).

## More to know

- **Items:** you pick them with a wheel, by holding the right stick pressed in. The holsters and the visible body are gone.
- **Zeus (frame generation) is on from the first start.** It picks x2, x3 or x4 by itself, depending on what your PC can sustain. Nothing to set. To turn it off or on: in the headset, UEVR menu, "Script UI" page, at the very top, "MGEN Zeus" box; your choice is kept. If the game crashes twice in a row when Zeus starts or when entering a map, Zeus stays off at the next start and the menu tells you: tick the box to turn it back on. With Zeus on, the weapon may leave transparent trails and its outline may shimmer a little, especially in x4 and on bright maps: that is our next piece of work. Narrow lamp: the doubling of the spot is reduced.
- **Tried only on:** an NVIDIA RTX 5070 Ti (16 GB), Quest 3 through Virtual Desktop, 72 Hz. Smaller cards, cards without DLSS (GTX), AMD, Intel, Quest Link and SteamVR: not tried, so I promise nothing for them. If you try one and it crashes or stutters, turn the "MGEN Zeus" box off.
- **Do not change "Resolution Scale" during a game:** Zeus stops until the next launch of the game.
- **The spectator camera is off at the start.** It films your game from outside, to record it or stream it, and it needs a powerful PC. To turn it on for one session: press F10. To keep it on: in the headset menu, open Script UI, unfold "SPECTATOR CAMERA (MGEN Director Cam)" and tick "Camera active". An update turns the camera off again: if you used it, turn it back on.
- **An error message may appear when you close the game.** It comes after the game is over.
- **Zombie mode cards are written in both languages** (French first).
- **Weapon light:** wide to narrow beam: left hand near the weapon light, no grip, hold the left trigger and turn your wrist (8 steps, a small vibration each, kept between games). Turn to the right, like tightening a screw, for a narrower beam. If your weapon is in your left hand, your free hand is the right one: same gesture with it. A short press still turns the light on or off.

## Update, repair, uninstall

Already have the mod? Update in 7 steps:

1. Close the game and MGEN.
2. Download the newest zip, -EN or -FR depending on your language.
3. Right-click it > **Extract All**.
4. Double-click `INSTALL-BODYCAM-VR.bat`.
5. Choose your language (first screen).
6. Click **Update / repair**.
7. Start the game with the **BODYCAM VR** icon on your Desktop.

**Kept after an update:** your choices for manual reloading, vibrations, sound, aiming and preferred hand. **Ambidextrous is now on, also for you if you had never chosen.** A choice you already made is kept. To go back to right-handed: in the headset menu, open Script UI > BODYCAM VR > Hands > "The weapon goes from one hand to the other" > No, then restart the game. **Replaced by the package:** recoil, weapon animation and hand poses, lamps and their two beam ends (you move between them with your wrist), and how your items are carried (item wheel). They are tuned for you and cannot be changed. **Zeus is now on by itself.** If it is off after the update because you had turned it off, tick the "MGEN Zeus" box.

**The zombie mode changes:** scarecrow and mummy, new extraction, new bomb rule, giant steps. To remove the mummy jump scare: Script UI > BODYCAM VR > Zombie, untick **Jump scares** (the mummy still comes).

**Zombie mode:** installed with 0.2.3, it is updated by the same "Update / repair" button (scripts only, same pak, nothing downloaded again). If a button "Add" or "Rebuild the zombie mode" stays on screen, it was not updated; that button downloads 62 GB again. **Change the language later:** Press both sticks at the same time (keyboard: Insert). In the list on the left, under LuaLoader, open "Script UI". Just below MGEN Zeus, or at the very top if Zeus is not shown, find "Language / Langue : English | Français": open the list next to it and pick your language. All our pages change at once, no restart. Or run `INSTALL-BODYCAM-VR.bat` again and pick the other language.

If only the mod changed, there is nothing to download again. To add the zombie mode later: the same file, then **Add the zombie mode**.

To uninstall: the same file, then **Uninstall**. Your own VR profile is put back. Your Steam Bodycam and your saves are never touched.

## If something blocks

| You see | Do this |
|---|---|
| "Extract the whole zip" | You started the file from inside the zip. Right-click the zip > "Extract All". |
| Not enough space | Free some space on the Steam drive, then "Check again". |
| Steam does not start by itself | Follow the box on screen: `Windows + R`, type `steam://nav/console`, `Enter`. In the box at the very bottom: `Ctrl+V`, `Enter`. |
| "Steam refuses this download" | The signed-in Steam account must own Bodycam. |
| The download was cut | Start again: Steam only takes what is missing. |
| "Safety stop" | Something unexpected was found. Nothing was changed. Do not delete anything, send the log. |
| The antivirus blocks a file | The mod enters the game, some antivirus distrust it. Allow the game folder if you trust the package, then start again. |
| "The game has changed" | The old version is no longer the right one. Start the installation again: it repairs it. |
| "Le manifeste ne correspond pas au programme MGEN installé." (shown in French only; it means "The manifest does not match the installed MGEN program.") | The MGEN files are not the ones the package expects. Start `INSTALL-BODYCAM-VR.bat` again, then click "Update / repair". |
| "Argument MGEN inconnu." (shown in French only; it means "Unknown MGEN argument.") | MGEN was started with an option it does not know. Start the game again from the BODYCAM VR shortcut; if it comes back, start `INSTALL-BODYCAM-VR.bat` and click "Update / repair". |

> Need help? Click "Open the log" and send the file to MikeGyVR. Your Windows user name is hidden in it; read it first anyway.
>
> **[Report a problem](../../issues/new/choose)**

## How to play zombies

On the Trenches map.

1. Start **BODYCAM VR**, the icon on your Desktop.
   - VR starts by itself.
2. In the starting room, open the tablet: **Play > Host**.
   - Pick the zombie map **Trenches** with **A**, then start.
3. Three levels: **Normal, Hard, Nightmare**.
   - 3 wins in Normal open Hard; 3 wins in Hard open Nightmare.
4. At the start, **open the crate in front of you**.
   - It gives the cards of the game: bonus, penalty and mission. Read them: the zombies wait.
5. **Complete your mission.** It is picked at random, like the fog or the night.
   - **Generators**: find all 4 by their sparking sound. Stay right next to each one for 10 seconds. With several players the order is secret: a wrong one shuts off after 30 seconds.
   - **Bombs**: take the bomb in hand, pull the trigger on the beep, 4 times in a row. One mistake and you start over. 90 seconds per bomb.
   - **Hold the zone**: go to the zone and stay in it until the end.
6. **Priests raise the dead.**
   - Kill them first, aim for the head.
7. **The end**: a giant comes, then the extraction zone opens, in green.
   - Stay in it until you leave.

**Good to know**

- **A** confirms in every menu.
- Headlamp: left palm on your forehead, 2 seconds.
- Night vision: left hand on your forehead, left trigger. Once: white. Twice: green. Not in Hard or Nightmare.

## All in pictures

<p><img src="images/INSTALL-EN.png" width="49%"> <img src="images/ZOMBIE-EN.png" width="49%"></p>
