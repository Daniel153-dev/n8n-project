# Répartition des tâches — Équipe veille vulnérabilités parc web

**Équipe** : NITHA, NKONO, KJOB, SHALOM, PEDIE  
**Dépôt GitHub** : https://github.com/Daniel153-dev/n8n-project.git (poussé par NITHA)  
**Étape actuelle** : **ÉTAPE 4 — RELECTURE & DIFFUSION** (NITHA : 4.1, 4.2)

---

## Principes d'attribution

1. **Priorité professeur** : Les tâches critiques/complexes (sur lesquelles le professeur questionnera) → **NITHA, KJOB, NKONO**
2. **Telegram** : Toutes les tâches liées à Telegram → **NKONO** (utilisateur Telegram)
3. **GitHub** : NITHA a initialisé et poussé le dépôt

---

## Répartition détaillée par étape

### ÉTAPE 1 — CADRAGE

#### 1.1 Fiche besoin
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI**

**Procédure :**
1. Ouvrir `fiche-besoin.yaml` dans le dépôt
2. Remplir tous les champs :
   - `destinataire` : RSSI de l'école
   - `decision_visee` : Corriger avant l'échéance, dans l'ordre du risque
   - `perimetre` : Drupal, TYPO3, GeoServer, Apache, nginx, PHP
   - `mots_cles` : RCE, unauthenticated, exploited, ransomware
   - `exclusions` : Produits absents du parc, preuves de concept non confirmées
   - `frequence` : Quotidienne, alerte immédiate si produit du parc
   - `livrable` : Brief hebdomadaire le lundi + alerte si urgent
   - `revue` : Tous les trois mois avec le RSSI
3. Commit : `git add fiche-besoin.yaml && git commit -m "docs(besoin): fiche besoin validée"`

#### 1.2 Carte des sources (10+ sources)
**Responsable : KJOB** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI**

**Procédure :**
1. Ouvrir `sources.md`
2. Lister les 6 sources du cours + 4 sources ajoutées minimum :
   - CISA KEV (JSON, primaire)
   - NVD API REST 2.0 (primaire)
   - CERT-FR (RSS, secondaire)
   - Avis éditeurs (RSS/API, primaire)
   - EPSS FIRST (API, probabilité exploitation 30j)
   - GitHub Advisory Database (GraphQL)
   - Avis sécurité Drupal (drupal.org)
   - Avis TYPO3 (typo3.org)
   - Avis GeoServer (GitHub Security Advisories)
   - Avis PHP/Apache/nginx (un ou plusieurs)
3. Pour chaque source : type (primaire/secondaire/tertiaire), format (RSS/API/page), position carte fiabilité × pertinence
4. Vérifier chaque flux (tester l'URL/API avant intégration)
5. Commit : `git add sources.md && git commit -m "docs(sources): carte des 10 sources justifiée"`

#### 1.3 Structure dépôt GitHub + premier commit
**Responsable : NITHA** | Criticité : ⭐⭐ | **GitHub Push : OUI** (déjà fait)

**Procédure :**
1. Créer l'arborescence complète (section 6 du TRAVAIL A FAIRE.md) :
   ```
   veille-vulnerabilites-parc-web/
   ├── README.md
   ├── fiche-besoin.yaml
   ├── sources.md
   ├── n8n/
   ├── hermes/skills/brief-veille/SKILL.md
   ├── coffre/
   ├── veille/
   ├── brouillons/
   ├── valides/
   ├── bilan.md
   ├── .env.example
   └── .gitignore
   ```
2. Créer `.gitignore` avec : `.env`, `credentials/`, `.obsidian/workspace*`
3. Créer `.env.example` avec noms variables (sans valeurs)
4. Premier commit : `git add . && git commit -m "chore: initial project structure"`
5. Push sur GitHub (déjà fait par NITHA)

---

### ÉTAPE 2 — CONNEXIONS & COLLECTE (partie la plus longue, à faire tôt)

#### 2.1 Google Sheets : projet Cloud, API, compte de service, credentials n8n
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (README seulement)

**Procédure :**
1. Console Google Cloud → Nouveau projet "veille-vulnerabilites"
2. Activer **Google Sheets API**
3. Créer **Compte de service** : nom "n8n-veille", rôle "Editor"
4. Télécharger clé JSON → copier contenu dans credential n8n "Google Sheets Service Account"
5. Créer Google Sheet "Registre Veille" avec colonnes (section 7) :
   - date, source, titre, lien, categorie_ia, score, decision, commentaire
6. Partager le Sheet avec l'email du compte de service (droit Éditeur)
6. Noter l'ID du Sheet (dans l'URL) pour n8n
7. Documenter dans README : étapes + ID Sheet

#### 2.2 Notion : intégration interne, jeton, partage base/page
**Responsable : SHALOM** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (README seulement)

**Procédure :**
1. Notion → Settings → Integrations → New integration "n8n-veille"
2. Copier **Internal Integration Token** → credential n8n "Notion API"
3. Créer base de données "Briefs" avec propriétés : Titre, Semaine, Nb Urgents, Lien GitHub
4. Créer page "Radar" (vide, sera remplie à l'étape 4)
5. Créer page "À propos" : destinataire, périmètre, sources principales, fréquence
6. Sur chaque base/page : menu ⋯ → Connexions → ajouter l'intégration "n8n-veille"
7. Noter IDs (base Briefs, page Radar, page À propos) pour n8n
8. Documenter dans README

#### 2.3 Modèle de langage : clé API, credential n8n
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (README)

**Procédure :**
1. Choisir fournisseur : OpenRouter (recommandé), Gemini, ou Ollama local
2. Créer clé API sur le fournisseur choisi
3. n8n → Credentials → "OpenAI API" (ou autre) → coller clé
4. Tester avec un nœud "OpenAI" simple (prompt test)
5. Noter le modèle utilisé (ex: `gpt-4o-mini`, `gemini-1.5-flash`) dans README
6. **Règle** : avec offre gratuite cloud → contenus publics uniquement

#### 2.4 Telegram : bot/webhook, credential n8n, test
**Responsable : NKONO** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (README seulement)

**Procédure :**
1. Ouvrir Telegram → @BotFather → `/newbot` → nom "Veille Vulnérabilités" → username "veille_vuln_bot"
2. Copier **Token API** (format `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)
3. n8n → Credentials → "Telegram API" → coller token
4. Créer groupe/canal pour les alertes → ajouter le bot comme admin
5. Récupérer **Chat ID** : envoyer un message au bot → `https://api.telegram.org/bot<TOKEN>/getUpdates` → chercher `chat.id`
6. Tester envoi : nœud n8n "Telegram" → Send Message → Chat ID + texte test
7. Documenter Token (dans `.env` seulement) et Chat ID dans README

#### 2.5 Workflow n8n collecte (quotidien) : reprise CC + classement IA
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/collecte.json)

**Procédure :**
1. Importer workflow du CC dans n8n
2. Ajouter nœud **OpenAI** (ou modèle choisi) après collecte :
   - Prompt : classer chaque élément en `urgent` / `à lire` / `hors sujet`
   - Basé sur : titre, source, mots-clés (RCE, unauthenticated, exploited, ransomware), périmètre produits
   - Output JSON : `{ "categorie_ia": "urgent|à lire|hors sujet", "raison": "..." }`
3. Ajouter nœud **Filter** : séparer 3 branches selon `categorie_ia`
4. Branche `urgent` → nœud Telegram (voir 2.7)
5. Branches `à lire` + `hors sujet` → convergent vers Google Sheets (voir 2.6)
6. Configurer **Schedule Trigger** : Every day à 06:00 (ou heure choisie)
7. Activer workflow → "Save & Execute" pour test
8. Exporter JSON → `n8n/collecte.json` → commit

#### 2.6 Workflow n8n collecte : nœud Google Sheets (écriture registre)
**Responsable : Nitha** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/collecte.json)

**Procédure :**
1. Dans workflow collecte, après convergence branches → nœud **Google Sheets**
2. Opération : **Append** (ajouter ligne)
3. Spreadsheet ID : ID du Sheet (étape 2.1)
4. Range : `A:H` (colonnes date à commentaire)
5. Mapping colonnes :
   - `date` : `{{ $now.format("YYYY-MM-DD") }}`
   - `source` : `{{ $json.source }}`
   - `titre` : `{{ $json.title }}`
   - `lien` : `{{ $json.link }}`
   - `categorie_ia` : `{{ $json.categorie_ia }}`
   - `score` : (laisser vide, rempli manuellement)
   - `decision` : (laisser vide, rempli manuellement)
   - `commentaire` : (laisser vide, rempli manuellement)
6. Option dédoublonnage : avant Append, nœud **Function** pour vérifier si `lien` existe déjà (lire Sheet, comparer)
7. Test : exécuter workflow → vérifier ligne ajoutée dans Sheet
8. Exporter workflow mis à jour → `n8n/collecte.json` → commit

#### 2.7 Workflow n8n collecte : nœud Telegram (alerte urgents)
**Responsable : Nitha** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/collecte.json)

**Procédure :**
1. Dans branche `urgent` du workflow collecte → nœud **Telegram**
2. Opération : **Send Message**
3. Chat ID : celui récupéré à l'étape 2.4
4. Texte :
   ```
   🚨 URGENT - {{ $json.titre }}
   Source : {{ $json.source }}
   Raison : {{ $json.raison }}
   Lien : {{ $json.link }}
   ```
5. Parse Mode : **Markdown**
6. Test : forcer un élément "urgent" → vérifier réception sur Telegram
7. Exporter workflow → commit



---

### ÉTAPE 3 — QUALIFICATION & ANALYSE

#### 3.1 Qualification quotidienne : score grille + décision dans registre
**Responsable : KJOB** | Criticité : ⭐⭐⭐ | **GitHub Push : NON** (Google Sheets uniquement)

**Procédure :**
1. Ouvrir Google Sheets "Registre Veille" (tous les 1-2 jours)
2. Pour chaque nouvelle ligne (categorie_ia ≠ vide, score = vide) :
   - Appliquer **grille de qualification** (5 critères, 0-2 points, total/10) :
     | Critère | 0 | 1 | 2 |
     |---|---|---|---|
     | Source | Anonyme | Média/expert reconnu | Source primaire |
     | Preuve | Affirmation seule | Captures/citations | Lien correctif/données |
     | Fraîcheur | > fréquence veille | Récent mais connu | Nouveau depuis dernière veille |
     | Recoupement | 1 source tertiaire | 2 sources même type | Confirmé source primaire |
     | Pertinence | Hors périmètre | Dans périmètre, sans décision | Appelle décision destinataire |
   - Score < 6 → `decision` = `écarté`
   - Score ≥ 6 → `decision` = `retenu`
   - Remplir `commentaire` : 1 phrase (pourquoi cette décision, quoi vérifier)
3. Filtrer pour voir progression
4. Objectif : 0 ligne non qualifiée le lundi matin

#### 3.2 Workflow n8n export (lundi matin) : éléments retenus → JSON
**Responsable : PEDIE** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/export-hebdo.json)

**Procédure :**
1. Créer **nouveau workflow** n8n "Export Hebdo"
2. Trigger : **Schedule** → Every Monday à 07:00
3. Nœud **Google Sheets** : Read → Range `A:H` → Filter : `decision` = `retenu` ET `date` ≥ lundi dernier
4. Nœud **Function** : formatter sortie → array d'objets `{date, source, titre, lien, categorie_ia, score, decision, commentaire}`
5. Nœud **Write Binary File** :
   - File Name : `veille/semaine-{{ $now.format("YYYY-MM-DD") }}.json`
   - Data : JSON stringifié
   - Options : Create Directory if not exists
6. Chemin : `/home/node/veille/veille/semaine-YYYY-MM-DD.json` (volume monté)
7. Test : exécuter manuellement → vérifier fichier dans `veille/`
8. Exporter → `n8n/export-hebdo.json` → commit

#### 3.3 Compétence Hermes `brief-veille` : lecture export, MAJ Obsidian, écriture brouillon
**Responsable : KJOB** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (SKILL.md + coffre/ + brouillons/)

**Procédure :**
1. Aller dans `hermes/skills/brief-veille/SKILL.md`
2. Définir la compétence (lecture/écriture fichiers uniquement) :
   - Input : `veille/semaine-YYYY-MM-DD.json`
   - Actions :
     1. Lire le JSON
     2. Pour chaque élément retenu :
        - Identifier produit/vulnérabilité concerné
        - Lire fiche existante dans `coffre/` (si existe)
        - MAJ fiche : ajouter entrée `Historique` avec date, CVE, lien source
        - Si nouvelle → créer fiche avec frontmatter (type, statut, sources, maj)
     3. Rédiger brouillon `brouillons/brief-YYYY-MM-DD.md` :
        - Structure : Urgents, À surveiller, Décisions à prendre
        - Sourcer ligne par ligne (lien + date)
        - Tri conforme fiche besoin (ordre risque)
3. Test : `hermes skill test brief-veille --input veille/semaine-2026-XX-XX.json`
4. Vérifier : fiches `coffre/` mises à jour + brouillon créé
5. Commit `SKILL.md` si modifié

#### 3.4 Cron Hermes : `hermes cron create` (1h après export)
**Responsable : KJOB** | Criticité : ⭐⭐ | **GitHub Push : OUI** (README documenté)

**Procédure :**
1. Export n8n à 07:00 lundi → cron Hermes à 08:00
2. Commande :
   ```bash
   hermes cron create brief-hebdo \
     --skill brief-veille \
     --schedule "0 8 * * 1" \
     --input "veille/semaine-{{date}}.json" \
     --output "brouillons/brief-{{date}}.md"
   ```
3. Vérifier : `hermes cron list` → voir "brief-hebdo" actif
4. Test manuel : `hermes cron run brief-hebdo` → vérifier brouillon généré
5. Documenter dans README : commande exacte + schedule

---

### ⚡ ÉTAPE 4 — RELECTURE & DIFFUSION **← ÉTAPE ACTUELLE**

#### 4.1 Relecture brouillon (checklist) : corrections, déplacement `brouillons/` → `valides/`
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (2 commits distincts)

**Procédure :**
1. Chaque lundi/mardi : ouvrir `brouillons/brief-YYYY-MM-DD.md`
2. Appliquer **checklist séance 2** :
   - [ ] Liens présents et valides
   - [ ] Identifiants CVE exacts (format CVE-YYYY-NNNNN)
   - [ ] Dates justes (publication, échéance correctif)
   - [ ] Rien d'inventé (pas d'hallucination IA)
   - [ ] Tri conforme fiche besoin (ordre risque : corriger > surveiller > informer > écarter)
   - [ ] Ton adapté destinataire (RSSI, technique mais actionnable)
   - [ ] Longueur : bref (1-2 pages max)
3. Corriger directement dans le fichier (Obsidian ou éditeur)
4. Déplacer : `mv brouillons/brief-YYYY-MM-DD.md valides/brief-YYYY-MM-DD.md`
5. **Deux commits distincts** (traçabilité esprit critique) :
   ```bash
   git add brouillons/brief-YYYY-MM-DD.md && git commit -m "docs(brief): brouillon semaine YYYY-MM-DD"
   git add valides/brief-YYYY-MM-DD.md && git commit -m "docs(brief): relecture semaine YYYY-MM-DD"
   ```

#### 4.2 Commit des deux versions (brouillon puis validé)
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (voir 4.1)

**Procédure :** Voir 4.1 (déjà inclus). L'écart entre les deux commits montre le travail critique.

#### 4.3 Workflow n8n publication : Local File Trigger sur `valides/` → Notion
**Responsable : NKONO** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/publication.json)

**Procédure :**
1. Créer **nouveau workflow** n8n "Publication Brief"
2. Trigger : **Local File Trigger** → Watch directory `/home/node/veille/valides/` → Event "Create"
3. Nœud **Read Binary File** : lire le fichier `.md` déclencheur
4. Nœud **Function** : parser Markdown → extraire titre, semaine, nombre urgents, contenu
5. Nœud **Notion** : **Create Page** dans base "Briefs" (ID noté étape 2.2)
   - Properties mapping :
     - Titre : `{{ $json.titre }}`
     - Semaine : `{{ $json.semaine }}`
     - Nb Urgents : `{{ $json.nb_urgents }}`
     - Lien GitHub : `https://github.com/Daniel153-dev/n8n-project/blob/main/valides/{{ $json.filename }}`
6. Nœud **Function** : récupérer URL page Notion créée → passer au nœud Telegram
7. Test : créer fichier test dans `valides/` → vérifier page Notion créée
8. Exporter → `n8n/publication.json` → commit

#### 4.4 Workflow n8n publication : envoi lien Notion sur Telegram
**Responsable : NKONO** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (n8n/publication.json)

**Procédure :**
1. Dans workflow "Publication Brief" (après nœud Notion Create Page)
2. Nœud **Telegram** : **Send Message**
3. Chat ID : même que 2.4
4. Texte :
   ```
   ✅ Brief publié — Semaine {{ $json.semaine }}
   {{ $json.titre }}
   {{ $json.nb_urgents }} urgent(s)
   🔗 Notion : {{ $json.notion_url }}
   🔗 GitHub : {{ $json.github_url }}
   ```
5. Test : déclencher avec fichier test → vérifier message Telegram reçu
6. Exporter workflow mis à jour → commit

#### 4.5 Page Notion « Radar » : MAJ 4 anneaux (corriger, surveiller, informer, écarter)
**Responsable : SHALOM** | Criticité : ⭐⭐ | **GitHub Push : OUI** (commit optionnel)

**Procédure :**
1. Après chaque brief validé (hebdo) : ouvrir page Notion "Radar"
2. Pour chaque technologie/menace citée dans le brief :
   - Déterminer anneau selon criticité et décision visée :
     - **Corriger** : vulnérabilité exploitée, correctif dispo, échéance proche
     - **Surveiller** : vulnérabilité connue, pas encore exploitée, correctif en cours
     - **Informer** : info contexte, pas d'action immédiate
     - **Écarter** : hors périmètre, faux positif, risque négligeable
   - Déplacer carte/entrée dans la bonne colonne (Kanban) ou mettre à jour tableau
3. Ajouter date MAJ : "Dernière MAJ : YYYY-MM-DD"
4. Commit optionnel : `git commit --allow-empty -m "chore(radar): MAJ semaine YYYY-MM-DD"`

---

### ÉTAPE 5 — BILAN & SOUTENANCE

#### 5.1 Bilan 1-2 pages : chiffres, sources, erreurs IA, améliorations
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : OUI** (bilan.md)

**Procédure :**
1. Ouvrir `bilan.md`
2. Calculer (depuis registre Google Sheets + histórico n8n) :
   - Nombre total éléments collectés par source
   - Part des éléments retenus (retenu / total)
   - Taux d'accord IA vs décision : (categorie_ia = urgent ET decision = retenu) + (categorie_ia ≠ urgent ET decision = écarté) / total qualifié
3. Rédiger sections :
   - **Chiffres clés** (tableau)
   - **Sources utiles** (fiables, pertinentes) / **Sources inutiles** (bruit, doublons, format instable)
   - **Erreurs IA repérées** : faux urgents, hors sujet classés "à lire", CVE manqués
   - **Ce que je changerais** : sources, prompt IA, fréquence, grille, outils
4. Commit : `git add bilan.md && git commit -m "docs(bilan): bilan final projet"`

#### 5.2 Démonstration live : collecte → registre → brouillon → correction → publication
**Responsable : NITHA** | Criticité : ⭐⭐⭐ | **GitHub Push : NON** (pas de fichier)

**Procédure :**
1. Préparer scénario démo (15 min) :
   - Lancer collecte manuelle n8n → montrer exécutions
   - Ouvrir Google Sheets → montrer ligne ajoutée, score, décision
   - Lancer export + Hermes cron → montrer brouillon généré
   - Ouvrir brouillon → montrer correction → déplacer vers `valides/`
   - Montrer page Notion créée + message Telegram reçu
2. Répéter 2-3 fois en conditions réelles
3. Noter temps de chaque étape pour fluidité

#### 5.3 Support soutenance (slides/graphique Obsidian)
**Responsable : SHALOM** | Criticité : ⭐⭐ | **GitHub Push : NON** (PDF non committé)

**Procédure :**
1. Créer slides (5-8) : sujet, chaîne, résultats, difficultés, leçons
2. Ouvrir Obsidian → Vue Graphique (`Ctrl+G`) → capturer réseau fiches `coffre/`
3. Intégrer capture dans slides
4. Exporter PDF → `soutenance.pdf` (non committé, pour le jour J)

#### 5.4 Export registre Google Sheets (.xlsx) + capture histórico n8n
**Responsable : NKONO** | Criticité : ⭐⭐ | **GitHub Push : OUI** (optionnel .xlsx)

**Procédure :**
1. Google Sheets → Fichier → Télécharger → Microsoft Excel (.xlsx) → `registre-veille.xlsx`
2. n8n → Executions → Capture écran (historique couvrant toute la durée)
3. Déposer les deux dans dossier partagé enseignant (ou selon consignes)
4. Commit optionnel : `git add registre-veille.xlsx && git commit -m "chore: export registre final"`

---

## TÂCHES TRANSVERSES / SUPPORT

#### 6.1 Fiches Obsidian (création, liens [[ ]], MAJ historique)
**Responsable : PEDIE** | **GitHub Push : OUI** (coffre/)

**Procédure :**
1. Modèle fiche (voir `coffre/Drupal Core.md`) :
   ```yaml
   ---
   type: vulnerabilite
   statut: à surveiller
   sources: [CISA KEV, NVD]
   maj: 2026-XX-XX
   ---
   # Nom Produit/Vulnérabilité
   Utilisé par : [[Site de l'école]]
   ## Historique
   - YYYY-MM-DD : CVE-XXXX-XXXXX ajoutée KEV, échéance JJ/MM. https://nvd.nist.gov/...
   ## Notes personnelles
   - Action à vérifier...
   ```
2. À chaque brief : créer/MAJ fiches concernées
3. Ajouter liens `[[ ]]` entre fiches (produit ←→ vulnérabilité ←→ site)
4. Vue Graphique Obsidian = support soutenance

#### 6.2 Vérification secrets (`.env`, `.gitignore`, `git diff --staged`)
**Responsable : SHALOM** | **GitHub Push : NON** (processus de vérification)

**Procédure :**
1. Avant **chaque commit** : `git diff --staged` → vérifier AUCUN secret (token, clé, password)
2. Vérifier `.gitignore` contient : `.env`, `credentials/`, `*.json` (si credentials), `.obsidian/workspace*`
3. Vérifier `.env.example` à jour (noms variables seulement)
4. Alerter équipe si secret détecté → `git reset HEAD <fichier>` avant commit

#### 6.3 Documentation README / mode d'emploi
**Responsable : SHALOM** | **GitHub Push : OUI** (README.md)

**Procédure :**
1. Maintenir `README.md` à jour :
   - Schéma chaîne (à jour)
   - Mode d'emploi : montage n8n (`-v ./veille-vulnerabilites-parc-web:/home/node/veille`)
   - Variables `.env` (référence `.env.example`)
   - Commandes Hermes (cron, skill test)
   - Liens utiles (Notion, Sheet, GitHub)
2. Commit à chaque changement significatif

#### 6.4 Veille quotidienne (surveillance exécutions n8n, alertes)
**Responsable : NKONO** | **GitHub Push : NON** (surveillance seulement)

**Procédure :**
1. Chaque matin : ouvrir n8n → Executions → vérifier workflow collecte "Success"
2. Vérifier Telegram : alerte urgents reçue ?
3. Si échec : consulter logs n8n → corriger (relancer, ajuster filtre, etc.)
4. Signaler à NITHA si problème récurrent

---

## RÉSUMÉ PAR MEMBRE

| Membre | Rôle principal | Tâches critiques (professeur) | **Tâches ACTUELLES** | Numéros tâches |
|--------|----------------|-------------------------------|----------------------|----------------|
| **NITHA** | Lead technique, architecture, GitHub | Fiche besoin, workflows n8n collecte/export, relecture brief, bilan, soutenance | **4.1 Relecture brouillon, 4.2 Commit deux versions** | 1.1, 1.3, 2.1, 2.3, 2.4, 2.5, 2.8, 3.2, **4.1, 4.2**, 5.1, 5.2 |
| **KJOB** | IA/Analyse, Hermes, qualification | Carte sources, compétence Hermes, qualification registre, export hebdo | — | 1.2, 3.1, 3.3, 3.4 |
| **NKONO** | Telegram, Google Sheets, Notion, ops | Connexions (Sheets/Notion/Telegram), alertes Telegram, publication Notion→Telegram, registre export | — | 2.1, 2.2, 2.4, 2.6, 2.7, 3.1, 4.3, 4.4, 5.4, 6.4 |
| **SHALOM** | Documentation, Radar, support | Page Radar Notion, README, vérif secrets, support soutenance | — | 4.5, 5.3, 6.2, 6.3 |
| **PEDIE** | Obsidian, veille quotidienne, support | Fiches Obsidian, surveillance n8n, export registre | — | 3.1, 5.4, 6.1, 6.4 |

---

## POINTS DE VIGILANCE (RAPPEL)

- **Aucun secret dans le dépôt** : `.env` dans `.gitignore`, vérif `git diff --staged` à chaque commit
- **Cloud gratuit = contenus publics seulement** : notes privées Obsidian jamais envoyées au modèle
- **Hermes** : droits lecture/écriture fichiers uniquement (pas d'autres outils)
- **Publication** : seul le déplacement vers `valides/` déclenche la publication (revue humaine obligatoire)
- **Commits réguliers** : historique réparti sur toute la durée (pas concentré à la fin)
- **Dédoublonnage** : sur `lien` ou `cveID`, `Clear Deduplication History` pendant les tests
- **Deux commits par brief** : brouillon → validé (traçabilité esprit critique)