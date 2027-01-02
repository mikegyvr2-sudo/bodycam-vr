# BODYCAM VR

**English below** · **[Version française plus bas](#français)**

> [!CAUTION]
> # ⚠️ DO NOT PLAY THE MOD ON YOUR NORMAL STEAM BODYCAM
> **The mod does NOT work with the current version of Bodycam.** It only works with the **older version**, which **the installer downloads for you** with your Steam account.
> - You only need to **own** Bodycam on Steam: **no need to install it** from your Steam library.
> - Start the game **only with the desktop icon** created by the installer, **never from Steam**.
> - Errors such as "Access denied" / "Injection not confirmed" or a crash at start usually mean the wrong version is running.

> [!CAUTION]
> # ⚠️ NE JOUE PAS AU MOD SUR LE JEU BODYCAM NORMAL DE STEAM
> **Le mod ne marche PAS avec la version actuelle de Bodycam.** Il marche seulement avec l'**ancienne version**, que **l'installateur télécharge pour toi** avec ton compte Steam.
> - Il faut juste **posséder** Bodycam sur Steam : **inutile de l'installer** depuis ta bibliothèque.
> - Lance le jeu **uniquement avec l'icône du Bureau** créée par l'installateur, **jamais depuis Steam**.
> - Les erreurs comme « Accès refusé » / « Injection non confirmée » ou un plantage au lancement viennent souvent d'une mauvaise version.


> [!IMPORTANT]
> Before your first VR game: open **Bodycam without VR**, in the graphics options turn the game's frame generation off if it is on, quit, then start **BODYCAM VR**.
>
> Avant la première partie en VR : ouvre « Bodycam sans VR », dans les options graphiques coupe la génération d'images du jeu si elle est allumée, quitte, puis lance **BODYCAM VR**.

## English

Bodycam in virtual reality, with a zombie mode. Windows 10 / 11.

> ### Support this mod
> I spend my own money to create this mod. If you can, your support helps me keep developing it and create other mods: **[donate here](https://streamlabs.com/mikegyvr/tip)**.
> A problem or a bug? **[Come and tell me on my Discord](https://discord.gg/b9b4t8HUGF)** so I can fix it.

### Which zip?

| Download | Language at start |
|---|---|
| **[⬇ BodycamVR-0.2.6-EN.zip](../../releases/download/v0.2.6/BodycamVR-0.2.6-EN.zip)** | English |
| **[⬇ BodycamVR-0.2.6-FR.zip](../../releases/download/v0.2.6/BodycamVR-0.2.6-FR.zip)** | Français |

- Take **one** of them. Same mod, same files: only the language selected at start differs (installer, headset menu, zombie mode).
- You can still change the language on the first screen, or later in the headset menu.
- Do not take "Source code".

### New player: install

1. Buy Bodycam on Steam. You need 180 GB free during the installation; **85 GB stay used** (65 GB without the zombie mode). New in 0.2.5: you can put the game on another drive (**Choose the drive** before installing, **Change drive** afterwards); Steam still needs room on its own drive while it downloads (about 60 GB).
2. Download your zip. Right-click it > **Extract All**.
3. Double-click `INSTALL-BODYCAM-VR.bat`.
4. Press your language on the first screen.
5. Click **INSTALL**. Everything follows by itself. This is already the latest version: no update to add.
6. Put your headset on and click **PLAY**.

### You already have my VR mod: update

1. Close the game and MGEN.
2. Download your zip. Right-click it > **Extract All** (a new folder, not over the old one).
3. Double-click `INSTALL-BODYCAM-VR.bat`.
4. Press your language on the first screen: it becomes the language of the mod.
5. Click **Update / repair**. The game is not downloaded again.
6. Start with the **BODYCAM VR** icon on your Desktop.

[![First screen](images/LANGUE.png)](images/LANGUE.png)

**Zombie mode.** If you installed it with version 0.2.3, the same **Update / repair** button updates it too. The big zombie file (pak) does not change and nothing is downloaded again: only the scripts of the zombie mod (UE4SS) change. The button does **not** update the zombie mode if the installer does not recognise it: then a button **Add the zombie mode** or **Rebuild the zombie mode** stays on screen. That button downloads 62 GB again.

The zombie mode changes in this version:
- **Scarecrow and mummy** (Trenches map), 1 to 3 visits depending on the level. They are tough: about 40 AK bullets each in solo.
- **Jump scare:** the mummy can appear right in front of your face with a scream. To turn this off: in the headset menu, Script UI > BODYCAM VR > **Zombie**, untick **Jump scares**. The mummy still comes; it appears at a distance and never jumps in your face.
- **Extraction:** red smoke marks the zone, then turns green with a horn when it opens. It opens as soon as the giant is dead.
- **End of game:** on the big screen, pick the next level with a stick, then A.
- **Bombs:** in Normal the mission counts even if the bombs explode; Hard needs at least 1 defused, Nightmare 2.
- **Giant:** the ground shakes at each of its steps, harder when it is close.

**Kept after an update:** your choices for manual reloading, vibrations, sound, aiming and preferred hand. Your old settings folder is set aside, not deleted.

**Replaced by the package:** recoil, weapon animation and hand poses, lamps and beams, item wheel. The mod comes back to Performance mode. The spectator camera is off again.

**Now on:** Zeus (if you had turned it off and it is off after the update, tick "MGEN Zeus"). Ambidextrous, if you had never chosen. To go back to right-handed: Script UI > BODYCAM VR > Hands > "The weapon goes from one hand to the other" > No, then restart the game.

**Nothing updates by itself.** Come back to this page; the version number is in the zip name.

**Change the language later:** in the headset, press both sticks (keyboard: Insert), open "Script UI" (under LuaLoader), line "Language / Langue". Or run `INSTALL-BODYCAM-VR.bat` again.

### What's new

- **Item wheel:** hold R3 (press the right stick in) to open a wheel: every item, weapons included, sits in a 3D bubble. Touch a bubble or use the right stick, then release R3. The mod now starts in Performance mode: a wheel instead of holsters, no visible body. The Full mode is still in the menu. The update puts you back on Performance.
- **Better weapons:** improved grips and poses, pump-action shotguns, two-handed pistols, UZI / MP9.
- **Ambidextrous, on at the start.** The weapon can be carried and fired with the right hand or the left. To pass it to the other hand: bring your free hand close to the weapon and click its grip twice, quickly. A single press still holds the weapon with both hands. Limits: firearms only (not the knife, grenade or drone), Performance mode only, and manual reloading stays with the right hand.
- **The wrist bends under the weight.** With a weapon held in one hand, the wrist slowly bends: heavy weapons more, pistols very little.
- Narrow lamp: the doubling of the spot is reduced.
- **Two zips:** English by default or French by default.
- The weapon light and the head lamp now have a wide beam and a narrow beam; both ends are fixed. To go from wide to narrow: left hand near the weapon light, without the grip, hold the left trigger and turn your wrist. There are 8 steps, a small vibration at each step, and the position is kept from one game to the next. A short press still turns the light on or off.

### Good to know

- **Zeus (frame generation) is on from the first start.** It picks x2, x3 or x4 by itself, depending on what your PC can sustain. Nothing to set. To turn it off or on: in the headset, UEVR menu, "Script UI" page, at the very top, "MGEN Zeus" box; your choice is kept. If the game crashes twice in a row when Zeus starts or when entering a map, Zeus stays off at the next start and the menu tells you: tick the box to turn it back on. With Zeus on, the weapon may leave transparent trails and its outline may shimmer a little, especially in x4 and on bright maps: that is our next piece of work.
- **Tried only on:** an NVIDIA RTX 5070 Ti (16 GB), Quest 3 through Virtual Desktop, 72 Hz. Smaller cards, cards without DLSS (GTX), AMD, Intel, Quest Link and SteamVR: not tried, so I promise nothing for them. If you try one and it crashes or stutters, turn the "MGEN Zeus" box off.
- **Zombie mode cards are written in both languages** (French first).
- **Do not change "Resolution Scale" during a game:** Zeus stops until the next launch of the game.
- **The spectator camera is off at the start.** It films your game from outside, to record it or stream it, and it needs a powerful PC. To turn it on for one session: press F10. To keep it on: in the headset menu, open Script UI, unfold "SPECTATOR CAMERA (MGEN Director Cam)" and tick "Camera active". An update turns the camera off again: if you used it, turn it back on.
- **An error message may appear when you close the game.** It comes after the game is over.

> **Test version.** Never tried on another PC than mine. Something wrong? [Tell me here](../../issues/new/choose).

### Guide and pictures

| Install | Play zombies |
|---|---|
| [![Install](images/INSTALL-EN.png)](images/INSTALL-EN.png) | [![Play zombies](images/ZOMBIE-EN.png)](images/ZOMBIE-EN.png) |

**[Full guide](GUIDE-EN.md)** · [PDF](GUIDE-EN.pdf)

- **You already have the old Bodycam (0.8.12)?** It is not downloaded again: click **I already have the old Bodycam** if it is not found by itself.
- **No game file is in the zip.** Steam downloads the game with your own account.
- **Your normal Steam version of Bodycam is never touched.** To go back: the same file, then **Uninstall**.
- Not official. Bodycam is a game by Reissad Studio. Thanks to praydog (UEVR) and to everyone listed in the zip (`files/licences/CREDITS.txt`).

---

## Français

[Back to English](#english)

Bodycam en réalité virtuelle, avec un mode zombie. Windows 10 / 11.

> ### Soutenir ce mod
> Je dépense de l'argent de ma poche pour créer ce mod. Si tu le peux, ton soutien m'aide à continuer à le développer et à créer d'autres mods : **[faire un don](https://streamlabs.com/mikegyvr/tip)**.
> Un problème ou un bug ? **[Viens me le dire sur mon Discord](https://discord.gg/b9b4t8HUGF)** pour que je puisse le corriger.

### Quel zip ?

| Télécharger | Langue au départ |
|---|---|
| **[⬇ BodycamVR-0.2.6-FR.zip](../../releases/download/v0.2.6/BodycamVR-0.2.6-FR.zip)** | Français |
| **[⬇ BodycamVR-0.2.6-EN.zip](../../releases/download/v0.2.6/BodycamVR-0.2.6-EN.zip)** | English |

- Prends-en **un seul**. Même mod, mêmes fichiers : seule la langue choisie au départ change (installateur, menu du casque, mode zombie).
- Tu peux encore changer de langue sur le premier écran, ou plus tard dans le menu du casque.
- Ne prends pas « Source code ».

### Nouveau joueur : installer

1. Achète Bodycam sur Steam. Il faut 180 Go libres pendant l'installation ; **85 Go restent utilisés** (65 Go sans le mode zombie). Nouveau en 0.2.5 : tu peux mettre le jeu sur un autre disque (**Choisir le disque** avant l'installation, **Changer de disque** après) ; Steam demande encore de la place sur son propre disque pendant le téléchargement (environ 60 Go).
2. Télécharge ton zip. Clic droit dessus > **Extraire tout**.
3. Double-clique sur `INSTALL-BODYCAM-VR.bat`.
4. Appuie sur ta langue au premier écran.
5. Clique sur **INSTALLER**. Tout s'enchaîne. C'est déjà la dernière version : aucune mise à jour à ajouter.
6. Mets ton casque et clique sur **JOUER**.

### Tu as déjà mon mode VR : mettre à jour

1. Ferme le jeu et MGEN.
2. Télécharge ton zip. Clic droit dessus > **Extraire tout** (un nouveau dossier, pas par-dessus l'ancien).
3. Double-clique sur `INSTALL-BODYCAM-VR.bat`.
4. Appuie sur ta langue au premier écran : elle devient la langue du mod.
5. Clique sur **Mettre à jour / réparer**. Le jeu n'est pas retéléchargé.
6. Lance avec l'icône **BODYCAM VR** de ton Bureau.

[![Premier écran](images/LANGUE-FR.png)](images/LANGUE-FR.png)

**Mode zombie.** Si tu l'avais installé avec la version 0.2.3, le même bouton **Mettre à jour / réparer** le met aussi à jour. Le gros fichier zombie (pak) ne change pas et rien n'est retéléchargé : seuls les scripts du mod zombie (UE4SS) changent. Le bouton ne met **pas** le mode zombie à jour si l'installateur ne le reconnaît pas : un bouton **Ajouter le mode zombie** ou **Refaire le mode zombie** reste alors affiché. Ce bouton retélécharge 62 Go.

Le mode zombie change dans cette version :
- **Épouvantail et momie** (carte Trenches), 1 à 3 visites selon le niveau. Ils sont résistants : environ 40 balles d'AK chacun en solo.
- **Screamer :** la momie peut surgir juste devant ton visage avec un cri. Pour l'enlever : dans le menu du casque, Script UI > BODYCAM VR > **Zombie**, décoche **Jump scares**. La momie vient quand même ; elle apparaît à distance, sans surgir devant ton visage.
- **Extraction :** une fumée rouge marque la zone, puis passe au vert avec une corne quand elle ouvre. Elle ouvre dès que le géant est mort.
- **Fin de partie :** sur l'écran géant, choisis le niveau suivant avec un stick, puis A.
- **Bombes :** en Normal la mission compte même si les bombes explosent ; en Difficile il faut en désamorcer au moins 1, en Cauchemar 2.
- **Géant :** le sol tremble à chacun de ses pas, plus fort quand il est près.

**Gardé après une mise à jour :** tes choix de rechargement manuel, vibrations, son, visée et main préférée. Ton ancien dossier de réglages est mis de côté, pas effacé.

**Remplacé par le paquet :** recul, animation et poses des armes, lampes et faisceaux, roue des objets. Le mod revient en mode Performance. La caméra spectateur est de nouveau éteinte.

**Maintenant allumés :** Zeus (si tu l'avais éteint et qu'il est éteint après la mise à jour, coche « MGEN Zeus »). L'ambidextre, si tu n'avais jamais choisi. Pour revenir en droitier : Script UI > BODYCAM VR > Mains > « L'arme passe d'une main à l'autre » > Non, puis relance le jeu.

**Rien ne se met à jour tout seul.** Repasse sur cette page ; le numéro de version est dans le nom du zip.

**Changer la langue plus tard :** dans le casque, appuie sur les deux sticks (clavier : Inser), ouvre « Script UI » (sous LuaLoader), ligne « Language / Langue ». Ou relance `INSTALL-BODYCAM-VR.bat`.

### Nouveautés

- **Roue des objets :** maintiens R3 (appuie sur le stick droit) pour l'ouvrir : chaque objet, armes comprises, est dans une bulle 3D. Touche une bulle ou utilise le stick droit, puis relâche R3. Le mod démarre maintenant en mode Performance : une roue à la place des étuis, sans corps visible. Le mode Complet se choisit toujours dans le menu. La mise à jour te remet sur Performance.
- **Armes améliorées :** prises et poses, fusils à pompe, pistolets à deux mains, UZI / MP9.
- **Ambidextre, allumé au départ.** L'arme peut être portée et tirée de la main droite ou de la gauche. Pour la passer à l'autre main : approche ta main libre de l'arme et fais deux clics rapides de son grip. Un seul appui sert toujours à tenir l'arme à deux mains. Limites : armes à feu seulement (pas le couteau, la grenade ni le drone), mode Performance seulement, et le rechargement manuel reste à la main droite.
- **Le poignet plie sous le poids.** Avec une arme tenue à une main, le poignet plie peu à peu : les armes lourdes plus, les pistolets très peu.
- Lampe serrée : le dédoublement de la tache est réduit.
- **Deux zips :** anglais par défaut ou français par défaut.
- La lampe d'arme et la lampe frontale ont maintenant un faisceau large et un faisceau serré ; les deux bouts sont fixés. Pour passer du large au serré : main gauche près de la lampe de l'arme, sans le grip, gâchette gauche tenue, tourne le poignet. Il y a 8 crans, une petite vibration à chaque cran, et la position est gardée d'une partie à l'autre. Un appui court allume ou éteint toujours la lampe.

### Bon à savoir

- **Zeus (génération d'images) est allumé dès le premier lancement.** Il choisit tout seul entre x2, x3 et x4, selon ce que ton PC arrive à tenir. Rien à régler. Pour l'éteindre ou le rallumer : dans le casque, menu UEVR, page « Script UI », tout en haut, case « MGEN Zeus » ; ton choix est gardé. Si le jeu plante deux fois de suite au démarrage de Zeus ou à l'arrivée dans une carte, Zeus reste éteint au lancement suivant et le menu te le dit : coche la case pour le rallumer. Avec Zeus, l'arme peut laisser des traînées transparentes et son contour peut onduler un peu, surtout en x4 et sur les cartes claires : c'est notre prochain chantier.
- **Essayé seulement sur :** une NVIDIA RTX 5070 Ti (16 Go), Quest 3 par Virtual Desktop, 72 Hz. Cartes plus petites, cartes sans DLSS (GTX), AMD, Intel, Quest Link et SteamVR : pas essayé, donc je ne promets rien. Si tu en essaies une et que ça plante ou saccade, décoche la case « MGEN Zeus ».
- **Les cartes du mode zombie sont écrites dans les deux langues** (le français en premier).
- **Ne change pas « Resolution Scale » pendant une partie :** Zeus s'arrête jusqu'au prochain lancement du jeu.
- **La caméra spectateur est éteinte au départ.** Elle filme ta partie vue de l'extérieur, pour l'enregistrer ou la diffuser, et elle demande un PC puissant. Pour l'allumer le temps d'une séance : appuie sur F10. Pour la garder allumée : dans le menu du casque, ouvre Script UI, déplie « CAMERA SPECTATEUR (MGEN Director Cam) » et coche « Camera active ». Une mise à jour éteint de nouveau la caméra : si tu t'en servais, rallume-la.
- **Un message d'erreur peut apparaître quand tu fermes le jeu.** Il arrive après la partie.

> **Version d'essai.** Jamais essayée sur un autre PC que le mien. Un problème ? [Dis-le ici](../../issues/new/choose).

### Guide et images

| Installer | Jouer aux zombies |
|---|---|
| [![Installer](images/INSTALL-FR.png)](images/INSTALL-FR.png) | [![Jouer aux zombies](images/ZOMBIE-FR.png)](images/ZOMBIE-FR.png) |

**[Guide complet](GUIDE-FR.md)** · [PDF](GUIDE-FR.pdf)

- **Tu as déjà l'ancienne version de Bodycam (0.8.12) ?** Elle n'est pas retéléchargée : clique **J'ai déjà l'ancienne Bodycam** si elle n'est pas trouvée toute seule.
- **Aucun fichier du jeu n'est dans le zip.** Steam télécharge le jeu avec ton compte.
- **Ta version normale de Bodycam sur Steam n'est jamais touchée.** Pour revenir en arrière : le même fichier, puis **Désinstaller**.
- Paquet non officiel. Bodycam est un jeu de Reissad Studio. Merci à praydog (UEVR) et à tous ceux cités dans le zip (`files/licences/CREDITS.txt`).
