# Guide — Livrer sans tout risquer, et éprouver la panne

Les leçons du niveau 9 rendent un système solide en marche. Mais les pannes
viennent souvent d'un **changement**. Ce guide traite ce qui entoure les
leçons : comment livrer par petites parts, comment provoquer une panne
exprès, et ce que le théorème CAP dit vraiment. Il n'a pas d'exercices. Le
code Go a été exécuté.

## L'essentiel en deux minutes

**Le problème, en une phrase.** Une nouvelle version est servie à tout le
monde en une fois, et l'on apprend son défaut par les clients.

**L'image.** Un restaurant qui change une recette. Il ne la sert pas à toute
la salle le samedi soir : une table d'abord, un mardi, et l'ancienne sauce
reste prête en cuisine.

**Les règles à retenir.**

1. **Déployer n'est pas ouvrir.** Le code peut être en production et éteint.
2. On ouvre à **une part**, on **compare**, on continue ou on revient.
3. Le **retour arrière** est préparé et essayé avant le départ.
4. La base ne revient pas en arrière aussi facilement que le code : elle
   dicte l'ordre des étapes.
5. Une panne qu'on n'a jamais provoquée est une panne qu'on n'a pas vérifiée.

---

## 1. Quatre façons de remplacer une version

| | Comment | Retour arrière | Prix |
|---|---|---|---|
| **arrêt et remplacement** | on éteint, on rallume | redéployer | une coupure |
| **progressif** (*rolling*) | une instance après l'autre | redéployer, une à une | deux versions ensemble |
| **bleu-vert** | deux installations ; on bascule l'aiguillage | rebasculer : immédiat | le double de machines pendant ce temps |
| **canari** | une petite part du trafic d'abord | ramener la part à zéro | savoir **comparer** |

**Ce que les trois dernières ont en commun.** Pendant un moment, **deux
versions du code parlent à la même base**. Le schéma doit donc convenir aux
deux : c'est la leçon 11.3, et c'est la vraie difficulté.

### Le canari, précisément

Google le définit comme « a partial and time-limited deployment of a change in
a service and its evaluation ». Trois mots comptent :

- **partiel** : assez pour voir, pas assez pour faire mal ;
- **limité dans le temps** : il se termine par oui ou par non ;
- **évaluation** : sans comparaison, ce n'est qu'un déploiement lent.

**Comparer à quoi ?** Au reste du service, **au même moment**. Comparer avec
hier mélange le changement et la différence entre un lundi et un dimanche.

**Combien de trafic ?** Assez pour que le défaut se voie. Avec 1 % de 100
demandes par minute, le canari en reçoit **une** par minute. Un défaut qui
touche une demande sur cent demandera en moyenne 100 minutes pour se montrer
**une** fois. Un petit service a besoin d'une part plus grande, ou de plus de
temps.

**Ce qu'on décide avant de commencer.**

```text
Part       5 % pendant 30 minutes, puis 25 %, puis 100 %
Comparer   taux d'erreur, p99, ventes terminées par visite
Revenir si erreurs > 2 × le reste, ou p99 > +30 %
Qui        la personne de garde, sans demander la permission
```

La troisième mesure, celle du **métier**, attrape ce que les deux autres
manquent : un bouton « payer » invisible ne produit aucune erreur.

## 2. Séparer déployer et ouvrir : le drapeau

**Ce que c'est.** Une condition dans le code, dont la valeur change **sans
déployer**. On livre le nouveau paiement éteint, un mardi ; on l'ouvre à 1 %,
un mercredi.

```go
// Package flag opens a change to a growing share of the users.
package flag

import "hash/fnv"

// Rollout is one change being opened little by little.
type Rollout struct {
    Name    string
    Percent uint32 // 0 to 100
    Off     bool   // the switch to pull when something goes wrong
}

// On says whether user gets the change. The same user always gets the
// same answer, and keeps the change while Percent grows.
func (r Rollout) On(user string) bool {
    if r.Off {
        return false
    }
    h := fnv.New32a()
    h.Write([]byte(r.Name + "/" + user))
    return h.Sum32()%100 < r.Percent
}
```

**Deux détails importants.**

- **Le tirage n'est pas au hasard à chaque fois.** Il est calculé à partir de
  l'utilisateur. Sinon, la même personne verrait l'ancien écran, puis le
  nouveau, puis l'ancien.
- **Le nom du drapeau entre dans le calcul.** Sans lui, les mêmes 1 % de
  personnes essuieraient **toutes** les nouveautés.

Le test compte sur 10 000 utilisateurs, et vérifie que personne ne perd la
nouveauté quand la part grandit :

```text
  0%:     0 of 10000
  1%:    99 of 10000
 10%:   985 of 10000
 50%:  4968 of 10000
100%: 10000 of 10000
```

Les nombres ne sont pas exactement ronds : c'est un hachage, pas un compte.
On ne s'en sert donc pas pour tenir une limite stricte (leçon 10.4).

**Le prix.** Un drapeau double les chemins à tester. L'article de référence
parle d'un « inventory which comes with a carrying cost » : un stock, qu'il
faut garder petit. En pratique :

- chaque drapeau a un **propriétaire** et une **date de retrait** ;
- un test échoue quand la date est passée ;
- dix drapeaux indépendants font 1 024 combinaisons : on n'en teste que
  celles qu'on ouvre vraiment.

**Ce n'est pas une permission.** « Ce client a payé l'offre Pro » est une règle
du métier, durable. Elle va dans les droits et les offres (niveau 10), pas
dans un drapeau.

## 3. Éprouver : provoquer la panne

**Ce que c'est.** L'ingénierie du chaos est « the discipline of experimenting
on a system in order to build confidence in the system's capability to
withstand turbulent conditions in production ». Le mot important est
**experimenting** : une hypothèse, puis un essai.

**Une expérience tient en cinq lignes :**

```text
État normal  99,9 % des recherches répondent en moins de 800 ms
Hypothèse    si la compagnie A ne répond plus, cela reste vrai
Action       faire attendre 30 s tous ses appels, pendant 5 minutes
Portée       l'environnement d'essai ; puis 1 % en production
Arrêt        sous 99 %, on coupe l'expérience aussitôt
```

**Par quoi commencer.** Pas par la production. Une hypothèse par dépendance,
d'abord dans un test. Les outils de la leçon 9.2 (un faux service qui se
tait) suffisent.

| Expérience | Ce qu'elle révèle souvent |
|---|---|
| un service ne répond plus | un appel sans délai maximal |
| la base redémarre | un pool qui ne se reconnecte pas |
| le disque est plein | un journal qui arrête tout le programme |
| une instance disparaît | des données gardées en mémoire |
| la personne qui sait est absente | une procédure qui n'existe que dans sa tête |

La dernière ne demande aucun logiciel, et c'est souvent la plus instructive.

**Quand ne pas le faire.** Si l'on **sait** déjà que cela cassera : on répare
d'abord. L'expérience sert à vérifier une confiance, pas à produire une panne.

## 4. Le théorème CAP, sans raccourci

**L'énoncé courant** : « cohérence, disponibilité, tolérance au partage :
choisis-en deux ». Il est trompeur, parce qu'on ne choisit pas le partage. Un
câble se coupe sans demander.

**Ce qu'il dit vraiment.** **Quand** deux moitiés d'un système ne peuvent plus
se parler, chacune doit choisir :

- **refuser** de répondre, pour ne pas dire quelque chose de faux (on garde
  la cohérence) ;
- **répondre** avec ce qu'elle sait, au risque d'être en désaccord avec
  l'autre (on garde la disponibilité).

**Le mot « cohérence » y a un sens précis** : la *linéarisabilité*. Le système
se comporte comme s'il n'y avait qu'une seule copie. Ce n'est pas le « C »
d'ACID, qui parle de tes règles.

**C'est une décision par opération, et elle vient du métier.**

| Opération | Le réseau est coupé : | Parce que |
|---|---|---|
| retirer de l'argent | refuser | un découvert coûte plus qu'un refus |
| ajouter au panier | répondre | on fusionnera les paniers ensuite |
| afficher un horaire | répondre, avec l'heure de la donnée | un horaire d'hier vaut mieux que rien |
| vendre la dernière place | refuser | on ne la vend pas deux fois |

**Et quand tout va bien ?** Il reste un choix, que CAP ne mentionne pas :
attendre l'accord des autres copies, ou répondre vite. C'est exactement la
réplique synchrone ou asynchrone de la leçon 11.4. Ce choix-là se paie **tous
les jours**, le partage quelques minutes par an.

**Pour la plupart des applications.** Une base PostgreSQL principale : si elle
est injoignable, on n'écrit pas. On a choisi la cohérence. C'est un très bon
choix, à condition de l'avoir écrit.

## La liste avant d'ouvrir

- [ ] Le retour arrière a été **essayé**, et l'on connaît sa durée.
- [ ] L'ancienne version du code marche avec le nouveau schéma.
- [ ] Les seuils de retour sont écrits, avec la personne qui décide.
- [ ] Une mesure du métier est suivie, pas seulement les erreurs.
- [ ] Chaque drapeau a une date de retrait.
- [ ] Chaque dépendance a été rendue muette au moins une fois.

## Sources

- Google, [Canarying Releases](https://sre.google/workbook/canarying-releases/),
  *The Site Reliability Workbook*, citation.
- Martin Fowler, [BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html).
- Pete Hodgson, [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html), citation.
- [Principles of Chaos Engineering](https://principlesofchaos.org/), citation.
- Werner Vogels, [Eventually Consistent](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html),
  sur l'énoncé de CAP et la preuve de Gilbert et Lynch (2002).
- Martin Kleppmann, [Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html),
  sur le sens de « cohérence ».
