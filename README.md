# Arène Live — Dernier Debout

**Arène Live — version 2.0.** Jeu TikTok LIVE : un spectateur écrit JOIN, son gladiateur en blocs entre dans l'arène et combat tout seul. Le dernier debout est couronné, puis la revanche démarre toute seule.

## 1. Mettre en ligne (GitHub Pages)

1. Décompresse `arene-live.zip` : tu obtiens `index.html` et `README.md`.
2. Sur GitHub, crée un nouveau dépôt public, puis « Add file » > « Upload files » et dépose les 2 fichiers.
3. Dans « Settings » > « Pages », choisis la branche `main`, dossier `/ (root)`, puis « Save ».
4. Attends une à deux minutes et ouvre l'adresse affichée.
5. Sur iPhone, pour le plein écran : Partager, puis « Sur l'écran d'accueil ».

## 2. Essayer sans clé

Touche « Essayer en mode démo » : 5 spectateurs simulés jouent. Dans Réglages > « Démo et simulations », chaque bouton déclenche un événement (JOIN, tapotages, 1 rose, 3 roses, cadeaux 20, 100 et 500, abonné, mème, message bloqué, arrivée tardive). Ils passent par le même lecteur et le même filtre que le vrai live. La démo ne touche pas à tes vrais compteurs.

## 3. Se connecter au live

1. Lance ton LIVE TikTok.
2. Dans le jeu : Réglages > Connexion, saisis ton pseudo TikTok et ta clé Euler Stream.
3. Touche « Se connecter ». La pastille doit passer de « Connexion… » à « Connecté ».

La clé est masquée et reste sur ton appareil. Elle n'est envoyée qu'à Euler. Ne la mets jamais dans GitHub ni dans un chat.

États possibles : Connexion…, Connecté, Pas en live, Erreur de connexion (clé ou pseudo refusé), Déconnecté — reconnexion… Après une coupure, le jeu réessaie à 5, 10, 20, 40 puis 60 secondes.

## 4. Pour le live

- **Titre (30 caractères)** : `Écris JOIN, deviens champion !`
- **Commentaire épinglé** : `Écris JOIN pour combattre ! Tapote = énergie. Rose = soin ou retour.`

## 5. Règles

- Mots d'entrée : join, joins, go, arène, avec fautes, majuscules et emojis.
- **Entrée directe** pendant le compte à rebours et les 10 premières secondes du combat : le spectateur remplace un bot.
- **Ensuite** : file d'attente visible, entrée à la manche suivante.
- S'il n'y a plus aucun spectateur vivant et que quelqu'un attend, la manche accélère.
- Un éliminé réécrit JOIN pour rejouer. Le champion défend son titre automatiquement, sans bonus.
- Les bots complètent jusqu'à 10 combattants (réglable, 12 au maximum). Leur nom commence toujours par « Bot ».
- Tapotages : 60 = un boost de 6 s (+12 % dégâts, +12 % vitesse, +10 vie), au plus un toutes les 14 s. Le surplus est gardé.
- Abonné : armure dorée, étoile et priorité dans la file.

### Ce qui repart à zéro à chaque manche
Vie, position, boosts, effets de cadeaux, éliminations, classement de la manche.

### Ce qui est conservé
Pendant le live : champion en titre, victoires par pseudo, top donateurs, objectif likes, tapotages en réserve, file, cadeaux en attente.
Après un rechargement de la page : réglages, clé, victoires, donateurs et numéro de manche (6 heures au maximum). La manche en cours, la file, le champion en titre et le compteur de likes repartent.

## 6. Équilibre

| Classe | Vie | Dégâts | Attaque toutes les | Portée | Critique | Blocage | Esquive |
|---|---|---|---|---|---|---|---|
| Gladiateur | 442 | 12 | 1,05 s | 2,1 | 12 % | 26 % | 6 % |
| Lancier | 479 | 14 | 1,12 s | 2,95 | 12 % | 8 % | 10 % |
| Archer | 594 | 13,8 | 1,20 s | 6,6 | 14 % | 0 % | 12 % |
| Brute | 620 | 18,5 | 1,75 s | 2,25 | 10 % | 5 % | 2 % |
| Double lames | 410 | 7,5 | 0,58 s | 2,05 | 26 % | 3 % | 17 % |

Un critique fait x1,8. L'archer a plus de vie que prévu dans l'idée de départ : c'est ce qu'il a fallu pour l'équilibrer face aux classes de contact. En fin de manche, la « fureur » augmente les dégâts pour que le combat se termine.

Mesuré en simulation :

| Classe | Duels gagnés contre les autres classes | Mêlées à 10 gagnées (idéal 20 %) |
|---|---|---|
| Gladiateur | 50,2 % | 18,5 % |
| Lancier | 49,4 % | 22,0 % |
| Archer | 46,4 % | 18,3 % |
| Brute | 50,4 % | 21,1 % |
| Double lames | 53,5 % | 20,1 % |

10 000 duels et 6 000 mêlées. Durée moyenne d'une manche : 73,6 s (90 % entre 67 et 80 s). Certains face-à-face restent déséquilibrés, comme pierre-feuille-ciseaux : l'archer bat le lancier 79 % du temps, mais perd contre le gladiateur 72 % du temps.

## 7. Cadeaux

| Cadeau | Effet réel |
|---|---|
| Rose ou moins de 20 pièces | En vie : +90 vie (jusqu'à +160 si le cadeau vaut plus), le surplus devient une armure. KO : retour avec 40 % de vie, une fois par manche. En file ou absent : entrée prioritaire, énergie pleine, un peu d'armure |
| Dès 20 pièces | Attaque spéciale de la classe : environ 75 dégâts sur 3 adversaires proches (archer : environ 110 sur une cible) |
| Dès 100 pièces | Vortex (4 x 20 dégâts, puis étourdis 1,4 s) ou foudre (3 éclairs de 80). 2 KO au maximum |
| Dès 500 pièces | Pluie de feu pendant 5 s (14 boules de 42 dégâts), 3 KO au maximum, et aura dorée 12 s (+30 % dégâts, -20 % reçus) |

Chances de gagner une manche à 10, sur 4 000 manches par ligne :

| Aide | Victoires |
|---|---|
| Aucune | 12 % |
| Tapotages réguliers | 22 % |
| 1 rose | 15 % |
| 3 roses | 21 % |
| 1 cadeau 20+ | 16 % |
| 1 cadeau 100+ | 27 % |
| 1 cadeau 500+ | 28 % |
| Tout en même temps | 66 % |

Un donateur KO qui offre 20 pièces ou plus revient d'abord dans l'arène, puis son effet part. Un donateur absent entre en file ; son attaque spéciale est gardée, sa zone part en son nom. Les seuils se règlent dans Réglages > Cadeaux. Le sabotage est désactivé par défaut.

## 8. Sécurité : à lire

Chaque message et chaque pseudo passent par le filtre avant l'affichage, la voix et les sons. Un message bloqué n'est jamais montré ni cité. Un pseudo bloqué n'entre pas dans l'arène ; s'il offre un cadeau, il est remercié comme « un généreux spectateur ».

- Jeu de réglage : 1 090 attaques sur 1 090 bloquées, 191 messages normaux sur 191 acceptés. Ces messages ont servi à régler le filtre.
- **Chiffre le plus honnête** : sur un lot de 94 attaques jamais vues, 83 bloquées, soit 88 %. Les ratés ont ensuite été ajoutés.

**Le filtre laissera donc passer certaines nouvelles tournures.** Garde en plus, sur TikTok :
- le filtre de commentaires et tes mots-clés bloqués (insultes, noms de dictateurs, « nazi », « juif », « arabe », « noir », « pd », « pute », « suicide », avec leurs variantes) ;
- un modérateur si possible ;
- le bouton « Son » du jeu, qui coupe tout de suite la voix.

Faux positifs connus et assumés : « je suis beau », « je suis français », « mineur », « église », « bombe » seule. Les textes en alphabet non latin sont refusés, car le filtre ne sait pas les lire. Les photos de profil ne sont pas analysées : tu peux les couper dans Réglages > Jeu.

Pour une phrase de détresse, le commentateur donne un message bienveillant avec le 3114 (France), sans citer personne.

## 9. Résultats des tests (simulation)

- 39 vérifications de jeu et 18 vérifications de connexion, mémoire et affichage : toutes réussies.
- 45 minutes simulées avec 1, 5 et 40 spectateurs : aucune erreur, tous les cadeaux appliqués.
- Rafale de 60 roses, 3 000 tapotages, 40 JOIN et 20 abonnés : lue en moins de 50 ms, rien de perdu.
- 2 heures simulées : 5 à 6,5 Mo de mémoire, aucune erreur.
- Fluidité : 30 images par seconde sur la machine de test. Avec un processeur bridé et sans carte graphique, 18 en format téléphone et 9 en format tablette : ce n'est pas une mesure de tes appareils.
- 613 phrases uniques pour le commentateur, mèmes compris.

## 10. À vérifier au premier vrai live

1. La pastille passe à « Connecté ». Le jeu envoie `schemaVersion` comme demandé ; le kit officiel d'Euler écrit ce réglage autrement (`features.schemaVersion`). Si rien n'arrive, c'est le premier point à regarder.
2. Un vrai JOIN fait entrer le bon pseudo.
3. **1 vraie rose, puis 3 roses séparées**, puis un cadeau de 50 pièces ou plus, avant d'annoncer les effets.
4. Tes spectateurs entendent la voix : selon l'appareil, TikTok ne capte pas toujours la voix de synthèse.
5. Fluidité et chaleur sur iPhone et Redmi Pad 2 pendant un long live. Si ça chauffe : Réglages > Jeu > Qualité basse.

En cas de problème : Réglages > Données > « Copier le journal ». Il contient les derniers cadeaux reçus, sans ta clé.


## Version 2.0 — refonte visuelle

Cette version conserve le moteur de jeu et les connexions existantes, avec une interface retravaillée dans un thème obsidienne, rouge et or. Teste d’abord en mode démo, puis vérifie la connexion Euler Stream sur un vrai LIVE avant de remplacer la version publique.
