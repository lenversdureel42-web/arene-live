# Arène Live — Dernier Debout, version 3.0 (Colisée)

Refonte graphique complète : colisée dark fantasy, gladiateurs en armure, interface noir, rouge et or. Le moteur de combat, les statistiques, les seuils de cadeaux, le filtre et la connexion Euler sont conservés.

## Mise en ligne

1. Garde une copie de la version actuellement en ligne.
2. Décompresse `arene-live-v3.zip`.
3. Dépose `index.html` et `README.md` à la racine du dépôt GitHub Pages, en remplaçant les anciens.
4. Recharge le site sur l'iPhone. Si l'ancienne version reste affichée : Réglages iOS > Apps > Safari > Effacer historique et données. Attention, cela efface aussi ta clé Euler et tes réglages, à ressaisir ensuite.
5. Vérifie le badge « Arène Live — version 3.0 », puis teste le mode démo.

`arena-colisee.webp` n'est plus nécessaire à côté : l'image est intégrée dans `index.html`. Elle ne peut donc plus manquer. Tes réglages et ta clé déjà enregistrés sont repris.

Ne publie jamais ta clé Euler dans GitHub.

## Pourquoi les combattants disparaissaient en 2.3

1. **Erreur JavaScript à chaque image.** Dans le dessin des bras, `acierClair` était utilisé avant d'être déclaré. Le dessin s'arrêtait au premier combattant, alors que le combat continuait : d'où le compteur à 10/10. `node --check` ne voit pas ce type d'erreur, il faut exécuter le jeu.
2. **Décor et terrain sans rapport.** L'image était étirée sur tout l'écran et son sol passait sous les panneaux. Les combattants suivaient encore la perspective de l'ancien terrain, plus haut, au niveau des murs.
3. **Transformation Canvas non refermée** après chaque erreur (`save` sans `restore`).

## Ce qui a été corrigé

- La caméra du jeu a été calculée à partir des anneaux dorés de l'image (écart maximal d'environ 14 px sur une image de 1536 px).
- L'image et le terrain partagent une seule échelle : ils ne peuvent plus se décaler, quel que soit l'écran. L'image n'est plus déformée.
- L'ombre est calculée au même point que les pieds.
- Les corps qui se superposent sont écartés à l'affichage. Les distances utilisées par le combat ne changent pas.
- La caméra se rapproche en fin de manche sans pousser un combattant sous un panneau.
- Une erreur de dessin ne peut plus laisser le Canvas dans un mauvais état.

## Nouveautés visuelles

- Public animé, 18 foyers de flammes, braises, porte qui s'embrase à l'entrée d'un spectateur.
- Cinq gladiateurs distincts, casques fermés à visière lumineuse :
  - Gladiateur : cimier rouge, grand bouclier à couronne, glaive.
  - Lancier : armure bleutée, heaume à pointe, hallebarde.
  - Archer : capuche, cape verte, grand arc, carquois.
  - Brute : casque à cornes, épaulières à pointes, marteau.
  - Double lames : casque fin, écharpe orange, deux lames courbes.
- Traînées d'armes, éclats de coup critique, lumière au sol, vortex, foudre, pluie de feu, rayons dorés du champion.
- Nouvel ordre : boutons, logo et JOIN, compteurs, arène, top et file, annonces, quatre cartes de cadeaux. Le bas de l'écran (environ 22 %) reste libre pour les commentaires TikTok.

## Fluidité

Réglages > Jeu > « Images par seconde » : Auto, 60 ou 30.
- iPhone : le jeu vise 60 et passe à 30 si l'appareil ne suit pas.
- Android (Redmi Pad 2) : le jeu démarre à 30.
- Si besoin, il allège seul les halos, la netteté, puis les détails des armures. La file, les cadeaux, la voix et le filtre ne sont jamais touchés.
- Le combat avance toujours au même rythme, à 30 comme à 60.

Si ça chauffe : « 30 (moins de chaleur) », puis Qualité graphique > Basse.

## Tests réellement exécutés (navigateur Chrome, simulation)

- **Placement**, sur 5 tailles d'écran et 2 manches chacune (environ 24 000 mesures par écran) : 0 combattant hors du sol, 0 sous un panneau, 0 ombre décalée. Sur 4 relevés isolés (écrans 440 et 393 de large), un corps dépasse légèrement du bord de l'écran.
- **Visibilité** : en moyenne, 78 à 80 % de la surface de chaque combattant est visible pendant la mêlée. Dans 1,5 à 3,5 % des relevés, un combattant est presque caché derrière un autre, pour un court moment.
- **Jeu** : 39 vérifications sur 39 (JOIN, file, manches, cadeaux, abonnés, tapotages, mèmes, pause, classements, rafales).
- **Technique** : 18 sur 18 (connexion simulée, coupures, données abîmées, affichage de 393 x 852 à 1280 x 800).
- **Filtre** : 1 090 attaques connues sur 1 090 bloquées, 191 messages normaux sur 191 acceptés. Sur des attaques jamais vues, il en avait bloqué 88 % : garde les mots-clés bloqués TikTok.
- **Durée** : 2 heures simulées, 0 erreur, 6 à 7 Mo de mémoire.
- **Comparaison avec la 2.3** : statistiques, règles, seuils, prix, filtre, phrases et lecture Euler identiques au caractère près.

## Pas encore prouvé

- Les 60 images par seconde sur iPhone et les 30 sur Redmi Pad 2. La machine de test n'a pas de carte graphique : elle tient 30, et 27 (téléphone) ou 21 (tablette) avec un processeur fortement bridé.
- Le rendu dans Safari : les tests ont été faits dans Chrome.
- La vraie connexion Euler, les vrais cadeaux et la voix entendue par les spectateurs. Commence par 1 vraie rose, puis 3 séparées.
- La chaleur pendant un long live.

## Règles, cadeaux et équilibre

Inchangés : JOIN pour entrer, 10 combattants complétés par des bots, manches d'environ 74 s. Rose = soin, ou retour si KO. Dès 20 pièces = attaque spéciale. Dès 100 = vortex ou foudre. Dès 500 = pluie de feu et aura dorée. Les seuils se règlent dans Réglages > Cadeaux.
