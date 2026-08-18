# Contribuer

Les contributions sont bienvenues. Lisez d'abord
[`CONTRIBUTING.md`](https://github.com/Sjrazaviebra/le-cabinet/blob/main/CONTRIBUTING.md) —
et retenez surtout ceci : **le contrôle s'applique aussi aux contributions.**

## Signaler une erreur

C'est la contribution la plus utile, et la plus simple.

[Ouvrir une issue](https://github.com/Sjrazaviebra/le-cabinet/issues) en indiquant :

- **où** (le fichier, ou le rôle et la question posée) ;
- **ce qui est faux** ;
- **la source officielle** qui le montre, si vous l'avez.

★ Une erreur signalée sans source reste utile — elle sera vérifiée. Une erreur signalée **avec**
sa source peut être corrigée le jour même.

## Corriger ou ajouter une valeur

1. La valeur va dans le `data/parametres.json` **du rôle concerné**, avec sa `source` et sa
   `date_verifiee`.
2. La source doit appartenir aux **domaines officiels admis**. Un article de presse, un blog de
   cabinet ou un comparateur ne suffisent pas, même s'ils sont justes.
3. Si vous citez la valeur dans une fiche, elle doit exister dans le JSON — sinon le contrôle
   refuse la publication.
4. Lancez le contrôle avant d'ouvrir la pull request :

```bash
python scripts/verifier-parametres.py
```

## ⚠️ Un résumé de moteur de recherche n'est pas une vérification

Le piège rencontré plusieurs fois pendant la rédaction : une page officielle affirme un délai ou
un plafond, mais **l'article de loi qu'elle cite elle-même** dit autre chose. Une administration
peut simplifier, arrondir, ou ne pas avoir mis à jour sa page.

Quand un chiffre compte, **remontez au texte**, pas à la page qui le résume. Quand les deux se
contredisent, le dépôt le note plutôt que de choisir en silence.

## Écrire une fiche

- **Zéro chiffre de mémoire.** Aucune exception.
- **La langue de l'utilisateur, les termes en français.** Le mot qu'il faudra dire au guichet doit
  rester lisible, avec sa traduction entre parenthèses.
- **Dire où ça s'arrête.** Une fiche qui ne dit jamais « là, il faut un professionnel » est une
  fiche qui ment par omission.
- **Ajouter un fichier ne suffit pas** : il doit être routé depuis le `SKILL.md` de son rôle,
  sinon le contrôle le refuse — à raison, puisque personne ne l'atteindrait.
