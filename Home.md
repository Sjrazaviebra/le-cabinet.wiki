# le-cabinet

**Neuf rôles pour agents IA — droit, fiscalité, financement et patrimoine français.**
Pour l'entreprise *et* pour la vie privée. Gratuit, licence MIT.

> ⚠️ **Ce wiki ne contient aucun chiffre, et c'est délibéré.**
> Le dépôt tient sa promesse par un script qui vérifie chaque valeur — et ce script
> ne contrôle **que les fichiers du dépôt**, pas les pages de ce wiki. Un taux écrit ici
> serait un chiffre sans filet, exactement ce que le projet existe pour empêcher.
> Les chiffres vivent dans les fiches, sourcés et datés. Ce wiki explique, oriente et renvoie.

---

## Par où commencer

| | |
|---|---|
| **Vous voulez l'essayer** | → [[Installation]] |
| **Vous cherchez le bon rôle** | → [[Les neuf rôles]] |
| **Vous vous demandez si c'est fiable** | → [[La règle des chiffres]] |
| **Vous voulez corriger quelque chose** | → [[Contribuer]] |
| **Vous voulez savoir ce que ça ne fait pas** | → [[Limites]] |
| **You don't read French** | → [[English]] |

---

## L'idée en une phrase

Le droit et la fiscalité français changent chaque année, parfois en cours d'année. Un outil qui
récite le taux de l'an dernier avec assurance est **plus dangereux que pas d'outil du tout** :
il produit une erreur confiante, que personne n'a de raison d'aller revérifier, et sur laquelle
des décisions se construisent.

D'où la règle unique du dépôt : **aucun chiffre n'est écrit de mémoire.** Chaque valeur porte sa
source officielle et sa date de vérification, un script refuse celles qui n'en ont pas, et il
tourne en intégration continue à chaque publication.

## ★ Un rôle n'est pas un sujet

C'est la chose la moins évidente du projet, et celle qui décide de tout le reste.

Un rôle, c'est une **méthode d'entrée**, une **posture** et sa **ligne d'arrêt**. Deux sujets
proches peuvent appartenir au même rôle ; deux sujets voisins peuvent exiger des rôles séparés
parce qu'on n'y entre pas de la même façon.

- `/travail` ne commence pas par le code du travail : il commence par **la convention collective**.
- `/immigration` ne commence pas par votre situation : il cherche d'abord **un délai déjà en train de courir**.
- `/famille` ne commence pas par le divorce : il demande d'abord **s'il y a des violences**.
- `/patrimoine` ne commence pas par le placement : il vérifie d'abord **qu'il n'y a pas une arnaque en cours**.
- `/logement` ne commence pas par votre bail : il rappelle que **la loi prime sur le contrat**.

Le critère qui décide qu'un sujet mérite son propre rôle est écrit et appliqué :
[`docs/taxonomie.md`](https://github.com/Sjrazaviebra/le-cabinet/blob/main/docs/taxonomie.md)
et [`docs/taxonomie-comptabilite.md`](https://github.com/Sjrazaviebra/le-cabinet/blob/main/docs/taxonomie-comptabilite.md).

## Le dépôt documente ses propres erreurs

Une relecture adverse a trouvé trois affirmations fausses publiées comme vérifiées, dont une qui
énonçait à l'envers l'effet suspensif d'un recours — la plus dangereuse des trois, puisqu'elle
pouvait dissuader quelqu'un d'exercer le recours qui le protégeait. Les trois sont corrigées, les
notes JSON en gardent la trace, et le script de vérification est né de cet épisode.

**Une promesse d'exactitude qui cache ses erreurs n'est pas une promesse.**
