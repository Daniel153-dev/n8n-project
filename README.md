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
