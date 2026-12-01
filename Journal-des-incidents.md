# Journal des incidents

[Accueil](Home)

Ce journal conserve les faits observés, leur impact et les actions vérifiées. Une correction n’est indiquée comme résolue qu’après validation. Les incidents ci-dessous concernent l’environnement de préparation ; ils ne décrivent pas une panne en production.

## INC-001 — Outil de test absent de l’environnement local

- **Date de constat :** 1er décembre 2026.
- **Statut :** à vérifier dans l’environnement de chaque membre.
- **Symptôme :** l’exécution de `python -m pytest` dans l’environnement virtuel local a renvoyé `No module named pytest` lors des travaux sur le classement et le tri de la CLI.
- **Impact :** la suite pytest n’a pas pu être exécutée dans cet environnement. Des vérifications directes ont été réalisées pour ces travaux, sans remplacer une exécution complète de la suite.
- **Action proposée :** activer l’environnement virtuel puis exécuter `python -m pip install -e ".[dev]"`.
- **Validation attendue :** exécuter `python -m pytest` et `python -m ruff check .`, puis joindre le résultat ou un lien vers la CI.
- **Résolution :** non confirmée lors de la rédaction.

## Ajouter un incident

Copier ce modèle et compléter uniquement les informations vérifiées :

```text
## INC-XXX — Titre

- Date du constat :
- Statut : ouvert / en cours / résolu
- Environnement ou version :
- Responsable :
- Issue ou pull request :
- Symptôme et étapes de reproduction :
- Impact :
- Cause confirmée ou hypothèse à vérifier :
- Actions réalisées :
- Validation et preuves :
- Date de résolution :
- Prévention :
```

Retirer les secrets et les données personnelles des journaux avant de les partager. Lier les issues, pull requests et résultats de CI pour conserver une trace vérifiable.
