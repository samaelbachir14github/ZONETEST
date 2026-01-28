# Template site - tableaux de bord par service

Contenu
- index.html : Statistiques générales (dashboard)
- role-template.html : Template réutilisable pour chaque service (remplacer {{SERVICE_CODE}} et {{SERVICE_NAME}})
- director.html : Exemple de page pour le Directeur (basé sur le template)
- assets/styles.css : Styles personnalisés
- assets/app.js : Logique JS (fetch, rendre graphiques & tableaux)

Prérequis
- Serveur static (nginx, Apache, ou `live-server` / `http-server` en dev)
- Endpoints API attendus (à adapter) :
  - `GET /api/stats/overview` -> { daily: ..., weekly: ..., monthly: ..., yearly: ... }
  - `GET /api/stats/service/{SERVICE_CODE}` -> { series: [...], totals: {...} }
  - `GET /api/work_entries?service={SERVICE_CODE}&limit=50` -> liste d'entrées récentes
Remplacez ou adaptez ces URLs dans `assets/app.js`.

Personnalisation
- Dupliquez `role-template.html`, renommez (ex: `bibliotheque.html`) et remplacez `{{SERVICE_CODE}}` et `{{SERVICE_NAME}}`.
- Ajoutez authentification si nécessaire (JWT/session) avant l'accès aux endpoints.

Déploiement rapide (ex.)
- Installer `http-server` : `npm i -g http-server`
- Lancer : `http-server . -p 8080`
- Ouvrir `http://localhost:8080/index.html`

Pour intégration côté serveur (ex: Node/Express), servez ces fichiers statiques et fournissez les endpoints REST pour renvoyer les données depuis la base PostgreSQL/ autre.
