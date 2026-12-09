# Bilan — Veille sur les vulnérabilités exploitées (Parc web)

Ce bilan présente les résultats observés, l'analyse critique des sources et du classement par IA, ainsi que les axes d'amélioration identifiés pour le dispositif de veille destiné au RSSI de l'école (périmètre : **Drupal, TYPO3, GeoServer, Apache, nginx, PHP**).

## Chiffres

- **Éléments collectés par source :**
  - Sources officielles / advisories (Drupal, TYPO3, GeoServer, Apache, nginx, PHP) : `[X]` éléments
  - Flux RSS / bases de vulnérabilités exploitées (ex. CISA KEV / flux de veille) : `[Y]` éléments
  - Autres sources configurées dans `sources.md` : `[Z]` éléments
  - **Total d'éléments collectés :** `[Total]` éléments (dont `1` élément de test dans `veille/semaine-2026-12-09.json` lors de la validation de la chaîne locale)
- **Part des éléments retenus :** `[N]` éléments retenus sur `[Total]` collectés (`[XX] %`), après application de la grille de qualification sur 10 (seuil `>= 6/10`) et vérification de l'impact réel sur le parc web de l'établissement.
- **Taux d'accord IA / décision :** `[A]` cas concordants sur `[M]` éléments évalués (`[YY] %`) entre la catégorie proposée par le modèle (`openai/gpt-4o-mini` via OpenRouter) et la qualification finale retenue après relecture humaine.
- **Briefs produits et publiés :**
  - Brouillons générés : `[K]` (`brouillons/brief-2026-12-09.md` créé et testé)
  - Briefs validés et déplacés vers `valides/` : `[V]` (`valides/brief-2026-12-09.md`)
  - Publication automatique (Notion *Briefs* / *Radar* et alerte Telegram) : test du canal Telegram effectué (`test alerte veille vulnerabilite`) ; liaison complète vers Notion et registre Google Sheets à finaliser / confirmer en production.

## Sources utiles / inutiles

- **Sources utiles :**
  - Les advisories et pages officielles des composants suivis (Drupal, TYPO3, GeoServer, Apache, nginx, PHP) ainsi que les flux ciblant les vulnérabilités activement exploitées sont les plus pertinents : ils fournissent des informations précises, datées et directement exploitables pour évaluer l'exposition du parc web et préparer une action corrective pour le RSSI.
  - La fiche de suivi locale (`coffre/Drupal Core.md`) permet de rattacher rapidement un élément à l'historique du composant concerné sans exposer de notes personnelles externes.
- **Sources peu utiles ou bruitées :**
  - Les flux trop larges ou non filtrés par technologie génèrent du bruit (alertes hors périmètre des composants web suivis, doublons entre flux ou annonces sans preuve d'exploitation active).
  - Les entrées incomplètes (absence de source claire, de version concernée ou de contexte d'exploitation) ralentissent la qualification et nécessitent un tri supplémentaire.

## Erreurs de l'IA repérées

- **Sur-priorisation ou classement trop large :** le modèle peut classer comme prioritaire ou pertinent un élément générique ou faiblement lié au périmètre exact (`Drupal, TYPO3, GeoServer, Apache, nginx, PHP`) lorsque le libellé de l'article est ambigu.
- **Sous-estimation ou manque de nuance contextuelle :** une vulnérabilité ou une mise à jour peut être jugée secondaire par l'IA alors qu'elle touche une brique exposée ou critique pour l'école, ou inversement être mise en avant sans qu'une exploitation réelle ne soit établie.
- **Risque d'approximation factuelle :** sans cadrage strict, un résumé généré automatiquement peut extrapoler ou lisser certains détails techniques. D'où l'obligation de n'utiliser que des faits explicites et sourcés, et de conserver une **relecture humaine systématique avant tout déplacement dans `valides/`**.

## Ce que je changerais

- **Fiabiliser la chaîne de bout en bout (n8n, Google Sheets, Notion, Telegram) :**
  - Finaliser et vérifier l'écriture automatique dans le registre Google Sheets ainsi que la création/mise à jour des entrées dans les bases **Briefs** et **Radar** de Notion à partir des fichiers placés dans `valides/`.
  - S'assurer que le déclenchement sur `valides/` et la notification Telegram fonctionnent de manière reproductible lors d'un cycle complet.
- **Affiner le filtrage et la classification :**
  - Renforcer le filtrage en amont (mots-clés, produits cibles, dédoublonnage) pour réduire le volume envoyé au LLM et limiter le bruit.
  - Préciser le prompt de classification (`openai/gpt-4o-mini`) et les critères de notation sur 10 afin d'augmenter le taux d'accord avec la décision humaine.
- **Renforcer la discipline de dépôt et de sécurité :**
  - Maintenir des commits réguliers tout au long de l'avancement du projet et vérifier systématiquement `git status` et `.gitignore` pour garantir qu'aucun fichier `.env`, credential ou note privée n'entre dans le dépôt.
