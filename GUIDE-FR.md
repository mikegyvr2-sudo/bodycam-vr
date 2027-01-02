# BODYCAM VR

Le guide complet.

[Retour à la page de téléchargement](README.md) · [Le même guide en PDF](GUIDE-FR.pdf) · [English](GUIDE-EN.md)

## Ce qu'il te faut

- **Bodycam acheté sur Steam.** Pas besoin de l'avoir installé.
- **Un casque VR** branché au PC, ou sans fil (Virtual Desktop, Steam Link, Air Link).
- **180 Go libres** sur le disque où est Steam, mais seulement pendant l'installation : il faut télécharger la version 0.9 pour en sortir le mode zombie. L'installateur garde seulement le mode zombie et efface le reste : **à la fin, il reste 85 Go utilisés.** Sans le mode zombie : 65 Go.
- **Internet** : Steam télécharge 60 Go pour le jeu, puis 62 pour le mode zombie. Le zip, lui, est petit.

## Installer

1. Ouvre Steam et connecte-toi.
2. Clic droit sur le zip > **« Extraire tout »**. Ne lance rien depuis l'intérieur du zip.
3. Double-clique sur `INSTALL-BODYCAM-VR.bat`. Si Windows affiche un écran bleu : « Informations complémentaires » > « Exécuter quand même ».
4. **Choisis ta langue** (English ou Français) sur le premier écran : ce choix règle aussi le menu dans le jeu.
5. Choisis ton casque. Si tu ne veux pas du mode zombie, décoche sa case. Clique **INSTALLER** : tout s'enchaîne.
6. À la fin, mets ton casque et clique **JOUER**.

## Choisir le disque du jeu

Par défaut, le jeu va sur le disque de Steam. Tu peux en choisir un autre : **Choisir le disque** avant l'installation, **Changer de disque** après. Steam télécharge toujours sur son propre disque (environ 60 Go) et il y faut encore cette place pendant le téléchargement ; le jeu est ensuite déplacé.

## Tu as déjà l'ancienne version de Bodycam (0.8.12)

Même fichier, même bouton INSTALLER : elle n'est pas retéléchargée. Si l'installateur ne la trouve pas tout seul, clique **J'ai déjà l'ancienne Bodycam** et montre son dossier.

- Si elle est à la place du jeu Steam (`steamapps\common\Bodycam`), il la copie à part, pour que Steam ne la mette pas à jour. La copie prend 60 Go ; la tienne n'est pas touchée.
- Si elle est dans le dossier de téléchargement de la console Steam (`steamapps\content`), il la range dans `Bodycam_VR`, à la racine du disque.
- Ailleurs, elle sert là où elle est. Désinstaller ne l'efface jamais.

## Ce que fait l'installation

| Étape | Ce qui se passe | Durée |
|---|---|---|
| Vérifier le PC | Le zip est complet, Steam est là, il y a la place. Rien n'est changé. | 1 min |
| Ancienne version de Bodycam | Steam télécharge la version 0.8.12, sans anti-triche, avec ton compte (60 Go). Elle est rangée dans un dossier à part. | selon ta ligne |
| Mod VR | MGEN, le profil VR et l'icône BODYCAM VR : **tu peux déjà jouer**. Ton ancien profil VR, si tu en as un, est gardé à côté. S'il manque à Windows des composants Microsoft, ils sont installés : clique Oui. | 1 min |
| Fichiers du mode zombie | Steam télécharge la version 0.9 (62 Go). Elle sert seulement de réserve : elle n'est jamais lancée ni modifiée. | selon ta ligne |
| Mode zombie | Il est fabriqué sur ton PC à partir de ces fichiers. Aucun fichier du jeu n'est dans le zip. | 10 à 30 min |
| Ménage | La réserve de 62 Go est effacée, sauf si tu as décoché la case. | 1 min |

Tu peux arrêter à tout moment : la prochaine fois, ça reprend où ça en était. Si le mode zombie ne s'installe pas, la VR marche quand même.

## Jouer

- Avant la première partie en VR : ouvre **Bodycam sans VR**, dans les options graphiques coupe la génération d'images du jeu si elle est allumée, quitte, puis lance **BODYCAM VR**.
- Toujours avec l'icône **BODYCAM VR** du Bureau. **Jamais depuis Steam** : c'est l'autre version, celle avec l'anti-triche.
- Le mode zombie : voir [Jouer aux zombies](#jouer-aux-zombies).
- Menu du mod VR : appuie sur les deux sticks en même temps, ou touche `Inser` du clavier. **MGEN Zeus** est la génération d'images. Elle choisit seule entre x2, x3 et x4. Elle demande le choix OpenXR.

## Jouer à plusieurs

- **Pas encore essayé.** Chacun doit installer ce paquet, dans la même version (elle est écrite dans le nom du zip).

## À savoir en plus

- **Objets :** ils se prennent avec une roue, en maintenant le stick droit enfoncé. Les étuis et le corps visible ne sont plus là.
- **Zeus (génération d'images) est allumé dès le premier lancement.** Il choisit tout seul entre x2, x3 et x4, selon ce que ton PC arrive à tenir. Rien à régler. Pour l'éteindre ou le rallumer : dans le casque, menu UEVR, page « Script UI », tout en haut, case « MGEN Zeus » ; ton choix est gardé. Si le jeu plante deux fois de suite au démarrage de Zeus ou à l'arrivée dans une carte, Zeus reste éteint au lancement suivant et le menu te le dit : coche la case pour le rallumer. Avec Zeus, l'arme peut laisser des traînées transparentes et son contour peut onduler un peu, surtout en x4 et sur les cartes claires : c'est notre prochain chantier. Lampe serrée : le dédoublement de la tache est réduit.
- **Essayé seulement sur :** une NVIDIA RTX 5070 Ti (16 Go), Quest 3 par Virtual Desktop, 72 Hz. Cartes plus petites, cartes sans DLSS (GTX), AMD, Intel, Quest Link et SteamVR : pas essayé, donc je ne promets rien. Si tu en essaies une et que ça plante ou saccade, décoche la case « MGEN Zeus ».
- **Ne change pas « Resolution Scale » pendant une partie :** Zeus s'arrête jusqu'au prochain lancement du jeu.
- **La caméra spectateur est éteinte au départ.** Elle filme ta partie vue de l'extérieur, pour l'enregistrer ou la diffuser, et elle demande un PC puissant. Pour l'allumer le temps d'une séance : appuie sur F10. Pour la garder allumée : dans le menu du casque, ouvre Script UI, déplie « CAMERA SPECTATEUR (MGEN Director Cam) » et coche « Camera active ». Une mise à jour éteint de nouveau la caméra : si tu t'en servais, rallume-la.
- **Un message d'erreur peut apparaître quand tu fermes le jeu.** Il arrive après la partie.
- **Les cartes du mode zombie sont écrites dans les deux langues** (le français en premier).
- **Lampe d'arme :** du faisceau large au serré : main gauche près de la lampe, sans le grip, gâchette gauche tenue, tourne le poignet (8 crans, une petite vibration chacun, gardé d'une partie à l'autre). Tourne vers la droite, comme on serre une vis, pour un faisceau plus serré. Si ton arme est dans la main gauche, ta main libre est la droite : même geste avec elle. Un appui court allume ou éteint toujours la lampe.

## Mettre à jour, réparer, désinstaller

Tu as déjà le mod ? Mise à jour en 7 étapes :

1. Ferme le jeu et MGEN.
2. Télécharge le dernier zip, -FR ou -EN selon ta langue.
3. Clic droit dessus > **Extraire tout**.
4. Double-clique sur `INSTALL-BODYCAM-VR.bat`.
5. Choisis ta langue (premier écran).
6. Clique sur **Mettre à jour / réparer**.
7. Lance le jeu avec l'icône **BODYCAM VR** de ton Bureau.

**Gardé après la mise à jour :** tes choix de rechargement manuel, vibrations, son, visée et main préférée. **L'ambidextre est maintenant allumé, aussi pour toi si tu n'avais jamais choisi.** Un choix déjà fait est gardé. Pour revenir en droitier : dans le menu du casque, ouvre Script UI > BODYCAM VR > Mains > « L'arme passe d'une main à l'autre » > Non, puis relance le jeu. **Remplacé par le paquet :** recul, animation et poses des armes, lampes et leurs deux bouts de faisceau (tu passes de l'un à l'autre avec le poignet), et la façon de porter tes objets (roue des objets). Ils sont déjà réglés pour toi et ne se modifient pas. **Zeus s'allume maintenant tout seul.** S'il est éteint après la mise à jour parce que tu l'avais éteint, coche la case « MGEN Zeus ».

**Le mode zombie change :** épouvantail et momie, nouvelle extraction, nouvelle règle des bombes, pas du géant. Pour enlever le screamer de la momie : Script UI > BODYCAM VR > Zombie, décoche **Jump scares** (la momie vient quand même).

**Mode zombie :** installé avec la 0.2.3, il est mis à jour par le même bouton « Mettre à jour / réparer » (scripts seulement, même pak, rien à retélécharger). Si un bouton « Ajouter » ou « Refaire le mode zombie » reste affiché, il n'a pas été mis à jour ; ce bouton retélécharge 62 Go. **Changer la langue plus tard :** Appuie sur les deux sticks en même temps (clavier : Inser). Dans la liste de gauche, sous LuaLoader, ouvre « Script UI ». Juste sous MGEN Zeus, ou tout en haut si Zeus n'est pas affiché, tu trouves « Language / Langue : English | Français » : ouvre la liste à côté et choisis ta langue. Toutes nos pages changent aussitôt, sans relancer. Ou relance `INSTALL-BODYCAM-VR.bat` et choisis l'autre langue.

Si seul le mod a changé, il n'y a rien à retélécharger. Pour ajouter le mode zombie après coup : le même fichier, puis **Ajouter le mode zombie**.

Pour désinstaller : le même fichier, puis **Désinstaller**. Ton ancien profil VR est remis à sa place. Ta version de Bodycam sur Steam et tes sauvegardes ne sont jamais touchées.

## Si ça bloque

| Tu vois | Fais ceci |
|---|---|
| « Extrais tout le zip » | Tu as lancé le fichier depuis l'intérieur du zip. Clic droit sur le zip > « Extraire tout ». |
| Pas assez de place | Libère de la place sur le disque de Steam, puis « Vérifier à nouveau ». |
| Steam ne démarre pas tout seul | Suis l'encadré qui s'affiche : `Windows + R`, écris `steam://nav/console`, `Entrée`. Dans la case tout en bas : `Ctrl+V`, `Entrée`. |
| « Steam refuse ce téléchargement » | Le compte Steam ouvert doit posséder Bodycam. |
| Le téléchargement s'est coupé | Relance : Steam ne reprend que ce qui manque. |
| « Arrêt de sécurité » | Quelque chose d'inattendu a été trouvé. Rien n'a été changé. N'efface rien, envoie le journal. |
| L'antivirus bloque un fichier | Le mod entre dans le jeu, certains antivirus s'en méfient. Autorise le dossier du jeu si tu fais confiance au paquet, puis relance. |
| « Le jeu a changé » | L'ancienne version n'est plus la bonne. Relance l'installation : elle répare. |
| « Le manifeste ne correspond pas au programme MGEN installé. » | Les fichiers de MGEN ne sont pas ceux que le paquet attend. Relance `INSTALL-BODYCAM-VR.bat`, puis clique « Update / repair ». |
| « Argument MGEN inconnu. » | MGEN a été lancé avec une option qu'il ne connaît pas. Relance le jeu depuis le raccourci BODYCAM VR ; si ça revient, lance `INSTALL-BODYCAM-VR.bat` et clique « Update / repair ». |

> Besoin d'aide ? Clique « Ouvrir le journal » et envoie le fichier à MikeGyVR. Ton nom d'utilisateur Windows y est caché ; relis-le quand même avant.
>
> **[Signaler un problème](../../issues/new/choose)**

## Jouer aux zombies

Sur la carte Trenches.

1. Lance **BODYCAM VR**, l'icône de ton Bureau.
   - La VR démarre toute seule.
2. Dans la salle de départ, ouvre la tablette : **Jouer > Host**.
   - Choisis la carte zombie **Trenches** avec **A**, puis lance.
3. Trois niveaux : **Normal, Difficile, Cauchemar**.
   - 3 victoires en Normal ouvrent Difficile ; 3 victoires en Difficile ouvrent Cauchemar.
4. Au départ, **ouvre la caisse devant toi**.
   - Elle donne les cartes de la partie : bonus, malus et mission. Lis-les : les zombies attendent.
5. **Réussis ta mission.** Elle est tirée au sort, comme le brouillard ou la nuit.
   - **Générateurs** : trouve les 4 au bruit d'étincelles. Reste collé 10 secondes à chacun. À plusieurs, l'ordre est secret : un mauvais s'éteint au bout de 30 secondes.
   - **Bombes** : prends la bombe en main, gâchette au rythme du bip, 4 fois de suite. Une faute, et tu recommences. 90 secondes par bombe.
   - **Tenir la zone** : va dans la zone et restes-y jusqu'au bout.
6. **Les prêtres relèvent les morts.**
   - Tue-les en premier, en visant la tête.
7. **La fin** : un géant arrive, puis la zone d'extraction s'ouvre, en vert.
   - Reste dedans jusqu'au départ.

**Bon à savoir**

- **A** valide dans tous les menus.
- Lampe frontale : paume gauche sur le front, 2 secondes.
- Vision nocturne : main gauche sur le front, gâchette gauche. Une fois : blanc. Deux fois : vert. Pas en Difficile ni en Cauchemar.

## Tout en images

<p><img src="images/INSTALL-FR.png" width="49%"> <img src="images/ZOMBIE-FR.png" width="49%"></p>
