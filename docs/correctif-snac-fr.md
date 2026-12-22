# Correctif SNAC : manette Saturn d'origine (Start ne répond pas, R fait Start)

Ce document explique, sans prérequis, ce que change cette branche (`snac-push-pull`) et pourquoi.

---

## 1. Le problème, vu par le joueur

Le **SNAC** permet de brancher une vraie manette Saturn sur le MiSTer, par le port « User » (la prise en forme d'USB 3). Avec les versions du cœur Saturn sorties à partir du 28 juin 2026 (par exemple `Saturn_20261108`), une manette d'origine branchée en SNAC se comporte mal :

- **Start ne fait rien** ;
- **appuyer sur R est vu comme Start**.

Avec une version plus ancienne (`Saturn_20251003`), la même manette sur le même matériel marche parfaitement. Le même symptôme a été signalé dans le ticket n°533 du projet.

## 2. Comment la Saturn lit une manette

Une manette Saturn a 13 boutons, mais la prise n'a que **4 fils de données**. La console lit donc les boutons **par groupes de 4**, en choisissant le groupe avec deux fils de sélection appelés **TH** et **TR** :

| TH | TR | Les 4 fils de données donnent… |
|---|---|---|
| 0 | 0 | R, X, Y, Z |
| 0 | 1 | Droite, Gauche, Bas, Haut |
| 1 | 0 | **Start**, A, C, B |
| 1 | 1 | L, et un code qui identifie la manette |

La console règle TH et TR, attend un peu que la manette réponde, lit les 4 fils, puis passe au groupe suivant.

Note que **R et Start occupent la même place** (le premier fil) dans leurs groupes respectifs. Si la console lit le groupe « Start » alors que la manette répond encore avec le groupe « R », elle prend R pour Start, et ne voit jamais le vrai Start. C'est exactement le symptôme observé.

## 3. Le SMPC et la règle des 2 microsecondes

Dans la Saturn, c'est une petite puce appelée **SMPC** qui lit les manettes. Elle contient son propre petit programme (son « firmware »).

Sega a fixé une règle dans la documentation officielle du SMPC :

> « After changing TH, read R, L, D, and U after 2 µs. »
> (Après avoir changé TH, lire les fils de données 2 µs plus tard.)

Une microseconde (µs), c'est un millionième de seconde. Le firmware du vrai SMPC respecte cette règle à la lettre : il lit la manette **2 µs** après avoir changé TH.

- **Jusqu'en 2025**, le cœur MiSTer utilisait une **imitation approximative** du SMPC, qui attendait environ **11 µs** avant de lire. C'était plus lent que la vraie console, et donc plus tolérant.
- **Depuis le 28 juin 2026**, le cœur fait tourner le **vrai firmware** du SMPC, à sa vraie vitesse. Il est plus fidèle à la vraie console, et lit donc après **2 µs**.

Une vraie Saturn n'a aucun mal à respecter ces 2 µs, parce que ses fils TH et TR changent d'état quasi instantanément. Le problème vient du chemin électrique du SNAC.

## 4. Le SNAC, le convertisseur de tension, et pourquoi c'est lent

Le MiSTer travaille en **3,3 volts**, la manette Saturn en **5 volts**. Entre les deux, on place un **convertisseur de tension** (« level shifter »), qui protège le MiSTer : sans lui, la manette enverrait du 5 V dans des broches prévues pour 3,3 V.

Le convertisseur SNAC habituel utilise de petits transistors (des BSS138) et des **résistances de rappel** (« pull-up ») de 10 000 ohms.

Jusqu'ici, le MiSTer commandait les broches du port User en **drain ouvert** (« open-drain ») :

- pour envoyer un **0**, il **tire** le fil vers le bas : c'est immédiat ;
- pour envoyer un **1**, il **lâche** simplement le fil, et ce sont les résistances de rappel qui le ramènent doucement vers le haut.

Une image : c'est comme une porte avec un ressort. On peut la fermer d'un coup (le 0), mais pour l'ouvrir (le 1), on la lâche et on attend que le ressort fasse son travail. Avec la longueur du câble de la manette et le convertisseur, ce « ressort » met **plus de 2 µs** à remonter le fil TH. Quand le SMPC lit la manette, elle n'a pas encore vu TH changer, et répond avec l'ancien groupe de boutons.

## 5. Ce que fait le correctif

Quand le SMPC règle un fil comme une **sortie** (c'est le cas de TH et TR pendant la lecture d'une manette), le MiSTer **pousse** maintenant ce fil vers le haut au lieu de simplement le lâcher. On appelle ça une sortie **« push-pull »** : elle tire vers le bas pour un 0 et pousse vers le haut pour un 1.

C'est d'ailleurs **exactement ce que fait la vraie Saturn** : les broches du vrai SMPC sont des sorties push-pull. Le drain ouvert était une convention du MiSTer, pas un comportement de la console.

Dans le convertisseur, cette poussée fait monter le côté manette à environ 2 à 2,6 V **en quelques nanosecondes** (des milliardièmes de seconde), au lieu de plusieurs microsecondes. La manette voit donc TH changer bien avant les 2 µs, et répond avec le bon groupe. La résistance de rappel finit ensuite la montée jusqu'à 5 V.

## 6. Pourquoi c'est sans risque

- **Seuls les fils réglés en sortie par le SMPC sont poussés.** Pendant la lecture d'une manette, ce ne sont que TH et TR (vérifié en simulation avec le vrai firmware). Les 4 fils de données et TL, qui viennent de la manette, restent en entrée comme avant.
- **Le pistolet (Virtua Gun / Stunner) n'est pas gêné.** Il utilise TH dans l'autre sens, pour signaler à la console qu'il a vu le faisceau. Dans ce cas, le jeu règle TH en entrée, et le MiSTer lâche le fil.
- **Le MiSTer reste protégé.** Le convertisseur de tension empêche toujours le 5 V de remonter vers le MiSTer.
- **Rien ne change hors du mode SNAC**, ni pour les autres cœurs.

## 7. Deux projets concernés

Le changement est en deux morceaux :

1. **Le « framework » MiSTer** (le dossier `sys/`). C'est le socle commun à tous les cœurs. Il est maintenu dans un projet séparé, **Template_MiSTer**, et recopié dans chaque cœur (ce sont les commits « Update sys. »). La branche ajoute une **option** appelée `MISTER_USER_PP` : un cœur qui l'active peut demander qu'une broche du port User soit poussée vers le haut. Un cœur qui ne l'active pas fonctionne exactement comme avant. La même modification est proposée sur la branche `user-port-push-pull` de Template_MiSTer.
2. **Le cœur Saturn** : il active l'option (fichiers `Saturn.qsf` et `Saturn_DS.qsf`) et, en mode SNAC, demande la poussée sur les fils que le SMPC règle en sortie (fichier `Saturn.sv`). Le cœur ST-V n'est pas concerné.

Le premier commit de cette branche (`sys: …`) est la copie de la modification de Template_MiSTer. Une fois celle-ci acceptée, il sera remplacé par un « Update sys. » normal.

## 8. Comment ça a été vérifié

- **Simulation du vrai firmware du SMPC** (logiciel Verilator, qui fait tourner le circuit sur PC), avec une manette simulée dont la réponse arrive avec un retard réglable :
  - le SMPC lit la manette **1,98 µs** après chaque changement de TH/TR, à chaque étape ;
  - jusqu'à 1,5 µs de retard, tout est correct ;
  - à partir de 2 µs de retard, **R est vu comme Start, et Start n'est plus vu du tout**, comme sur le vrai matériel.
- **Essai sur une vraie SuperStation One**, avec l'adaptateur Saturn SNAC et le convertisseur SNAC d'akicus, branchés directement sur le port SNAC du Super Dock, sans rallonge : avec la sortie push-pull, **tous les boutons fonctionnent correctement**.
- **Compilation** avec Quartus : le framework compile avec et sans l'option, et le cœur Saturn compile avec.

## 9. Limites

- L'explication électrique de la partie 5 n'a pas été mesurée à l'oscilloscope. Elle est cohérente avec la simulation et avec l'essai sur le matériel, mais seul un oscilloscope branché sur TH la confirmerait.
- **On ne sait pas à partir de quelle tension la manette voit un 1.** La poussée du MiSTer amène TH vers 2 à 2,6 V seulement, parce que le transistor du convertisseur se coupe à ce niveau. C'est ce qui protège le MiSTer du 5 V. La suite de la montée se fait par la résistance de rappel. Le correctif marche donc vite si la manette voit un 1 dès 2 à 2,5 V. Sinon, il raccourcit seulement l'attente, de moitié environ. Or la puce de la manette est une puce Sega sur mesure (marquée 315-5789A sur une manette japonaise), sans documentation publique. Les copies faites par des amateurs utilisent des 74HC153. Une puce de ce type n'est garantie de voir un 1 qu'à partir de 3,5 V, même si en pratique elle bascule plutôt vers 2,5 V. Personne n'a publié de mesure sur la vraie manette.
- **Seule une manette standard a été essayée.** La manette 3D (Multi Controller) contient une autre puce, elle aussi non documentée. Les autres versions de la manette standard (américaine, européenne) n'ont pas été ouvertes non plus. Le pistolet n'est pas concerné, puisque le MiSTer y lâche TH.
- **Pour confirmer**, il faudrait regarder TH côté manette à l'oscilloscope, pour voir à quelle tension la manette change de réponse. Il faudrait aussi essayer une manette 3D et une manette d'une autre version.
- L'essai sur matériel a été fait avec une première version du correctif, sans l'option `MISTER_USER_PP`. La logique est identique : la version en option ne change que la façon de l'activer.
- Le correctif ne change rien si le défaut vient d'autre chose, par exemple un convertisseur défectueux, un mauvais câble ou une manette abîmée.

## Petit lexique

- **SNAC** : adaptateur pour brancher une manette d'origine sur le port User du MiSTer.
- **SMPC** : la puce de la Saturn qui lit les manettes (et gère aussi l'horloge et la mise sous tension).
- **TH, TR, TL** : les fils de commande de la prise manette Saturn. TH et TR choisissent le groupe de boutons à lire.
- **Drain ouvert (open-drain)** : une sortie qui sait seulement tirer un fil vers le bas, et le lâche pour faire un 1.
- **Push-pull** : une sortie qui tire vers le bas pour un 0 et pousse vers le haut pour un 1.
- **Convertisseur de tension (level shifter)** : petit circuit qui traduit les signaux entre 3,3 V (MiSTer) et 5 V (manette).
- **Résistance de rappel (pull-up)** : résistance qui ramène un fil vers le haut quand personne ne le tire vers le bas.
- **Firmware** : le petit programme intégré dans une puce.
- **Framework** : la partie commune à tous les cœurs MiSTer (dossier `sys/`).
