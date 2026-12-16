# cursor-and-effects (dossier `cursor-and-effects`)

Un seul mod pour [Ragnarok Offline](https://github.com/Flux159/ragnarokoffline.app)
qui regroupe le curseur et les effets, en sprites haute résolution **BGRA32**.

## Installation

1. Copie le dossier `cursor-and-effects` dans le dossier des mods :

   | Plateforme | Chemin |
   |---|---|
   | macOS | `~/Library/Application Support/Ragnarok Offline/state/mods` |
   | Windows | `%APPDATA%\Ragnarok Offline\state\mods` |
   | Linux | `~/.local/share/Ragnarok Offline/state/mods` |

2. Redémarre l'application, puis active le mod dans **Settings → Mods**
   (`off` par défaut ; le mod est de type `skin`, donc l'activer désactive les
   autres mods du même type, par exemple `damage-font-noto-sans`).

## Contenu et chemins

Le client (roBrowserLegacy) demande ces fichiers ; l'application sert ceux du
mod **devant les GRF**, et traduit le nom de dossier ASCII `sprite/effect` vers
le dossier coréen du client ainsi que chaque syllabe coréenne vers son
orthographe CP949 — donc aucun nom « mojibake » ne voyage dans git ou un zip.

| Fichier du mod | Fichier demandé par le client | Rôle |
|---|---|---|
| `data/sprite/cursors.spr/.act` | `data/sprite/cursors.spr/.act` | le curseur (tous ses états) |
| `data/sprite/shadow.spr/.act` | `data/sprite/shadow.spr/.act` | l'ombre sous les personnages |
| `data/sprite/shadow.tga` | — (inclus d'origine du pack, sans usage direct dans ce client) | texture source de l'ombre |
| `data/sprite/effect/숫자.spr/.act` | `data/sprite/ÀÌÆÑÆ®/¼ýÀÚ.spr/.act` | les chiffres de dégâts (police **Baloo 2**, contour medium) |
| `data/sprite/effect/darkbreath.spr/.act` | `data/sprite/ÀÌÆÑÆ®/darkbreath.spr/.act` | l'effet de critique (EF_DARKBREATH) |
| `data/sprite/effect/msg.spr/.act` | `data/sprite/ÀÌÆÑÆ®/msg.spr/.act` | les textes de dégâts : Miss, Guard, Crit… |
| `data/sprite/effect/bluemsg.spr` | `data/sprite/ÀÌÆÑÆ®/bluemsg.spr` | les textes de dégâts magiques (heal/bleu) |
| `data/sprite/effect/status-stun.spr/.act` | `data/sprite/ÀÌÆÑÆ®/status-stun.spr/.act` | l'icône animée d'étourdissement |
| `data/sprite/effect/status-sleep.spr/.act` | `data/sprite/ÀÌÆÑÆ®/status-sleep.spr/.act` | l'icône animée de sommeil |
| `data/sprite/effect/얼음땡.spr/.act` | `data/sprite/ÀÌÆÑÆ®/¾óÀ½¶¯.spr/.act` | l'effet de gel |
| `data/sprite/effect/스톱.spr/.act` | `data/sprite/ÀÌÆÑÆ®/½ºÅé.spr/.act` | l'effet d'immobilisation |
| `data/sprite/effect/emotion.spr/.act` | `data/sprite/ÀÌÆÑÆ®/emotion.spr/.act` | les émoticônes |

## Compatibilité

- App `>= 1.4.0` (traduction des noms coréens dans `data/`).
- Sprites version 2.1 (BGRA32) : roBrowserLegacy les lit nativement.
- `era: any` (pre-renewal et renewal).
- Conflit possible avec `damage-font-noto-sans` (mêmes fichiers `숫자` et
  `darkbreath`) : les deux mods sont de type `skin`, donc un seul peut être
  actif. Ici les chiffres sont en **Baloo 2** ; pour les remettre en Noto Sans,
  remplace `data/sprite/effect/숫자.spr/.act` et `darkbreath.spr/.act` par ceux
  du pack Noto Sans.

## Crédits

- Portage des polices vers les sprites Ragnarok Online : **eleriaqueen** —
  [eleriaqueen/rag-highres-scrolling-dmg-sprites](https://github.com/eleriaqueen/rag-highres-scrolling-dmg-sprites)
  (les chiffres de ce mod sont la variante **Baloo 2, contour medium**).
- Police [Baloo 2](https://fonts.google.com/specimen/Baloo+2) (SIL Open Font License).
