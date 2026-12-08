# Veille : vulnérabilités exploitées touchant le parc web

Sujet : vulnérabilités exploitées qui touchent un parc donné (Drupal, TYPO3, GeoServer, Apache, nginx, PHP).
Destinataire : RSSI de l'école.

## Schéma de la chaîne

Sources (RSS, API, pages) → n8n (collecte, filtre, dédoublonne, classe avec l'IA) → Telegram (urgents)
→ Google Sheets (registre) ← qualification manuelle
→ veille/semaine-AAAA-MM-JJ.json (export lundi)
→ Hermes (cron + skill) → fiches Obsidian + brouillons/brief-AAAA-MM-JJ.md
→ relecture → valides/
→ n8n → Notion (base Briefs + page Radar) → « brief publié »

## Modèle LLM

- Fournisseur : OpenRouter
- Modèle : `openai/gpt-4o-mini`
- Credential n8n : `OpenRouter` (Base URL: https://openrouter.ai/api/v1)
- Clé API : dans `.env` (variable `OPENROUTER_API_KEY`)

## Alertes Telegram

- Bot : `@veille_vuln_bot` (créé via `@BotFather`)
- Groupe cible : **Alertes veille vulnérabilités** (bot ajouté comme administrateur)
- Credential n8n : `Telegram API`
- Variables dans `.env` : `TELEGRAM_BOT_TOKEN` et `TELEGRAM_CHAT_ID` (jamais committées)
- Envoi validé depuis n8n via le nœud **Telegram** (`Send Message`)

## Mode d'emploi

- n8n monté sur `./veille-vulnerabilites-parc-web:/home/node/veille`
- Secrets dans `.env` (voir `.env.example`), jamais committés.
- Briefs publiés uniquement après déplacement dans `valides/`.

## Notion (vitrine pour le destinataire)

Notion ne contient que des contenus validés et publics. n8n y publie un brief dès qu'il arrive dans `valides/`.

- Connexion : `n8n-veille` (jeton d'API). Le jeton est enregistré dans le credential n8n `Notion API`, jamais dans le dépôt ni dans un export de workflow.
- Droits : lire, mettre à jour et insérer du contenu. Aucune information sur les utilisateurs.
- La connexion est partagée avec la page parente « Veille vulnérabilités parc web » (menu ⋯, Connexions). La base Briefs, la page Radar et la page À propos en héritent.

| Élément | Type | Identifiant |
|---|---|---|
| Briefs | Base de données | 43000e5f60b2807fa9ab000c9f124568 |
| Radar | Page | 43000e5f60b28046a7f8ce1cff04b813 |
| À propos | Page | 43000e5f60b280dea4ecff8960af32d4 |

Propriétés de la base Briefs. Ne pas les renommer : n8n s'appuie sur ces noms exacts.

| Propriété | Type |
|---|---|
| Titre | Titre |
| Semaine | Texte (ex. 2026-12-07) |
| Nb urgents | Nombre |
| Lien GitHub | URL |

Vérification : un nœud Notion « Create a database page » sur Briefs, lancé à la main, doit ajouter une ligne. Si n8n dit que la base est introuvable, la connexion n'est pas partagée avec la page parente.

Si le jeton est exposé par erreur (message, capture, commit) : le régénérer dans Notion, puis mettre à jour le credential n8n.
