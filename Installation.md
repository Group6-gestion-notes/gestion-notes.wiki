# Installation

[Accueil](Home)

## Prérequis

- Git et un accès au dépôt.
- Python 3.10 ou plus récent, avec `pip` et le module `venv`.

## Cloner le projet

```bash
git clone https://github.com/Group6-gestion-notes/gestion-notes.git
cd gestion-notes
git config core.hooksPath .githooks
python -m venv .venv
```

Activer l’environnement selon le terminal utilisé :

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# Windows Git Bash
source .venv/Scripts/activate
# Linux ou macOS
source .venv/bin/activate
```

Installer le projet et ses outils de développement dans l’environnement activé :

```bash
python -m pip install -e ".[dev]"
```

## Utilisation

Depuis la racine du projet :

```bash
python -m gestion_notes donnees/exemple.csv
python -m gestion_notes donnees/exemple.csv --export classement.csv
python -m gestion_notes --help
```

Le CSV doit être encodé en UTF-8, avec un étudiant par ligne, un séparateur point-virgule, puis les notes sur 20 :

```text
# nom;notes sur 20
Abena;12;14;13
Carine;16;17;18
```

Les lignes vides et les commentaires commençant par `#` sont ignorés. Les décimales peuvent utiliser une virgule ou un point. Un étudiant sans note est signalé et exclu du classement.

## Vérifications

```bash
python -m pytest
python -m ruff check .
```

Si Python indique `No module named pytest`, vérifier que l’environnement virtuel est activé et relancer l’installation avec `.[dev]`. Consigner les blocages persistants dans le [journal des incidents](Journal-des-incidents).
