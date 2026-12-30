# Arène Live — Colisée Impérial 2.1

Cette version est une refonte visuelle du jeu existant, construite à partir du `index(2).html` fourni.

## Changements
- Interface mobile retravaillée dans une direction noire, rouge et or : commandes, panneau JOIN, compteurs, classements, bandeau d'événement, cartes cadeaux et réglages.
- Décor de colisée voxel dédié intégré comme image de fond optimisée WebP, avec les combattants, barres de vie, attaques et effets Canvas dessinés dynamiquement au-dessus. Un décor Canvas de secours reste disponible si l’image ne charge pas.
- Le moteur de combat, les noms d'éléments utilisés par le jeu, les événements TikTok/Euler Stream et les règles existantes sont conservés dans le fichier source.

## Installation
1. Garde une copie de la version actuelle.
2. Remplace `index.html` par le fichier `index.html` de cette archive et ajoute aussi `arena-colisee.webp` à la racine du dépôt (à côté de `index.html`).
3. Tu peux conserver ton README actuel ou utiliser celui-ci.
4. Publie sur GitHub Pages et recharge le site sans cache si nécessaire.

## À tester avant un vrai live
- Lancer la démo et observer au moins deux manches.
- Vérifier les boutons Pause, Plein écran, Son et Réglages.
- Vérifier JOIN, tapotages, roses, cadeaux de chaque seuil et reconnexion Euler.
- Sur iPhone et Redmi Pad 2, surveiller fluidité et température pendant 15 à 30 minutes.

Cette archive n'est pas certifiée sans bug : la connexion réelle Euler Stream et les performances sur appareils physiques doivent être testées sur le matériel concerné.
