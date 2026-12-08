# SafetyUp

Création d'une appli pour la QHSSE (Qualité, Hygiène, Santé, Sécurité, Environnement) — SOBRAGUI.

## Objectif
Digitaliser les processus QHSSE : déclaration d'incidents et de presque-accidents, inspections,
suivi des actions correctives, indicateurs (TF, TG…).

> Périmètre fonctionnel et stack technique : **à définir** (voir `docs/`).

## Organisation du dépôt
```
docs/        spécifications, décisions, guides
```
La structure du code sera ajoutée une fois la stack validée.

## Règles de travail
1. `main` = version stable. **Aucun commit direct** : tout passe par une Pull Request.
2. Une branche par sujet : `feature/…`, `fix/…`, `docs/…`, `chore/…`, `hotfix/…`.
3. Chaque PR est liée à une issue (`Closes #N`) et validée par Lamine avant merge.
4. Messages de commit clairs : « Ajout… », « Correction… », « Mise à jour… ».
5. **Aucun secret** (mot de passe, chaîne de connexion, clé API) dans le dépôt : utiliser `.env` (ignoré par Git).
