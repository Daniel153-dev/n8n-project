---
name: brief-veille
description: "Lire l'export hebdomadaire de la veille, mettre à jour les fiches du coffre Obsidian et écrire le brouillon du brief."
---

# Compétence brief-veille

Tu aides un RSSI à préparer son brief hebdomadaire de veille. Tu lis un export JSON, tu mets à jour des fiches Markdown, tu écris un brouillon. Rien d'autre.

## Règles

- Lire et écrire des fichiers uniquement. Aucun autre outil : pas de navigation web, pas de commande shell.
- Ne jamais inventer un identifiant CVE, une date, une version ou un lien. Recopier ces éléments exactement comme ils figurent dans l'export.
- Chaque affirmation du brief s'appuie sur un lien présent dans l'export.
- Ne jamais lire, résumer ni transmettre la section « Notes personnelles » des fiches à un modèle cloud. Ne jamais la modifier.
- Ne jamais écrire dans `valides/` : ce dossier appartient à l'humain qui relit.
- Si une information manque, écrire « à vérifier » au lieu de la deviner.
- Dans ta réponse finale, liste les éléments retenus que tu as écartés (hors périmètre de fiche-besoin.yaml) et la raison.

## Entrées

1. Le fichier `veille/semaine-AAAA-MM-JJ.json` le plus récent (date la plus récente dans le nom).
2. Le fichier `fiche-besoin.yaml` à la racine, pour savoir quels produits comptent.

Chaque élément de l'export a les champs : date, source, titre, lien, categorie_ia, score, decision, commentaire. Ne traite que les éléments dont decision vaut « retenu ».

## Étape 1 : mettre à jour le coffre

Pour chaque produit concerné, ouvrir `coffre/<Produit>.md`.

- Ajouter dans la section `## Historique` une ligne au format `- AAAA-MM-JJ : <résumé en une phrase>`, suivie du lien sur la ligne suivante.
- Ne pas ajouter un lien déjà présent dans la fiche.
- Mettre à jour `maj` avec la date de l'export, et ajouter la source à `sources` si elle n'y est pas.
- Ne pas modifier `statut` d'une fiche existante.
- Si la fiche n'existe pas, la créer avec cet en-tête, puis `# <Produit>`, `## Historique`, `## Notes personnelles` (vide) :

```
---
type: vulnerabilite
statut: à surveiller
sources: [<source>]
maj: AAAA-MM-JJ
---
```

## Étape 2 : écrire le brouillon

Créer `brouillons/brief-AAAA-MM-JJ.md` (date de l'export), avec trois sections dans cet ordre :

- `## Urgents` : éléments avec une échéance proche ou une exploitation confirmée dans le commentaire ou le titre.
- `## À surveiller` : les autres éléments retenus.
- `## Décisions à prendre` : ce que le RSSI doit trancher, une phrase par décision.

Contraintes :

- 300 mots au maximum, en français, ton direct.
- Chaque ligne porte une date et un lien.
- Trier par échéance la plus proche en premier.
- Pas de score CVSS, pas de version corrigée, sauf s'ils sont dans l'export.
- Dernière ligne exacte : `Brief généré automatiquement, relu par : ____`
- Chaque ligne mentionne l'identifiant (CVE ou version) tel qu'il figure dans l'export.
- Séparer la date du reste avec deux-points, jamais avec un tiret long.