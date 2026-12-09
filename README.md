# Veille : vulnérabilités exploitées touchant le parc web

**Sujet :** vulnérabilités exploitées qui touchent un parc donné (Drupal, TYPO3, GeoServer, Apache, nginx, PHP). **Destinataire :** RSSI de l'école.

## Schéma de la chaîne

Sources (RSS, API, pages) → n8n (collecte, filtre, dédoublonne, classe avec l'IA) → Telegram (urgents) → Google Sheets (registre) ← qualification manuelle → veille/semaine-AAAA-MM-JJ.json (export lundi) → Hermes (cron + skill) → fiches Obsidian + brouillons/brief-AAAA-MM-JJ.md → relecture → valides/ → n8n → Notion (base Briefs + page Radar) → « brief publié »

## Modèle LLM

- Fournisseur : OpenRouter
- Modèle : openai/gpt-4o-mini
- Credential n8n : OpenRouter (Base URL: https://openrouter.ai/api/v1)
- Clé API : dans .env (variable OPENROUTER_API_KEY)

## Google Sheets Registre

- Projet GCP : `veille-vulnerabilites`
- Compte de service : `n8n-veille@veille-vulnerabilites.iam.gserviceaccount.com`
- Credential n8n : `Google Sheets Service Account`
- **Sheet ID** : `1BkNebsZAgmoMv_gOuRRmjbkhmPSaPEMiqOZWhxAGaJY`
- URL : https://docs.google.com/spreadsheets/d/1BkNebsZAgmoMv_gOuRRmjbkhmPSaPEMiqOZWhxAGaJY/edit
- Colonnes : date, source, titre, lien, categorie_ia, score, decision, commentaire

## Alertes Telegram

- Bot : @veille_vuln_bot (créé via @BotFather)
- Groupe cible : Alertes veille vulnérabilités (bot ajouté comme administrateur)
- Credential n8n : Telegram API
- Variables dans .env : TELEGRAM_BOT_TOKEN et TELEGRAM_CHAT_ID (jamais committées)
- Envoi validé depuis n8n via le nœud Telegram (Send Message)

## Mode d'emploi

- n8n monté sur ./veille-vulnerabilites-parc-web:/home/node/veille
- Secrets dans .env (voir .env.example), jamais committés.
- Briefs publiés uniquement après déplacement dans valides/.

## Configuration Notion (n8n-veille)

Documentation de la configuration Notion utilisée par le workflow **n8n-veille** dans l'espace de travail **Espace de Merveille shalom**.

### Intégration et authentification n8n

- **Intégration interne Notion :** `n8n-veille` (connectée à *Espace de Merveille shalom*)
- **Credential n8n :** `Notion API` (authentifié via le jeton d'intégration interne — *ne jamais versionner le jeton secret dans ce dépôt*)

### Base de données cible : `Briefs`

- **ID de la base (`Briefs`) :** `431aa323058a801ab263cdb39f98905e`
- **URL de référence :** `https://app.notion.com/p/431aa323058a801ab263cdb39f98905e?v=431aa323058a8029bf40000c321fb7b0`
- **Accès :** intégration `n8n-veille` autorisée (`•••` → *Connexions*)

#### Propriétés de `Briefs`

| Propriété | Type Notion | Usage dans n8n |
| :--- | :--- | :--- |
| `Titre` | Title | Titre principal du brief |
| `Semaine` | Texte (*Text*) | Identifiant ou période de la semaine |
| `Nb Urgents` | Nombre (*Number*) | Nombre d'éléments urgents détectés |
| `Lien GitHub` | URL | Lien vers la ressource ou le dépôt GitHub |

### Pages annexes

- **Page `À propos`**
  - **ID :** `431aa323058a80259dd6d5cda01bc9c8`
  - **URL :** `https://app.notion.com/p/propos-431aa323058a80259dd6d5cda01bc9c8?pvs=12`
  - **Rubriques :** *Destinataire*, *Périmètre*, *Sources principales*, *Fréquence*
  - **Connexion :** `n8n-veille` activée
- **Page `Radar`**
  - **ID :** `431aa323058a8030ac17e6615d3174da`
  - **URL :** `https://app.notion.com/p/Radar-431aa323058a8030ac17e6615d3174da`
  - **Connexion :** `n8n-veille` activée

### Ressource Notion supplémentaire relevée

- **Autre ID / lien :** `3ffaa323058a814f833bd7fda115f0d9` (`https://app.notion.com/p/3ffaa323058a814f833bd7fda115f0d9?v=3ffaa323058a815a8bf9000c8a6bd200`) — *à rattacher ou préciser si cela correspond à une vue/base secondaire de votre workflow.*
## Hermes : planification hebdomadaire (brief-veille)

Le brief est généré chaque lundi à 8h par une tâche planifiée Hermes qui applique la compétence `brief-veille` (`hermes/skills/brief-veille/SKILL.md`).

### Commande (à lancer sur la machine hôte)

```powershell
hermes cron create "0 8 * * 1" "Applique la compétence brief-veille au fichier veille/semaine-*.json le plus récent : mets à jour coffre/ et écris le brouillon dans brouillons/." --skill brief-veille --name brief-hebdo --workdir "C:\chemin\vers\n8n-project" --deliver local
```

- `0 8 * * 1` : tous les lundis à 8h00.
- `--workdir` : chemin absolu du dépôt, à adapter à la machine hôte.
- `--deliver local` : la sortie reste sur la machine, rien n'est envoyé.

### Vérification

```powershell
hermes cron list
hermes cron run brief-hebdo
```

Test effectué en local sur un export fictif : brouillon créé dans `brouillons/`, fiche créée dans `coffre/`, Notes personnelles intactes. Le job d'essai a ensuite été supprimé (`hermes cron remove brief-hebdo`).

### Limites connues

- Hermes ne propose pas de restriction d'outils propre à un job planifié (`hermes cron edit --help`) : le réglage `hermes tools` est global par plateforme. Le périmètre « lecture et écriture de fichiers uniquement » est donc imposé par les règles du skill et par `--workdir`, pas par Hermes.
- Chaque exécution démarre une session vierge : tout le contexte doit être dans le skill et dans les fichiers.
- Le brouillon doit être relu par un humain avant tout déplacement dans `valides/`.