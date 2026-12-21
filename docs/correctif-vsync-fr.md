# Correctif de la synchro verticale (VSYNC) du cœur Saturn

Ce document explique, sans prérequis, ce que change cette branche (`vdp2-vsync-fix`) et pourquoi.
Un seul fichier du cœur est modifié : `rtl/Saturn/VDP2/VDP2.sv`.

---

## 1. Comment une console fabrique une image

Une console comme la Saturn n'envoie pas une image d'un bloc. Elle la « dessine » **ligne par ligne**, de gauche à droite et de haut en bas, comme on écrit une page.

- Une **ligne** dure environ 64 microsecondes (µs).
- Une image complète contient environ 262 lignes en NTSC (Japon, États-Unis) et 312 en PAL (Europe).
- La console recommence ainsi 60 fois par seconde (NTSC) ou 50 fois (PAL).

Pour que l'écran (ou un appareil comme le **RetroTINK 4K**) sache où il en est, la console envoie en plus deux signaux de « top départ » :

| Signal | Nom complet | Rôle |
|---|---|---|
| **HSYNC** | synchro horizontale | « Fin de ligne, reviens à gauche pour la suivante. » Envoyé à chaque ligne. |
| **VSYNC** | synchro verticale | « Fin de l'image, remonte en haut pour la suivante. » Envoyé une fois par image. |

La VSYNC n'est pas un simple clic : c'est une **impulsion** qui dure un certain temps. Sur ce type de matériel, elle dure normalement **3 lignes**.

En sortie analogique avec **synchro composite** (« csync »), ces deux signaux sont mélangés sur un seul fil. L'appareil qui reçoit l'image doit les retrouver et les séparer.

## 2. Le cas particulier de l'entrelacé (480i)

En temps normal (240p), la console envoie 60 images par seconde d'environ 240 lignes visibles, toujours aux mêmes endroits de l'écran.

En mode **entrelacé** (480i), elle double la résolution verticale avec une astuce :

- elle envoie une demi-image avec les lignes **impaires** (une « trame ») ;
- puis une demi-image avec les lignes **paires**, décalée d'**une demi-ligne** vers le bas ;
- et ainsi de suite, en alternance.

Comment l'écran sait-il si la trame qui arrive est « paire » ou « impaire » ? **Par la position de la VSYNC** : dans une trame sur deux, elle commence au milieu d'une ligne au lieu du début. Une trame fait donc 262,5 lignes au lieu de 262.

C'est un détail minuscule (une demi-ligne, environ 32 µs), mais c'est **tout ce que l'écran a pour reconstituer l'image entrelacée**. Si la VSYNC est irrégulière, un téléviseur cathodique s'en accommode souvent. En revanche, un upscaler numérique comme le RetroTINK 4K mesure ces signaux précisément. S'ils ne sont pas réguliers, il peut avoir du mal à détecter l'entrelacé, à verrouiller l'image ou à la désentrelacer proprement.

## 3. Ce qui n'allait pas

La puce vidéo de la Saturn s'appelle le **VDP2**. Dans le cœur MiSTer, c'est le fichier `VDP2.sv` qui produit HSYNC et VSYNC.

Avant ce correctif, la VSYNC était calculée avec une **ligne de début** et une **ligne de fin** fixes. En entrelacé, le début était décalé d'une demi-ligne une trame sur deux, mais **pas la fin**, de façon cohérente. Résultat, mesuré en simulation :

- **480i (NTSC entrelacé)** : la VSYNC durait alternativement **3,5 lignes puis 2,5 lignes**, au lieu de 3 lignes à chaque trame.
- **PAL entrelacé (modes 320 et 640 points de large)** : les trames faisaient alternativement **311,5 et 313,5 lignes**, avec une VSYNC de **4,5 puis 1,5 lignes**.
- **240p** : la VSYNC démarrait une demi-période de pixel trop tôt (sans conséquence visible, mais inexact).
- **Changement de mode vidéo au mauvais moment** : dans un test de stress en simulation (réglages vidéo modifiés au hasard), l'ancienne logique pouvait laisser la VSYNC active pendant **289 lignes** en PAL, soit presque une image entière.

## 4. Ce que fait le correctif

L'idée est simple : au lieu de « commencer à telle ligne, finir à telle autre », la VSYNC **démarre au bon endroit puis compte exactement 3 lignes**.

Concrètement, dans `VDP2.sv` :

1. **Le début** : la VSYNC démarre au moment d'une HSYNC normale, ou une demi-ligne plus tard dans les trames impaires en entrelacé (c'est ce décalage qui signale la trame à l'écran).
2. **La position est mémorisée** pendant toute l'impulsion. C'était le piège de l'ancienne version : l'indicateur « trame paire/impaire » change de valeur *pendant* la VSYNC, et la fin se calculait donc avec la mauvaise valeur.
3. **Un petit compteur** compte 3 lignes à partir du début, puis termine l'impulsion. La fin tombe donc toujours exactement 3 lignes après le début, quel que soit le mode.
4. **Cas du PAL 320 points** : à cet endroit, le compteur de lignes n'est pas encore passé à la ligne suivante quand la HSYNC commence. La comparaison en tient compte.

Les anciennes constantes `VS_END_*` (lignes de fin fixes) ne servent plus et ont été supprimées.

## 5. Ce que ça change pour toi

- **Sur un téléviseur cathodique** : en principe rien de visible, ils étaient déjà tolérants.
- **Avec un upscaler (RetroTINK 4K, OSSC, etc.) en synchro composite ou séparée** : une VSYNC régulière, identique à chaque trame, est plus facile à interpréter, surtout en 480i et en PAL entrelacé.
- **En HDMI (sortie numérique du MiSTer)** : en principe pas d'effet visible : le scaler interne du MiSTer est bien moins sensible à ces détails qu'un upscaler externe.

**Important, pour être honnête :** le problème de RetroTINK 4K en entrelacé qui a lancé cette enquête **n'existe plus dans la version officielle `Saturn_20261108`**. Il a très probablement été corrigé en amont par le commit `c02cd26` (17 août 2026, VDP2). Ce correctif-ci n'est donc **pas nécessaire** pour ce problème. Il rend simplement la VSYNC plus exacte et plus régulière dans tous les modes.

## 6. Comment ça a été vérifié

- **Simulation de l'ancien et du nouveau code** (logiciel Verilator, qui fait tourner le circuit sur PC) : avec la nouvelle version, la VSYNC dure **exactement 3,000 lignes dans les 60 combinaisons de modes vidéo** testées (NTSC et PAL, les différentes résolutions, progressif et entrelacé).
- **Aucun autre signal ne change** : sur 164 millions de cycles d'horloge comparés, tous les autres signaux vidéo (HSYNC, blanking, compteurs…) sont identiques entre l'ancienne et la nouvelle version.
- **Test de stress** (modes changés au hasard) : la VSYNC ne dépasse jamais 3 lignes.
- **Compilation complète du cœur** avec Quartus : réussie. La logique de VSYNC a une bonne marge de timing (+8,1 ns). Les avertissements de timing qui restent existaient déjà sans ce correctif.
- **Essai sur une vraie SuperStation One** avec un RetroTINK 4K en synchro composite : image correcte en entrelacé (fichier de test `Saturn_vsyncfix_20261220.rbf`).

## 7. Limites

- La vraie Saturn ajoute pendant la VSYNC des **impulsions d'égalisation** (de petits tops supplémentaires, à un rythme de deux par ligne), comme le prévoit la norme télé. Le MiSTer ne les produit pas : sa synchro composite est fabriquée par le « framework » commun à tous les cœurs (`sys/sys_top.v`), pas par le cœur Saturn. Ce correctif n'y touche pas.
- Ce correctif n'a rien à voir avec le problème de manette **SNAC** (Start qui ne répond pas, R qui fait Start). C'est un sujet séparé.

## 8. Comment tester

1. Compiler le cœur depuis cette branche (ou utiliser le fichier `.rbf` de test).
2. Copier le `.rbf` sur la carte SD du MiSTer. Attention : en mode console, la SuperStation One charge le cœur depuis le dossier `_Console`.
3. Lancer un jeu qui utilise le 480i : beaucoup de menus et d'écrans en haute résolution le font.
4. Vérifier que l'upscaler détecte bien l'entrelacé, que l'image ne saute pas et ne clignote pas, et qu'il n'y a pas de perte de synchro au changement de mode (par exemple en passant d'un menu en 480i au jeu en 240p).

## Petit lexique

- **Trame** : une demi-image en entrelacé (seulement les lignes paires, ou seulement les impaires).
- **240p / 480i** : 240 lignes en progressif (image complète à chaque fois) / 480 lignes en entrelacé (deux trames de 240 lignes alternées).
- **NTSC / PAL** : les normes télé japonaise/américaine (60 Hz) et européenne (50 Hz).
- **Synchro composite (csync)** : HSYNC et VSYNC mélangés sur un seul fil.
- **VDP2** : la puce de la Saturn qui produit l'image finale et les signaux de synchro.
- **Cœur (core)** : la « recette » qui transforme le FPGA du MiSTer en Saturn. C'est un fichier `.rbf`.
- **Simulation** : faire tourner la description du circuit sur un PC pour mesurer ses signaux, sans matériel.
