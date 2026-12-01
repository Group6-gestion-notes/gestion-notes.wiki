# Accueil

Bienvenue dans le wiki de **gestion-notes**, le projet d’équipe du TP final Git et GitHub (Bachelor 3, KEYCE).

L’application Python lit les notes d’une promotion dans un fichier CSV, calcule les moyennes et les mentions, puis affiche le classement. Elle permet aussi d’exporter le résultat en CSV.

## Pages du wiki

- [Installation](Installation) : préparer l’environnement, lancer l’application et les vérifications.
- [Conventions de l’équipe](Conventions-de-l-equipe) : branches, commits et revue des pull requests.
- [Journal des incidents](Journal-des-incidents) : problèmes constatés, actions et validation.

## Ressources

- [Dépôt du projet](https://github.com/Group6-gestion-notes/gestion-notes)
- [Issues](https://github.com/Group6-gestion-notes/gestion-notes/issues)
- [Pull requests](https://github.com/Group6-gestion-notes/gestion-notes/pulls)
- [Releases](https://github.com/Group6-gestion-notes/gestion-notes/releases)

## Modifier le wiki (Pour l'équipe)

Le wiki possède son propre dépôt Git. Ses commits sont séparés de ceux du code de l’application.

```bash
git clone https://github.com/Group6-gestion-notes/gestion-notes.wiki.git
cd gestion-notes.wiki
git pull --ff-only
# Modifier les pages Markdown, puis vérifier le diff.
git diff --check
git diff
git add Home.md Installation.md Conventions-de-l-equipe.md Journal-des-incidents.md
git commit -m "docs(wiki): mettre à jour la documentation"
git push
```

Avant le premier clonage, le wiki doit être activé et une première page doit être enregistrée dans l’onglet Wiki de GitHub. Ne pas y publier de données personnelles d’étudiants ni de secrets.
