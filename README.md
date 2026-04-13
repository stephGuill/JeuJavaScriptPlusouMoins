# Jeu "Plus ou Moins" – JavaScript (HTML)

## Description
Ce projet est un petit jeu de devinette codé en JavaScript, jouable directement dans le navigateur via un fichier HTML. Le but est de deviner un nombre mystère choisi aléatoirement par l’ordinateur, avec plusieurs options bonus pour rendre le jeu plus intéressant.

## Fonctionnement du jeu
1. **Définition de la fourchette** :
   - Le joueur choisit la borne minimale et la borne maximale pour le nombre mystère.
   - Le jeu vérifie que la fourchette est valide (min < max, valeurs numériques).

2. **Déroulement de la partie** :
   - L’ordinateur choisit un nombre aléatoire dans la fourchette définie.
   - Le joueur a 10 essais maximum pour deviner le nombre.
   - À chaque tentative, le joueur entre un nombre via une boîte de dialogue (`prompt`).
   - Le jeu indique si c’est "plus" ou "moins" après chaque essai.
   - Si le joueur trouve le bon nombre, un message de félicitations s’affiche avec le nombre de tentatives utilisées.
   - Si le joueur dépasse les 10 essais sans trouver, le jeu affiche le nombre mystère.

3. **Gestion des entrées invalides** :
   - Si le joueur entre autre chose qu’un nombre, une alerte s’affiche et il doit réessayer.
   - Si le joueur annule une saisie, la partie s’arrête.

4. **Rejouer** :
   - À la fin de chaque partie, le jeu propose de recommencer.

## Comment jouer ?
1. Ouvre le fichier `plusoumoins.html` dans ton navigateur (double-clic dessus).
2. Suis les instructions qui s’affichent dans les boîtes de dialogue.
3. Devine le nombre mystère en moins de 10 essais !

## Fonctionnalités bonus
- **Rejouer** : possibilité de relancer une partie à l’infini.
- **Fourchette personnalisée** : tu choisis la plage de nombres.
- **Gestion des erreurs** : le jeu t’avertit si tu entres une valeur non valide.
- **Mode difficile** : 10 essais maximum.

## Structure du projet
- `plusoumoins.html` : le fichier principal contenant tout le code HTML et JavaScript du jeu.

## Personnalisation
Tu peux modifier le code JavaScript dans la balise `<script>` du fichier HTML pour changer les règles, le nombre d’essais, ou l’apparence des messages.

## Auteur
- Généré avec l’aide de GitHub Copilot (GPT-4.1)

---
Amuse-toi bien !
