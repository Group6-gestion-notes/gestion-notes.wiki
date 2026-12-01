# Critique de l’automatisation IA

[Accueil](Home)

## Choix et périmètre

Nous avons retenu les **notes de version assistées par IA**. L’outil local `outils/notes_version_ia.mjs` prépare un fichier Markdown à partir des titres et empreintes des commits d’une plage choisie par un membre de l’équipe. Il ne publie pas de release, ne modifie pas le code et ne remplace pas les tests ou la revue humaine.

L’objectif est de réduire le travail de rédaction et de classement des changements. Ce gain est une hypothèse à mesurer, pas un résultat acquis.

## Limite du fournisseur prévu

L’issue de départ mentionne GitHub Models. Ce service a été retiré le 30 juillet 2026, selon l’[annonce officielle de GitHub](https://github.blog/changelog/2026-07-01-github-models-is-being-fully-retired-on-july-30-2026/). L’outil accepte donc une API compatible configurable. Si GitHub Models est imposé pour la notation, ce remplacement doit être accepté par l’enseignant ; nous ne présentons pas cette solution comme une intégration GitHub Models fonctionnelle.

## Apports attendus

- Obtenir une première rédaction en français et regrouper les changements.
- Conserver les empreintes des commits pour faciliter la vérification.
- Préparer un brouillon sans publier automatiquement une affirmation erronée.

## Limites et risques

Les titres des commits ne suffisent pas toujours à comprendre le comportement final. Un titre peut être vague, trompeur ou décrire un changement annulé ensuite. Le modèle peut inventer un avantage, oublier un changement incompatible ou ranger une correction dans la mauvaise catégorie. La plage Git doit donc être vérifiée et les PR consultées pendant la relecture.

Les titres peuvent contenir une instruction malveillante. Le prompt les traite comme des données non fiables, mais cela ne garantit pas l’absence d’injection. La sortie reste un texte non fiable à relire ; elle n’est jamais exécutée.

Les titres sont envoyés à un fournisseur externe. Un membre doit vérifier leur contenu, les conditions de conservation des données et les coûts avant l’appel. La clé reste dans l’environnement du terminal. L’outil ne transmet ni fichiers source ni diff et n’affiche pas le corps des erreurs d’API.

La disponibilité, le quota et le comportement du modèle peuvent changer. Un délai maximal, une limite de taille et un refus des réponses incomplètes réduisent les incidents. Une erreur bloque la génération ; une rédaction manuelle reste possible.

## Validation humaine

Un membre compare chaque affirmation aux commits et aux PR. Il corrige les catégories, ajoute les omissions, retire les inventions et vérifie les liens. Les tests du projet restent une étape distincte. Une autre personne relit les notes avant publication de la release.

## Évaluation à réaliser

Aucun appel réel à un fournisseur n’a été effectué pendant la préparation. Nous ne revendiquons ni taux de fiabilité ni temps gagné mesuré.

Pour évaluer l’outil, choisir une plage contenant une fonctionnalité, une correction, une modification documentaire et un commit ambigu. Rédiger une référence humaine, puis conserver le brouillon IA et la version corrigée. Relever les faits exacts, omissions et inventions, ainsi que le temps total de rédaction et de relecture, le modèle, la date et le coût si disponible. Tester aussi un titre contenant une instruction hostile et vérifier son rejet pendant la revue.

| Mesure | Résultat |
| --- | --- |
| Plage et modèle utilisés | À renseigner après un appel autorisé |
| Affirmations exactes / total | Non mesuré |
| Omissions et inventions | Non mesurées |
| Temps manuel / temps avec IA et relecture | Non mesuré |
| Coût et latence | Non mesurés |
| Décision de l’équipe | À prendre après la démonstration |

## Bilan provisoire

L’IA peut aider à préparer un brouillon. La qualité dépend du journal Git et de la relecture. Nous conservons une publication manuelle et n’attribuons pas au modèle un rôle de validation technique. Le bonus reste à confirmer avec l’enseignant compte tenu du retrait de GitHub Models et de la démonstration réelle encore à réaliser.
