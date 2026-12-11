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
4. Choisis ton casque. Si tu ne veux pas du mode zombie, décoche sa case. Clique **INSTALLER** : tout s'enchaîne.
5. À la fin, mets ton casque et clique **JOUER**.

## Tu as déjà l'ancienne Bodycam (0.8.12)

Même fichier, même bouton INSTALLER : elle n'est pas retéléchargée. Si l'installateur ne la trouve pas tout seul, clique **J'ai déjà l'ancienne Bodycam** et montre son dossier.

- Si elle est à la place du jeu Steam (`steamapps\common\Bodycam`), il la copie à part, pour que Steam ne la mette pas à jour. La copie prend 60 Go ; la tienne n'est pas touchée.
- Si elle est dans le dossier de téléchargement de la console Steam (`steamapps\content`), il la range dans `Bodycam_VR`, à la racine du disque.
- Ailleurs, elle sert là où elle est. Désinstaller ne l'efface jamais.

## Ce que fait l'installation

| Étape | Ce qui se passe | Durée |
|---|---|---|
| Vérifier le PC | Le zip est complet, Steam est là, il y a la place. Rien n'est changé. | 1 min |
| Ancienne Bodycam | Steam télécharge la version 0.8.12, sans anti-triche, avec ton compte (60 Go). Elle est rangée dans un dossier à part. | selon ta ligne |
| Mod VR | MGEN, le profil VR et l'icône BODYCAM VR : **tu peux déjà jouer**. Ton ancien profil VR, si tu en as un, est gardé à côté. S'il manque à Windows des composants Microsoft, ils sont installés : clique Oui. | 1 min |
| Fichiers du mode zombie | Steam télécharge la version 0.9 (62 Go). Elle sert seulement de réserve : elle n'est jamais lancée ni modifiée. | selon ta ligne |
| Mode zombie | Il est fabriqué sur ton PC à partir de ces fichiers. Aucun fichier du jeu n'est dans le zip. | 10 à 30 min |
| Ménage | La réserve de 62 Go est effacée, sauf si tu as décoché la case. | 1 min |

Tu peux arrêter à tout moment : la prochaine fois, ça reprend où ça en était. Si le mode zombie ne s'installe pas, la VR marche quand même.

## Jouer

- Toujours avec l'icône **BODYCAM VR** du Bureau. **Jamais depuis Steam** : c'est l'autre version, celle avec l'anti-triche.
- Le mode zombie : voir [Jouer aux zombies](#jouer-aux-zombies).
- Menu du mod VR : appuie sur les deux sticks en même temps, ou touche `Inser` du clavier. La page **FrameGen**, entrée **MGEN Zeus**, règle les images générées (x2, x3). Elle demande le choix OpenXR.

## Jouer à plusieurs

- **Pas encore essayé.** Chacun doit installer ce paquet, dans la même version (elle est écrite dans le nom du zip).

## Mettre à jour, réparer, désinstaller

Extrais le nouveau zip, double-clique sur `INSTALL-BODYCAM-VR.bat`, puis **Mettre à jour / réparer**. Si seul le mod a changé, il n'y a rien à retélécharger. Pour ajouter le mode zombie après coup : le même fichier, puis **Ajouter le mode zombie**.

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
