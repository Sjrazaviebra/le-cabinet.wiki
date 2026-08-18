# La règle des chiffres

C'est la seule chose qui distingue ce dépôt d'un ensemble de fiches bien écrites.

## La règle

1. **`data/parametres.json` fait foi.** Chaque valeur porte sa `source` (une URL officielle) et sa
   `date_verifiee`. Si une fiche en prose contredit le JSON, **c'est le JSON qui gagne**.
2. **Une fiche ne peut citer une valeur que si cette valeur existe aussi dans le JSON de son
   rôle**, sourcée et datée. Un nombre qui n'existe qu'en prose est un nombre que personne ne
   pourra dater plus tard.
3. **Le rôle refuse d'affirmer une valeur périmée.** Passé le délai de péremption, il le dit et
   renvoie à la source au lieu de deviner.
4. **Et la promesse est vérifiable, pas déclarative.**

## Le script

```bash
python scripts/verifier-parametres.py
```

Il échoue — et fait échouer la publication — si :

- une valeur se dit vérifiée **sans source ou sans date** ;
- une source sort de la **liste des domaines officiels admis** ;
- un **nombre cité dans une fiche `.md` n'existe dans aucun JSON** ;
- un **fichier n'est routé par aucun `SKILL.md`** — il existerait sans que rien n'y mène ;
- une **image référencée est absente** ;
- un **rôle n'est pas déclaré** dans les manifestes d'installation.

★ Les trois derniers contrôles ont tous la même forme : **quelque chose existe, mais rien n'y
mène.** C'est le mode de panne le plus silencieux d'un dépôt — rien n'est cassé, simplement
inatteignable. Chacun a été ajouté après en avoir trouvé un cas réel.

**Il tourne en intégration continue à chaque publication**, pas seulement en local.

## Ce que la règle ne couvre pas

⚠️ **Les pages de ce wiki.** Le script ne lit que les fichiers du dépôt. C'est précisément
pourquoi ce wiki ne contient aucun chiffre : il serait hors filet.

⚠️ **La justesse de l'interprétation.** Le script garantit qu'un chiffre est sourcé et daté — pas
qu'il a été *compris*. Une valeur exacte peut être appliquée au mauvais cas. C'est le rôle des
fiches, et c'est faillible.

⚠️ **Les valeurs laissées ouvertes.** Un certain nombre de valeurs sont marquées à vérifier
plutôt que devinées. Elles sont visibles, assumées, et comptées dans
[`docs/avancement.md`](https://github.com/Sjrazaviebra/le-cabinet/blob/main/docs/avancement.md).
Un chiffre absent vaut mieux qu'un chiffre inventé.

## Pourquoi ce niveau de zèle

Parce que l'erreur d'un outil de ce type n'est pas visible. Un chiffre faux mais plausible ne
déclenche aucune alerte : il est recopié, cité, et sert de base à une décision. Le coût n'apparaît
que bien plus tard, chez quelqu'un qui n'avait aucune raison de douter.
