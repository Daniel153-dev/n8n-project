Voici le contenu du PDF, transcrit tel quel.

---

# Projet final : votre chaîne de veille

*Veille technologique · Bachelor 3 · IABD, GL et cybersécurité*

**Page de garde**

Projet final
**Votre chaîne de veille**
n8n, Google Sheets, Hermes, Obsidian, Notion, GitHub
Veille technologique · Bachelor 3 · 2026-2027

| | |
|---|---|
| **Spécialités** | IABD, GL, cybersécurité |
| **Poids** | 50 % de la note finale |
| **Enseignant** | Evaris Fomekong |
| **Version** | 3 décembre 2026 |

KEYCE, École supérieure française · Informatique & Intelligence Artificielle

---

## 1. Le projet

Pendant le cours, vous avez construit les pièces d'un dispositif de veille : une fiche besoin, une carte des sources, un workflow de collecte n8n (au contrôle continu) et une compétence Hermes qui rédige un brief. Le projet final consiste à assembler ces pièces en une chaîne complète, puis à la faire vivre pendant plusieurs semaines sur le sujet de votre spécialité.

Le but n'est pas d'accumuler des outils. Chaque outil de la chaîne a un rôle précis, et vous devez pouvoir expliquer pourquoi il est là. Ce qui compte, c'est que votre veille produise chaque semaine un livrable fiable, relu, et utile à son destinataire.

La durée du projet, les dates des jalons et l'organisation (seul ou en équipe) sont fixées par l'enseignant au lancement.

## 2. La chaîne à construire

La chaîne reprend le cycle de la veille vu en séance 1. Les informations entrent par n8n, sont qualifiées dans un registre, analysées par Hermes, conservées dans Obsidian, publiées dans Notion, et vous êtes prévenu sur Telegram. GitHub garde la trace de tout ce que vous configurez.

| Outil | Rôle | Ce qu'il contient ou fait |
|---|---|---|
| n8n | Collecte et automatisation | Workflow de collecte du CC, amélioré ; écriture dans le registre ; alertes ; publication dans Notion |
| Google Sheets | Registre de veille | Une ligne par élément collecté, avec la catégorie proposée par l'IA, votre score de qualification et votre décision |
| Hermes Agent | Analyste | Lit les éléments retenus de la semaine, rédige les fiches Obsidian et le brouillon du brief |
| Obsidian | Carnet privé du veilleur | Une fiche par technologie, produit ou vulnérabilité suivie, reliées entre elles ; notes personnelles |
| Notion | Vitrine partagée | Les briefs validés et une page « Radar » lisibles par le destinataire |
| Telegram | Alerte | Un message immédiat pour chaque élément urgent, et un message quand un brief est publié |
| GitHub | Traçabilité | Fiche besoin, workflows exportés, compétences Hermes, coffre Obsidian, briefs : tout est versionné |

Le schéma de circulation de l'information est le suivant :

**Circulation de l'information**

```
Sources (RSS, API, pages)
 │ chaque jour
 ▼
n8n : collecte, filtre, dédoublonne, classe avec l'IA ──► Telegram (urgents)
 │
 ▼
Google Sheets : registre ◄── VOUS : score de la grille, décision (retenu, écarté)
 │ chaque lundi, n8n exporte les éléments retenus dans le dossier veille/
 ▼
Hermes (cron + compétences) ──► Obsidian : fiches mises à jour
 │ └─► brouillons/brief-AAAA-MM-JJ.md
 ▼
VOUS : relecture, corrections, déplacement dans valides/
 │
 ▼
n8n : publication dans Notion ──► Telegram : « brief publié »
```

> **Deux contrôles humains obligatoires : L'IA propose, vous décidez.** La chaîne contient deux étapes que vous faites vous-même : la qualification de chaque élément retenu dans le registre, et la relecture du brief avant publication.

Un brief n'est publié que lorsque vous avez déplacé le fichier du dossier brouillons/ vers le dossier valides/. Ce geste est volontaire : rien ne part chez le destinataire sans vous.

## 3. Ce qui est évalué

> **Votre historique fait partie de la note :** L'enseignant lit l'historique du dépôt GitHub, l'historique des exécutions n8n et les lignes du registre. Une chaîne qui a vraiment tourné pendant plusieurs semaines vaut davantage qu'une chaîne parfaite montée la veille du rendu.

Les points regardés :

- la méthode : une fiche besoin précise, une carte d'au moins dix sources justifiées, des sources primaires pour l'essentiel ;
- la régularité : des collectes quotidiennes, un brief chaque semaine, des commits répartis sur toute la durée du projet ;
- la qualification : des scores de la grille remplis, des décisions cohérentes avec la fiche besoin ;
- l'esprit critique : les corrections que vous avez apportées aux brouillons de Hermes, visibles dans l'historique Git (brouillon puis version validée) ;
- la qualité des livrables : des briefs courts, sourcés ligne par ligne, adaptés au destinataire ;
- la sécurité et la confidentialité : aucun secret dans le dépôt, aucune donnée interne envoyée à un modèle gratuit, des droits limités pour l'agent ;
- la soutenance : une démonstration de la chaîne et un retour honnête sur ce qui a marché ou non.

## 4. Règles

- Le dépôt GitHub est privé : votre coffre Obsidian peut contenir des notes personnelles. Invitez l'enseignant comme collaborateur.
- Aucun secret dans le dépôt : clés API, jetons Notion, fichiers de compte de service Google. Utilisez un fichier .env listé dans .gitignore.
- Avec une offre gratuite de modèle dans le cloud, on n'envoie que des contenus publics. Les notes privées d'Obsidian ne sont jamais données au modèle cloud.
- La compétence Hermes du brief n'a besoin que de lire et d'écrire des fichiers : ne lui donnez pas d'autres outils pour la tâche planifiée.
- Les outils d'IA sont autorisés pour vous aider à configurer. Vous devez pouvoir expliquer chaque nœud, chaque compétence et chaque choix en soutenance.

## 5. Les étapes

### Étape 1 : cadrage

1. Reprenez votre fiche besoin du cours et faites-la valider par l'enseignant : destinataire, décision visée, périmètre, exclusions, fréquence, livrable.
2. Complétez votre carte des sources (au moins dix) et notez pour chacune son type, son format et sa place sur la carte fiabilité × pertinence.
3. Créez le dépôt GitHub privé avec la structure de la section 6, et faites un premier commit.

### Étape 2 : collecte et registre

1. Repartez de votre workflow du CC. Ajoutez le classement par IA (urgent, à lire, hors sujet) vu en séance 2.
2. Ajoutez un nœud Google Sheets qui ajoute chaque nouvel élément au registre, avec les colonnes de la section 7.
3. Branchez la sortie « urgent » sur Telegram : un message court avec le titre, le lien et la raison.
4. Publiez le workflow pour qu'il tourne chaque jour. Exportez-le dans le dépôt à chaque modification.

### Étape 3 : qualification et analyse

1. Chaque jour ou tous les deux jours, ouvrez le registre : remplissez le score de la grille et la décision (retenu ou écarté) des nouveaux éléments.
2. Créez un second workflow n8n qui, chaque lundi matin, exporte les éléments retenus de la semaine dans veille/semaine-AAAA-MM-JJ.json.
3. Adaptez la compétence brief-veille : Hermes lit ce fichier, met à jour les fiches de votre coffre Obsidian et écrit le brouillon dans brouillons/.
4. Planifiez la tâche avec hermes cron create, une heure après l'export.

### Étape 4 : relecture et diffusion

1. Relisez chaque brouillon avec la liste de contrôle de la séance 2. Corrigez-le, puis déplacez-le dans valides/. Commitez les deux versions : l'écart entre elles montre votre travail critique.
2. Créez un troisième workflow n8n qui surveille le dossier valides/ (nœud Local File Trigger), crée une page dans la base Notion « Briefs », puis envoie le lien sur Telegram.
3. Tenez à jour la page Notion « Radar » : les technologies ou menaces suivies, classées en quatre anneaux (adopter, essayer, évaluer, attendre ; ou pour la sécurité : corriger, surveiller, informer, écarter).

### Étape 5 : bilan et soutenance

1. Rédigez un bilan d'une à deux pages : chiffres (éléments collectés, retenus, briefs publiés), sources utiles ou inutiles, erreurs de l'IA repérées, ce que vous changeriez.
2. Préparez une démonstration en direct : une collecte, une ligne du registre, un brouillon, sa correction, sa publication.

## 6. Structure du dépôt GitHub

**Arborescence attendue**

```
veille-<sujet>/
├── README.md # sujet, destinataire, schéma de la chaîne, mode d'emploi
├── fiche-besoin.yaml
├── sources.md # carte des sources et justification
├── n8n/ # exports JSON des workflows (collecte, export, publication)
├── hermes/skills/brief-veille/SKILL.md
├── coffre/ # coffre Obsidian (fiches, modèles)
├── veille/ # fichiers exportés par n8n chaque semaine
├── brouillons/ # briefs écrits par Hermes
├── valides/ # briefs relus et corrigés par vous
├── bilan.md
├── .env.example # noms des variables, sans les valeurs
└── .gitignore # .env, credentials, .obsidian/workspace*
```

Lancez n8n en montant le dossier du dépôt comme dossier partagé (`-v ./veille-<sujet>:/home/node/veille`) : n8n peut alors écrire dans veille/ et surveiller valides/ avec le nœud Local File Trigger, et Hermes travaille sur les mêmes fichiers.

Les messages de commit suivent la convention vue en cours de Git (feat(n8n): alerte Telegram pour les urgents, docs(brief): relecture semaine 48). Un brouillon et sa version validée font l'objet de deux commits distincts.

## 7. Le registre Google Sheets

Le registre est la mémoire de votre veille. Il permet de trier, de filtrer, et de calculer quelques indicateurs pour le bilan. Les colonnes de gauche sont remplies par n8n, celles de droite par vous.

| Colonne | Remplie par | Contenu |
|---|---|---|
| date | n8n | Date de publication de l'élément (AAAA-MM-JJ) |
| source | n8n | Nom de la source, tel que dans la carte des sources |
| titre | n8n | Titre de l'élément |
| lien | n8n | Adresse de l'élément ; sert aussi de clé de dédoublonnage |
| categorie_ia | n8n (IA) | urgent, à lire ou hors sujet, proposé par le modèle |
| score | Vous | Note de la grille de qualification, sur 10 |
| decision | Vous | retenu ou écarté |
| commentaire | Vous | Une phrase : pourquoi cette décision, ou ce qu'il faut vérifier |

Pour le bilan, calculez au moins : le nombre d'éléments par source, la part des éléments retenus, et le taux d'accord entre la catégorie proposée par l'IA et votre décision.

## 8. Le coffre Obsidian

Le coffre est un dossier de fichiers Markdown : Obsidian n'est qu'un éditeur pour les lire et les relier. Hermes y écrit avec sa compétence Obsidian, et vous y ajoutez vos propres notes. Chaque fiche commence par un en-tête de propriétés, puis l'historique daté de ce que la veille a appris.

**coffre/Drupal Core.md (exemple)**

```
---
type: vulnerabilite # ou : technologie, modele, produit
statut: à surveiller
sources: [CISA KEV, NVD]
maj: 2026-12-07
---
# Drupal Core
Utilisé par : [[Site de l'école]]
## Historique
- 2026-11-27 : CVE-2026-136716 ajoutée au catalogue KEV, échéance 30/11.
 https://nvd.nist.gov/vuln/detail/CVE-2026-136716
## Notes personnelles
- Vérifier avec l'équipe web si /core/install.php est filtré.
```

Les liens entre doubles crochets ([[Site de l'école]]) relient les fiches. La vue graphique d'Obsidian montre alors votre sujet comme un réseau : c'est un bon support pour la soutenance.

## 9. Notion

Notion sert à montrer le résultat au destinataire. Il contient uniquement des contenus validés et publics.

- une base de données Briefs, avec les propriétés : titre, semaine, nombre d'urgents, lien vers le fichier dans GitHub ;
- une page Radar qui classe ce que vous suivez, mise à jour à la main après chaque brief ;
- une page À propos : destinataire, périmètre, sources principales, fréquence.

## 10. Configurer les connexions

C'est la partie qui prend le plus de temps. Faites-la dès l'étape 2, et notez chaque étape dans le README : c'est aussi un livrable.

| Service | Ce qu'il faut créer |
|---|---|
| Google Sheets | Un projet Google Cloud, l'API Google Sheets activée, puis un compte de service : on télécharge sa clé JSON, on colle son contenu dans le credential n8n, et on partage le Sheet avec l'adresse du compte de service. Plus simple qu'OAuth pour un n8n autohébergé. |
| Notion | Une intégration interne (notion.so/profile/integrations) qui donne un jeton ; puis, sur la page ou la base, menu ⋯ → Connexions → ajouter l'intégration. Sans ce partage, n8n ne voit rien. |
| Telegram | Paramètres du salon → Intégrations → Webhooks → nouveau webhook. n8n poste avec le nœud Telegram en mode webhook. |
| Modèle de langage | Clé OpenRouter ou Gemini, ou Ollama en local, comme en séance 2. |

Bon réflexe : chaque jeton va dans le gestionnaire de credentials de n8n ou dans ~/.hermes/.env, jamais dans un workflow exporté ni dans un fichier du dépôt. Avant chaque commit, `git diff --staged` permet de vérifier qu'aucun secret ne part.

## 11. À rendre

- le lien du dépôt GitHub privé, avec l'enseignant invité comme collaborateur ;
- le lien de lecture de l'espace Notion ;
- une capture de l'historique des exécutions n8n couvrant toute la durée du projet ;
- une copie du registre Google Sheets (export .xlsx ou lien en lecture) ;
- le bilan (bilan.md) ;
- le support de soutenance.

La soutenance dure une quinzaine de minutes : démonstration de la chaîne, présentation du bilan, puis questions de l'enseignant sur vos choix.

---

Je peux aussi en faire un fichier Word ou PDF si vous le souhaitez.




# Votre projet final en cybersécurité

J'ai croisé l'énoncé du projet avec le cours. Le cours donne un sujet type pour votre filière : **les vulnérabilités exploitées qui touchent un parc donné**. La question à laquelle votre veille doit répondre est : *« Que faut-il corriger cette semaine, et dans quel ordre ? »*

Le sujet n'est pas totalement imposé : vous le choisissez et M. Fomekong le valide à l'étape 1. Le sujet type du cours est le choix le plus sûr, et c'est celui que je prends pour la suite.

## Votre sujet

| Élément | Contenu |
|---|---|
| **Destinataire** | RSSI de l'école |
| **Décision visée** | Corriger avant l'échéance, dans l'ordre du risque |
| **Périmètre** | Drupal, TYPO3, GeoServer, Apache, nginx, PHP |
| **Mots-clés** | RCE, unauthenticated, exploited, ransomware |
| **Exclusions** | Produits absents du parc, preuves de concept non confirmées |
| **Fréquence** | Quotidienne, alerte immédiate si produit du parc |
| **Livrable** | Brief hebdomadaire le lundi + alerte si urgent |
| **Revue** | Tous les trois mois avec le RSSI |

Ces valeurs viennent de la fiche du cours. Adaptez-les à votre cas : le CC précisera le parc exact le jour du contrôle, et il vaut mieux garder les mêmes produits pour le projet.

## Sources à utiliser (minimum 10)

Le cours en cite 6 pour la cybersécurité. Il vous en faut au moins 4 autres, justifiées une par une.

**Déjà dans le cours :**
1. CISA KEV (JSON, primaire)
2. NVD (API REST 2.0, primaire)
3. CERT-FR (flux RSS, secondaire)
4. Avis des éditeurs (RSS ou API, primaire)
5. EPSS de FIRST (API, probabilité d'exploitation à 30 jours)
6. GitHub Advisory Database (API GraphQL)

**À ajouter pour votre parc** (à vérifier et à justifier dans `sources.md`) :
7. Avis de sécurité Drupal (security advisories de drupal.org)
8. Avis TYPO3 (security advisories de typo3.org)
9. Avis GeoServer (GitHub Security Advisories du dépôt GeoServer)
10. Avis PHP, Apache ou nginx (un ou plusieurs de ces projets)

Pour chaque source, notez le type (primaire, secondaire ou tertiaire), le format (RSS, API, page) et sa place sur la carte fiabilité × pertinence. Vérifiez chaque flux avant de l'intégrer : certains n'existent peut-être pas sous la forme attendue.

## La chaîne à construire

```
Sources ──► n8n (collecte, filtre, dédoublonne, classe avec l'IA)
                  │                    └──► Telegram (urgents)
                 ▼
          Google Sheets (registre) ◄── VOUS : score + décision
                 │ chaque lundi
                 ▼
          veille/semaine-AAAA-MM-JJ.json
                 │
                 ▼
          Hermes (cron + skill) ──► fiches Obsidian + brouillons/brief-AAAA-MM-JJ.md
                 │
                 ▼
          VOUS : relecture ──► valides/
                 │
                 ▼
          n8n ──► Notion (base Briefs + page Radar) ──► « brief publié »
```

## Les 3 workflows n8n

1. **Collecte (quotidien)** : reprend votre workflow du CC, avec en plus le classement par IA (urgent, à lire, hors sujet), l'écriture dans Google Sheets et l'alerte Telegram pour les urgents.
2. **Export (lundi matin)** : exporte les éléments retenus de la semaine dans `veille/semaine-AAAA-MM-JJ.json`.
3. **Publication** : surveille `valides/` (Local File Trigger), crée une page Notion, envoie le lien sur Telegram.

Côté Hermes, la tâche cron tourne **une heure après l'export**, avec `hermes cron create`.

## Votre grille de qualification

Chaque critère vaut de 0 à 2 points, sur 10. En dessous de 6, l'élément n'est pas diffusé tel quel.

| Critère | 0 | 1 | 2 |
|---|---|---|---|
| Source | Anonyme | Média ou expert reconnu | Source primaire |
| Preuve | Affirmation seule | Captures ou citations | Lien vers correctif ou données |
| Fraîcheur | Plus vieux que la fréquence de veille | Récent mais déjà connu | Nouveau depuis la dernière veille |
| Recoupement | Une seule source tertiaire | Deux sources du même type | Confirmé par une source primaire |
| Pertinence | Hors périmètre | Dans le périmètre, sans décision | Appelle une décision du destinataire |

## Structure du dépôt GitHub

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

Le dépôt doit être **privé**, avec M. Fomekong invité comme collaborateur.

## Fiches Obsidian pour la cybersécurité

Une fiche par produit ou vulnérabilité suivie, avec `type: vulnerabilite` et le statut `à surveiller`. Reliez-les par des `[[liens]]`, par exemple `Utilisé par : [[Site de l'école]]`. La vue graphique d'Obsidian servira de support à la soutenance.

Pour le Radar Notion, utilisez les quatre anneaux spécifiques à la sécurité : **corriger, surveiller, informer, écarter**.

## Planning conseillé

La durée et les jalons sont fixés par l'enseignant, mais l'évaluation porte beaucoup sur la régularité. Dans l'ordre :

1. **Cadrage** : fiche besoin validée, carte de 10 sources, dépôt créé avec un premier commit.
2. **Connexions** (la partie la plus longue, à faire tôt) : Google Sheets (compte de service), Notion (intégration), , modèle de langage.
3. **Collecte et registre** : workflow publié pour tourner chaque jour.
4. **Qualification** : score et décision dans le registre tous les un à deux jours.
5. **Brief hebdomadaire** : un brief par semaine, relu, corrigé, commité en deux fois (brouillon puis version validée).
6. **Bilan et soutenance** : bilan d'une à deux pages et démonstration en direct.

## Pièges à éviter

- **Aucun secret dans le dépôt** : clés API, jetons, fichiers de compte de service. Utilisez `.env` listé dans `.gitignore` et vérifiez avec `git diff --staged` avant chaque commit.
- **Cloud gratuit = contenus publics seulement.** Les notes privées d'Obsidian ne vont jamais au modèle cloud.
- **Donnez à Hermes seulement la lecture et l'écriture de fichiers** pour la tâche du brief, à cause du risque d'injection de consigne.
- **Ne publiez rien sans relecture** : seul le déplacement vers `valides/` déclenche la publication.
- **Relisez avec la liste de contrôle** : liens présents, identifiants CVE exacts, dates justes, rien d'inventé, tri conforme à la fiche besoin.
- **Un seul coup d'œil au dédoublonnage** : sur `lien` ou `cveID`, avec `Clear Deduplication History` pendant vos tests.
- **Commitez régulièrement**, sur toute la durée : un historique concentré la veille du rendu est pénalisé.

## Le bilan (1 à 2 pages)

Calculez au minimum :
- le nombre d'éléments par source ;
- la part des éléments retenus ;
- le taux d'accord entre la catégorie de l'IA et votre décision.

Ajoutez les sources utiles ou inutiles, les erreurs de l'IA repérées et ce que vous changeriez.