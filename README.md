# craftuccino-pack

Le pack Minecraft du groupe, lu automatiquement par le launcher
[Craftuccino](https://github.com/gregspk/craftuccino). Les joueurs n'ont rien à
choisir : à chaque ouverture et avant chaque partie, le launcher installe la
version et les mods décrits ici, vérifie chaque fichier et retire les mods qui
ne sont plus dans la liste.

## Fichiers

| Fichier | Rôle |
|---|---|
| `pack.source.json` | Ce que tu écris : version de Minecraft, Fabric, liste des mods Modrinth. |
| `pack.json` | Généré par l'outil `craftuccino-pack`, lu par le launcher. Ne pas l'éditer à la main. |
| `changelog.json` | Généré par l'outil quand `revision` change : historique affiché dans Freshly Roasted. |
| `mods/` | Mods absents de Modrinth : mod maison Craftuccino, CustomSkinLoader, Traveler's Titles. |
| `extras/` | Fichiers posés dans le jeu : resource packs et réglages imposés (`always`), réglages par défaut écrits une seule fois (`once` : `options.txt`, Iris, shader). |

## Changer le pack

1. Modifie `pack.source.json` (et augmente `revision`).
2. Régénère `pack.json` avec l'outil (voir `docs/PACK.md` dans le dépôt craftuccino).
3. Commit et push de `pack.json`, `pack.source.json` et `changelog.json`. Les joueurs sont mis à jour au prochain lancement.

Les **Releases** de ce dépôt hébergent aussi les mises à jour du launcher
(`latest.json`, installateurs signés), publiées par Greg.

Ce dépôt doit rester **public** : le launcher le lit sans aucun jeton.

Craftuccino n'est pas un produit officiel Mojang ni Microsoft.

## Mods tiers redistribués

`mods/CustomSkinLoader_Universal-15.1.jar` : [CustomSkinLoader](https://github.com/xfl03/MCCustomSkinLoader)
(xfl03, JLChnToZ, ZekerZhayard), licence GPL-3.0, fichier non modifié (licence
incluse dans l'archive, sources sur le dépôt du projet).

`extras/resourcepacks/FreshAnimations_*.zip` et `FA+*.zip` : [Fresh Animations](https://modrinth.com/resourcepack/fresh-animations)
et ses extensions, par FreshLX. Fichiers non modifiés ; leurs conditions
autorisent l'inclusion dans un modpack (`FAterms&conditions.txt` dans chaque archive).
