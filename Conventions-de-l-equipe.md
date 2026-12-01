# Conventions de l’équipe

[Accueil](Home)

Ces règles reprennent le [guide de contribution du projet](https://github.com/Group6-gestion-notes/gestion-notes/blob/develop/CONTRIBUTING.md). En cas d’évolution, mettre à jour le guide et cette page ensemble.

## Préparer son clone

Configurer son nom et son adresse Git avec l’identité utilisée sur GitHub, puis activer les hooks partagés :

```bash
git config user.name "Prénom Nom"
git config user.email "adresse-associée-à-GitHub"
git config core.hooksPath .githooks
```

## Branches GitFlow

| Branche | Utilisation |
| --- | --- |
| `main` | Versions publiées, branche protégée |
| `develop` | Intégration, branche protégée |
| `feature/<numéro>-<sujet>` | Fonctionnalité depuis `develop` |
| `fix/<numéro>-<sujet>` | Correction depuis `develop` |
| `release/<version>` | Préparation d’une version depuis `develop` |
| `hotfix/<version>` | Correction de production depuis `main` |

Créer une branche par issue à partir d’une base à jour. Aucun push direct sur `main` ou `develop`, ni de push forcé sur une branche partagée. Les branches ci-dessus concernent le dépôt de l’application ; le wiki est mis à jour dans son dépôt séparé.

## Commits

Utiliser Conventional Commits : `type(portée): description`.

Types employés : `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.

```text
feat(notes): calculer la moyenne pondérée
fix(classement): classer les ex aequo
docs(wiki): documenter l’installation
```

Un commit correspond à une modification logique. Vérifier les fichiers ajoutés avec `git diff --cached` avant de committer.

## Pull requests

1. Nettoyer les commits avant la revue, avec un rebase interactif sur `develop` si nécessaire et si cela respecte les règles des branches partagées.
2. Ouvrir une pull request vers `develop` et inclure `Closes #<numéro>` dans sa description.
3. Décrire le résultat et les vérifications ; signaler l’utilisation d’IA pour écrire du code.
4. Faire relire par un autre membre, qui laisse de vrais commentaires.
5. Attendre une CI verte avant la fusion.

## Fichiers et sécurité

- Aucun secret dans Git : clé, mot de passe ou fichier `.env`.
- Aucun fichier généré ou volumineux de plus de 5 Mo.
- Ne pas contourner les hooks avec `--no-verify`.
- Ne pas publier de données personnelles d’étudiants dans le wiki ou les preuves de test.
