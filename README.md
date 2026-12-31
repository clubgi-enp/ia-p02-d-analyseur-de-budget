# Analyseur de budget étudiant

On peut noter toutes ses dépenses dans un carnet et ne pas comprendre, en fin de mois, où l'argent est passé. Pour un étudiant dont le budget doit tenir jusqu'à la prochaine échéance, c'est un vrai souci.

Nous construisons un outil qui part de ce relevé de dépenses. Il corrige les erreurs de saisie et les doublons, calcule ce que coûte chaque catégorie, puis le montre en deux graphiques. Il répond enfin à la question qui compte : à ce rythme, est-ce que je finis ma période sans manquer d'argent ?

Ce projet est mené par le groupe D de la section IA & Data du [Club Génie Informatique](https://github.com/clubgi-enp), à l'ENP Campus Lomé. Les groupes [A](https://github.com/clubgi-enp/ia-p02-a-analyseur-de-budget), [B](https://github.com/clubgi-enp/ia-p02-b-analyseur-de-budget) et [C](https://github.com/clubgi-enp/ia-p02-c-analyseur-de-budget) travaillent sur le même sujet, chacun à sa manière. Nous avons commencé le 19 décembre 2026 et nous présentons le projet au jury le samedi 9 janvier 2027.

## Comment nous travaillons

Le travail peut se faire dans Excel ou Google Sheets, puis en Python avec pandas et Matplotlib pour ceux qui sont plus à l'aise. Toutes les dépenses utilisées ici sont inventées. Un budget réel est une donnée personnelle : il reste sur l'ordinateur de son propriétaire et n'est jamais déposé dans ce dépôt.

Devant le jury, nous chargerons un fichier de dépenses volontairement mal rempli, et nous le suivrons jusqu'à la réponse finale.

## Mise en ligne

La version sur tableur s'ouvre directement depuis le dossier `livrables`. La version Python peut devenir une petite application avec Streamlit, publiée depuis le compte du club pour que son adresse ne change pas d'une équipe à l'autre. Les étapes sont dans le [guide de mise en ligne](https://github.com/clubgi-enp/.github/blob/main/guides/mise-en-ligne.md).

## L'équipe

| Partie du projet | Membre | Pour le | Fichiers |
|:--|:--|:--|:--|
| Fichier de dépenses inventé | | | |
| Nettoyage et calculs | | | |
| Graphiques et conclusion | | | |
| Rapport d'analyse et présentation | | | |

Chacun signe avec son prénom ou un pseudo. Les membres qui débutent confient leur travail au chef de projet ou au tuteur, qui le dépose à leur nom.

## Dans ce dépôt

- `recherche` : ce que nous avons lu et compris
- `travail` : ce que nous fabriquons
- `livrables` : ce que nous présentons au jury
- [`context.md`](context.md) : nos décisions et la suite, pour ceux qui reprendront le projet

## Récupérer le projet

```bash
git clone https://github.com/clubgi-enp/ia-p02-d-analyseur-de-budget.git
```

Pour déposer un travail, avec ou sans Git, tout est dans le [guide des membres](https://github.com/clubgi-enp/.github/blob/main/guides/membres.md).
