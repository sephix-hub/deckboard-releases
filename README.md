<p align="center">
  <img src="docs/logo.png" width="96" alt="Logo AudioDeck">
</p>

<h1 align="center">AudioDeck</h1>

<p align="center">
  <b>Un volume par application, sous vos doigts.</b><br>
  Molettes, faders, touches et voyants pour régler Discord, votre jeu, la musique et le micro sans quitter ce que vous faites.
</p>

<p align="center">
  <a href="https://github.com/sephix-hub/deckboard-releases/raw/main/v0.9.5/AudioDeck-Setup-0.9.5.exe"><b>⬇ Installer AudioDeck</b></a> (version 0.9.5)
  &nbsp;·&nbsp;
  <a href="https://github.com/sephix-hub/deckboard-releases/raw/main/v0.9.5/AudioDeck-0.9.5-portable.zip"><b>⬇ Version portable</b></a>
  <br>Windows 10 / 11 (64 bits) &nbsp;·&nbsp; sans droits administrateur
</p>

<p align="center"><img src="docs/reglages.png" width="860" alt="Réglages d'AudioDeck"></p>

---

## Tableau de bord

<p align="center"><img src="docs/tableau-de-bord.png" width="860" alt="Tableau de bord d'AudioDeck"></p>

Une vue des pistes dans sa propre fenêtre (bouton **Tableau de bord**, menu de l'icône près de l'horloge,
ou raccourci **AudioDeck - Tableau de bord**). Elle reste ouverte quand vous fermez la fenêtre principale,
se pose où vous voulez — petite dans un coin ou en plein écran sur un écran dédié (F11) — et pilote les
pistes : glisser une jauge, molette de la souris, touche Muet, master, profils, musique et scènes.

## Mises à jour automatiques

La version installée se tient à jour toute seule :

- elle vérifie ce dépôt toutes les 6 heures ;
- elle télécharge la nouvelle version en arrière-plan ;
- elle l'installe au démarrage suivant, en quelques secondes, sans toucher à vos réglages.

Vous pouvez aussi l'installer tout de suite (**Réglages › Mises à jour › Redémarrer maintenant**),
ou désactiver l'installation automatique au même endroit.

Chaque version est **signée** par l'auteur : AudioDeck vérifie la signature et l'empreinte du fichier
avant d'installer quoi que ce soit. Un fichier modifié ou venu d'ailleurs est refusé.

La version portable ne s'installe pas toute seule : elle signale la nouvelle version et ouvre cette page.

## Versions

| Version | Nouveautés |
| --- | --- |
| **0.9.5** | « Lancer AudioDeck avec Windows » montre le vrai état (activé par l'installateur, il paraissait éteint) |
| 0.9.4 | **Tableau de bord** : une vue des pistes dans sa propre fenêtre, qui pilote les volumes, à poser sur un écran dédié ou dans un coin |
| 0.9.3 | Moins de sollicitations du pilote audio, plus de redéplacement en boucle des applications, **mode prudent** (Réglages › Son) pour les pilotes fragiles |
| 0.9.2 | Mises à jour automatiques depuis ce dépôt : téléchargement en arrière-plan, installation au démarrage suivant |
| 0.9.1 | Fenêtre de réglage des commandes, réglages rangés par rubriques, assistant de démarrage |

> Vous avez la 0.9.1 ? Installez la 0.9.5 une fois à la main avec le lien ci-dessus :
> la 0.9.1 cherchait ses mises à jour à une ancienne adresse. Les versions suivantes arriveront toutes seules.

## Le son de votre PC coupe ou plante ?

Activez **Réglages › Son › Mode prudent**. AudioDeck n'utilise alors plus les fonctions cachées de Windows
(sortie par application, changement de périphérique par défaut), qui fatiguent certains pilotes
(Realtek, Nahimic, Sonic Studio, casques USB). Les volumes, touches et voyants marchent normalement.

## Pour l'auteur : publier une version

1. `AudioDeck.exe --sign-release AudioDeck-Setup-x.y.z.exe x.y.z "https://raw.githubusercontent.com/sephix-hub/deckboard-releases/main/vx.y.z/AudioDeck-Setup-x.y.z.exe" cle-privee-mises-a-jour.txt "Ce qui change"`
2. Déposer l'installateur et le zip portable dans `vx.y.z/`.
3. Remplacer `latest.json` à la racine par celui qui vient d'être écrit.

La clé privée ne va **jamais** dans ce dépôt.
