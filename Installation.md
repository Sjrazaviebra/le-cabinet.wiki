# Installation

## Dans Claude Code

Deux étapes : on ajoute le catalogue, puis on installe un domaine.

```
/plugin marketplace add Sjrazaviebra/le-cabinet
```

```
/plugin install juridique@le-cabinet
```

```
/plugin install comptabilite@le-cabinet
```

## ⚠️ On installe un DOMAINE, pas un rôle

C'est le point qui surprend le plus. Les deux plugins sont des **domaines** :

- `juridique` apporte **cinq** rôles : juriste, travail, logement, famille, immigration ;
- `comptabilite` apporte **quatre** rôles : comptable, impôts, financement, patrimoine.

Vous ne pouvez pas installer `travail` seul — il arrive avec son domaine.

## ⚠️ Une fois installés, les rôles sont préfixés

Installés en tant que plugins, les skills sont **namespacés** par leur domaine :

```
/juridique:travail        et non  /travail
/comptabilite:impots      et non  /impots
```

Si vous copiez les fichiers à la main dans `~/.claude/skills/`, ils s'appellent sans préfixe.
Les deux fonctionnent ; ce n'est pas le même chemin d'installation.

## Mettre à jour

```
/plugin marketplace update le-cabinet
```

★ **Ça compte plus ici qu'ailleurs.** Le dépôt refuse d'affirmer une valeur périmée, mais il ne
peut refuser que ce qu'il connaît : c'est votre copie locale qui répond. Une copie ancienne
connaît d'anciennes dates de vérification.

## Avec un autre agent que Claude

Le contenu est portable — les fiches sont du markdown et les valeurs du JSON, rien n'est
spécifique à Claude Code. Le mode d'emploi et la table de routage des neuf rôles sont dans
[`AGENTS.md`](https://github.com/Sjrazaviebra/le-cabinet/blob/main/AGENTS.md).

## Vérifier que ça marche

Demandez quelque chose de daté, par exemple un plafond ou un taux. Une bonne réponse **cite sa
source et sa date de vérification**, ou vous dit qu'elle ne peut pas la garantir et vous renvoie
à la source officielle. Une réponse qui affirme un chiffre nu, sans source, n'est pas le
comportement attendu — [ouvrez une issue](https://github.com/Sjrazaviebra/le-cabinet/issues).
