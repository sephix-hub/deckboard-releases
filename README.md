<p align="center">
  <img src="docs/logo.png" width="96" alt="Logo AudioDeck">
</p>

<h1 align="center">AudioDeck</h1>

<p align="center">
  <b>Le volume de chaque application, sous vos doigts.</b><br>
  La musique sur une molette, Discord sur une autre, le jeu sur une troisième.<br>
  Des touches pour couper le micro, changer de sortie ou lancer une action, sans quitter ce que vous faites.
</p>

<p align="center">
  <a href="https://github.com/sephix-hub/deckboard-releases/raw/main/v0.9.5/AudioDeck-Setup-0.9.5.exe"><b>⬇ Télécharger AudioDeck</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sephix-hub/deckboard-releases/raw/main/v0.9.5/AudioDeck-0.9.5-portable.zip">Version portable</a>
  <br>Windows 10 et 11 (64 bits) · sans droits administrateur · se met à jour tout seul
</p>

<p align="center"><img src="docs/fenetre.png" width="880" alt="La fenêtre d'AudioDeck avec un contrôleur : une molette par application, des touches et le master"></p>

---

## Ce que fait AudioDeck

AudioDeck relie un contrôleur physique (molettes, faders, boutons) au son de Windows.
Chaque commande pilote ce que vous voulez : une application, le micro, la sortie, le volume général.
Fini le mélangeur de volume de Windows au milieu d'une partie ou d'un appel.

### 🎚️ Un volume par application
- Glissez une application sur une tranche : sa molette ou son fader règle **son** volume, rien d'autre.
- Une tranche peut suivre **l'appli active** (celle au premier plan), regrouper « autres applis », les sons système, le micro ou le master.
- Les anneaux de LED et les voyants montrent le niveau et l'état muet en direct.

### ⌨️ Des touches qui font tout
Appui court, appui long ou double appui, chaque touche peut :
- couper une application, le micro ou tout le son ;
- passer du casque aux enceintes, ou envoyer une application sur une autre sortie ;
- piloter la musique (lecture, pause, suivant) ;
- envoyer un raccourci clavier ou écrire un texte ;
- ouvrir un site, un dossier ou un programme ;
- changer de profil ou rappeler une **scène** (plusieurs volumes d'un coup).

### 🎮 Des profils qui suivent ce que vous faites
- Un profil « Jeu », un profil « Stream », un profil « Réunion »… chacun avec ses réglages.
- AudioDeck **détecte le jeu en cours** et peut changer de profil tout seul.

### 🖥️ Le tableau de bord
<p align="center"><img src="docs/tableau-de-bord.png" width="760" alt="Le tableau de bord : une colonne par piste, le master, la musique en cours"></p>

Une vue des pistes dans sa propre fenêtre, à poser dans un coin ou en plein écran sur un petit écran dédié.
Elle reste ouverte quand la fenêtre principale est fermée, et se pilote à la souris :
jauges, touches Muet, master, profils, musique en cours et scènes.

### ✨ Et aussi
- **Notification à l'écran** : une petite carte discrète quand vous tournez une molette, et la pochette du morceau qui commence.
- **Baisse automatique de la musique** quand vos amis parlent sur Discord, puis remontée en douceur.
- **Télécommande sur téléphone** : vos tranches, touches, scènes et profils dans le navigateur du téléphone, sur le même Wi-Fi. Rien à installer, appairage par QR code.
- **Plugins** pour ajouter vos propres actions.
- **Mode prudent** pour les pilotes audio fragiles (voir plus bas).

## Contrôleurs compatibles

| Contrôleur | Comment |
| --- | --- |
| **Arduino, ESP32…** (port série) | Le programme de l'atelier AudioDeck, ou un montage **deej** existant |
| **Behringer X-Touch Mini** | Détectée toute seule, anneaux de LED et voyants compris |
| **Autres contrôleurs MIDI** (Korg nanoKONTROL, Akai MIDImix…) | Un assistant apprend ses commandes en quelques secondes |
| **Pas encore de matériel ?** | Le contrôleur virtuel permet de tout essayer à l'écran |

## Installer

1. Téléchargez l'installateur avec le lien en haut de cette page et lancez-le.
2. Un petit assistant vous guide au premier lancement : contrôleur, applications, touches.
3. C'est tout. AudioDeck vit ensuite dans la zone de notification, près de l'horloge.
   Fermer sa fenêtre ne l'arrête pas ; il peut démarrer avec Windows (Réglages › Général).

La version portable se lance sans installation, mais ne se met pas à jour toute seule.

## Mises à jour automatiques et signées

AudioDeck vérifie ce dépôt toutes les 6 heures, télécharge la nouvelle version en arrière-plan
et l'installe au démarrage suivant, en quelques secondes, sans toucher à vos réglages.
Chaque version est **signée** par l'auteur : un fichier modifié ou venu d'ailleurs est refusé.
Tout se règle dans **Réglages › Mises à jour**.

## Le son de votre PC coupe ou plante ?

Activez **Réglages › Son et jeux › Mode prudent**. AudioDeck n'utilise alors plus les fonctions cachées de Windows
(sortie par application, changement de périphérique par défaut), qui fatiguent certains pilotes
(Realtek, Nahimic, Sonic Studio, casques USB). Volumes, touches et voyants marchent normalement.

Un autre souci ? Page **Journal** › **Copier le diagnostic**, et joignez-le à votre message.

---

<details>
<summary><b>Historique des versions</b></summary>

| Version | Nouveautés |
| --- | --- |
| 0.9.5 | « Lancer AudioDeck avec Windows » montre le vrai état |
| 0.9.4 | Tableau de bord dans sa propre fenêtre |
| 0.9.3 | Moins de sollicitations du pilote audio, mode prudent |
| 0.9.2 | Mises à jour automatiques depuis ce dépôt |
| 0.9.1 | Fenêtre de réglage des commandes, réglages rangés par rubriques, assistant de démarrage |

Vous avez la 0.9.1 ? Installez la dernière version une fois à la main : la 0.9.1 cherchait ses mises à jour à une ancienne adresse.
</details>

<details>
<summary><b>Pour l'auteur : publier une version</b></summary>

1. `AudioDeck.exe --sign-release AudioDeck-Setup-x.y.z.exe x.y.z "https://raw.githubusercontent.com/sephix-hub/deckboard-releases/main/vx.y.z/AudioDeck-Setup-x.y.z.exe" cle-privee-mises-a-jour.txt "Ce qui change"`
2. Déposer l'installateur et le zip portable dans `vx.y.z/`.
3. Remplacer `latest.json` à la racine par celui qui vient d'être écrit, et mettre à jour les liens de téléchargement en haut de ce README.

La clé privée ne va **jamais** dans ce dépôt.
</details>
