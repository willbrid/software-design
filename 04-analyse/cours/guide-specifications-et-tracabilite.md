# Guide — Des règles de gestion aux tests : écrire des spécifications qui restent vraies

Ce guide prolonge celui du [projet nouveau](guide-analyser-un-projet-nouveau.md)
et garde le même exemple, la mutuelle de santé Entraide. Il répond à trois
questions que les leçons 4.1 à 4.6 laissent ouvertes : que met-on **dans**
un document de spécifications, comment décide-t-on **quoi faire d'abord**,
et comment sait-on, six mois plus tard, qu'une règle est toujours tenue ?

## L'essentiel en deux minutes

**Le problème, en une phrase.** Les règles du métier sont écrites dans un
document, les tests dans le code, et rien ne signale le jour où les deux
racontent deux histoires.

**L'image.** Un colis et son numéro de suivi. Le colis change de main dix
fois ; le numéro reste. À tout moment, on sait où il est et qui l'a. Une
règle qui n'a pas de numéro se perd à la première réunion.

**Les règles à retenir.**

1. **Une règle de gestion = un numéro qui ne change jamais**, une phrase
   vérifiable, et le nom de celui qui peut la changer.
2. Quand une règle dépend de plusieurs conditions, une **table de
   décision** montre les cas oubliés ; un paragraphe les cache.
3. **Prioriser, c'est dire ce qu'on ne fera pas.** Une liste où tout est
   indispensable n'est pas une priorité.
4. **Une demande de changement se chiffre en suivant les numéros** : règle →
   critères → tests → code.
5. Le lien entre règle, critère et test se **vérifie par un programme**,
   pas par une relecture.

---

## 1. La règle de gestion

### Ce que c'est

Une **règle de gestion** est une contrainte ou un calcul que
l'organisation s'impose, avec ou sans ordinateur. « On rembourse 70 % des
frais » est une règle de gestion ; « le bouton est en haut à droite » n'en
est pas une.

### Trois sortes, à ne pas mélanger

| Sorte | Ce qu'elle dit | Exemple de la mutuelle | Ce qu'elle devient |
|---|---|---|---|
| **contrainte** | ce qui est interdit ou obligatoire | R7 : une facture n'est remboursée qu'une fois | un invariant, et une contrainte en base |
| **calcul** | comment obtenir une valeur | R3 et R5 : 70 %, au franc inférieur | une fonction pure |
| **déclencheur** | ce qui se passe quand une condition devient vraie | R6 : plus de deux mois d'impayés, la famille est suspendue | un traitement, souvent un événement |

Le tri guide le travail : on sait dès la lecture où la règle vivra.

### La fiche d'une règle

```text
R4 — Plafond annuel
Énoncé      Une personne couverte reçoit au plus 150 000 FCFA de
            remboursements par année civile. La facture qui franchit le
            plafond est remboursée jusqu'au plafond.
Décideur    l'assemblée générale
Source      compte rendu du 12 janvier
Exemple     147 000 déjà remboursés, facture de 10 000 → 3 000
Depuis      1er janvier 2027
```

Trois lignes sont souvent oubliées, et ce sont celles qui servent un an
après :

- **Décideur** : qui appeler quand la règle paraît absurde ;
- **Exemple** : c'est lui qu'on relit, pas l'énoncé ;
- **Depuis** : le plafond changera. Les factures de 2027 garderont celui de
  2027.

### Les pièges

- **Renuméroter.** R4 supprimée laisse un trou, et c'est très bien : un
  ancien compte rendu qui cite R5 doit toujours désigner la même règle.
- **Deux règles en une phrase.** « Une seule fois, **et** dans les 60
  jours » (R7) contient deux contraintes. On en testera une et l'on
  oubliera l'autre.
- **Écrire la solution.** « Un traitement de nuit suspend les familles »
  impose un moyen. La règle est « la famille est suspendue ».

## 2. La table de décision

### Le problème qu'elle résout

La règle de remboursement dépend de quatre conditions : la personne est-elle
couverte, le centre est-il partenaire, la facture est-elle déjà
remboursée, reste-t-il du plafond ? En phrases, on oublie une combinaison.
En table, le trou se voit.

| | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| Facture déjà remboursée ? | oui | non | non | non | non |
| Personne couverte le jour des soins ? | — | non | oui | oui | oui |
| Centre partenaire ? | — | — | non | oui | oui |
| Reste-t-il du plafond ? | — | — | — | non | oui |
| **Décision** | même réponse qu'avant | refus | **question ouverte (R8)** | refus | 70 %, dans la limite du plafond |

Un tiret veut dire « sans importance ». Quatre conditions à deux valeurs
font seize combinaisons ; compte celles que chaque colonne couvre : 8 + 4 +
2 + 1 + 1 = 16. **Le total tombe juste : aucun cas n'est oublié.** C'est le
contrôle que la prose ne permet pas.

### Comment l'écrire

1. Liste les conditions, **une question fermée par ligne**.
2. Commence par la condition qui dispense de regarder les autres.
3. Ajoute les colonnes, compte les combinaisons couvertes.
4. Chaque colonne devient **au moins un** critère d'acceptation.

L'ordre des lignes est une décision. Ici, « déjà remboursée » passe en
premier : redéposer une vieille facture rend la même réponse, même si la
famille est suspendue depuis.

## 3. Le diagramme de cas d'utilisation

Il tient sur une page et ne sert qu'à une chose : montrer **qui** peut faire
**quoi**, et où s'arrête le système. Mermaid n'a pas de diagramme de cas
d'utilisation ; un graphe ordinaire en donne l'essentiel :

```mermaid
flowchart LR
    adherent(["Adhérent"])
    agent(["Agent"])
    coord(["Coordinatrice"])
    subgraph systeme["Application de la mutuelle"]
        payer(("Payer une<br/>cotisation"))
        rembourser(("Rembourser<br/>une facture"))
        couverture(("Vérifier la<br/>couverture"))
        releve(("Préparer le<br/>relevé"))
    end
    mm["Mobile Money"]
    adherent --- payer
    agent --- rembourser
    coord --- releve
    payer --- mm
    rembourser --- mm
    rembourser -.->|"include"| couverture
```

Deux liens existent entre cas d'utilisation, et la spécification UML les
distingue ainsi :

- **include** : le comportement du cas inclus **fait partie** de l'autre, à
  chaque fois. Rembourser vérifie toujours la couverture ;
- **extend** : un comportement **s'ajoute** à un endroit précis, sous
  condition. « Demander l'accord de la coordinatrice » étendrait le
  remboursement au-dessus d'un certain montant.

**Le piège.** Passer une heure sur `include` et `extend`. Le dessin est un
sommaire ; la valeur est dans le **texte** des cas, avec ses extensions
(leçon 4.1).

## 4. Le processus métier, avant et après

Un cas d'utilisation raconte une séance devant l'écran. Un **processus**
traverse plusieurs personnes et plusieurs jours. On en dessine deux :
celui d'aujourd'hui, et celui qu'on vise.

```mermaid
flowchart TB
    subgraph avant["Aujourd'hui"]
        a1["L'adhérent apporte la facture"] --> a2["L'agent cherche dans le cahier"]
        a2 --> a3["L'agent calcule à la main"]
        a3 --> a4["La coordinatrice signe le vendredi"]
        a4 --> a5["Remise en espèces"]
    end
    subgraph apres["Visé"]
        b1["L'agent saisit la facture"] --> b2["Le système calcule"]
        b2 --> b3["L'agent valide"]
        b3 --> b4["Envoi par Mobile Money"]
    end
```

**Ce qu'on cherche dans la comparaison** : les étapes qui disparaissent, et
surtout **ce qu'elles protégeaient**. La signature du vendredi a disparu.
Était-ce une formalité, ou le seul contrôle contre la fraude ? C'est une
question pour la coordinatrice, et personne ne l'aurait posée sans le
dessin.

## 5. La faisabilité : trois questions avant de promettre

| La faisabilité… | La question | Comment y répondre vite |
|---|---|---|
| **technique** | sait-on le faire, avec ces moyens ? | un **essai limité** (*spike*) : deux jours, une question, code jeté ensuite |
| **économique** | ce que ça rapporte dépasse-t-il ce que ça coûte, **exploitation comprise** ? | un calcul sur une page : temps gagné, construction, hébergement, frais par paiement |
| **organisationnelle** | les gens pourront-ils et voudront-ils s'en servir ? | observer, et demander qui perd quelque chose |

**Exemple d'essai limité.** « L'opérateur Mobile Money accepte-t-il de
recevoir deux fois la même référence sans payer deux fois ? » Une journée
sur leur environnement de test, une réponse écrite. Cette réponse décide de
l'ADR-0004. Tout le reste peut attendre.

**Le piège.** L'essai qui devient le produit. Écris la question avant de
commencer, et supprime le code après avoir noté la réponse.

## 6. Prioriser : MoSCoW, et ce qu'on ne fera pas

La méthode **MoSCoW** range chaque besoin dans une des quatre classes :

| Classe | Le test | Exemple |
|---|---|---|
| **Must** — indispensable | sans lui, la livraison n'a **aucun** intérêt ou est illégale | calculer et enregistrer un remboursement (R3, R4, R5, R7) |
| **Should** — important | pénible sans, mais on peut contourner quelques semaines | suspendre automatiquement (R6) : la coordinatrice a sa liste |
| **Could** — souhaitable | agréable, abandonné le premier si l'on est en retard | le relevé en PDF avec le logo |
| **Won't** — pas cette fois | décidé, écrit, et dit à tous | les soins hors centre partenaire (R8 est ouverte) |

**La question qui fait sortir un faux « Must »** : « si cette fonction
manque le jour prévu, repousse-t-on la mise en service ? ». Si l'on hésite,
c'est un « Should ».

**La dernière ligne est la plus utile.** « Pas cette fois » évite qu'une
partie prenante découvre l'absence à la livraison.

## 7. La traçabilité : des numéros qui se répondent

### Ce que c'est

La **traçabilité** permet de suivre un fil dans les deux sens :

```text
règle R4  ◄──►  critères AC3, AC4, AC8  ◄──►  TestAC3…, TestAC4…, TestAC8…  ◄──►  paquet claims
```

- **vers l'avant** : R4 change ; qu'est-ce que je dois revoir ?
- **vers l'arrière** : ce test échoue ; quelle règle est menacée, et qui
  dois-je appeler ?

### Sans outil, elle ne survit pas

Une matrice dans un tableur est fausse au bout d'un mois. Ici, les liens
sont dans les fichiers eux-mêmes : les règles sont numérotées, le tableau
des critères a une colonne « Règles », et le nom de chaque test commence par
le numéro du critère.

```text
docs/rules.md       R4. Plafond : 150 000 FCFA par personne et par année civile.
docs/criteria.md    | AC3 | R4 | plafond entamé |
claims_test.go      func TestAC3Ceiling(t *testing.T) { … }
```

Un programme d'environ quatre-vingts lignes suffit à vérifier les trois :

```go
// Command trace checks that business rules, acceptance criteria and tests
// still refer to each other.
package main

import (
    "fmt"
    "io/fs"
    "maps"
    "os"
    "path/filepath"
    "regexp"
    "slices"
    "strings"
)

var (
    ruleDef  = regexp.MustCompile(`(?m)^(R\d+)\.`)                    // "R2. Waiting period"
    criteria = regexp.MustCompile(`(?m)^\| (AC\d+) \| ([R\d, ]+) \|`) // "| AC5 | R2, R3 |"
    testName = regexp.MustCompile(`func Test(AC\d+)\D`)
)

// Check returns one line per broken link, sorted.
func Check(rules, table, tests string) []string {
    covered := map[string]bool{} // rules quoted by at least one criterion
    tested := map[string]bool{}
    known := map[string]bool{}
    var gaps []string
    for _, m := range testName.FindAllStringSubmatch(tests, -1) {
        tested[m[1]] = true
    }
    for _, m := range criteria.FindAllStringSubmatch(table, -1) {
        known[m[1]] = true
        for r := range strings.SplitSeq(m[2], ",") {
            covered[strings.TrimSpace(r)] = true
        }
        if !tested[m[1]] {
            gaps = append(gaps, m[1]+" has no test")
        }
    }
    for _, m := range ruleDef.FindAllStringSubmatch(rules, -1) {
        if !covered[m[1]] {
            gaps = append(gaps, m[1]+" has no criterion")
        }
    }
    for name := range maps.Keys(tested) {
        if !known[name] {
            gaps = append(gaps, name+" is tested but not specified")
        }
    }
    slices.Sort(gaps)
    return gaps
}

func main() {
    rules, err1 := os.ReadFile("docs/rules.md")
    table, err2 := os.ReadFile("docs/criteria.md")
    var tests strings.Builder
    err3 := filepath.WalkDir(".", func(path string, _ fs.DirEntry, err error) error {
        if err != nil || !strings.HasSuffix(path, "_test.go") {
            return err
        }
        b, err := os.ReadFile(path)
        tests.Write(b)
        return err
    })
    for _, err := range []error{err1, err2, err3} {
        if err != nil {
            fmt.Fprintln(os.Stderr, "trace:", err)
            os.Exit(2)
        }
    }
    gaps := Check(string(rules), string(table), tests.String())
    for _, g := range gaps {
        fmt.Println(g)
    }
    if len(gaps) > 0 {
        os.Exit(1)
    }
}
```

Lancé sur les règles R1 à R7, les huit critères du guide précédent et un
fichier de tests où l'on a glissé deux erreurs :

```text
$ go run ./cmd/trace
AC7 has no test
AC9 is tested but not specified
R1 has no criterion
R6 has no criterion
exit status 1
```

Les deux premières lignes sont les erreurs glissées exprès. **Les deux
dernières étaient de vrais oublis** : les huit critères semblaient complets,
et ni la cotisation ni la suspension n'étaient couvertes.

Branché dans l'intégration continue, il refuse une règle sans critère.

### Ce qu'il ne voit pas

Il vérifie que les numéros se répondent, **pas que le test teste la
règle**. R7 compte comme couverte, grâce à « une seule fois » ; son délai
de 60 jours ne l'est par personne. C'est une raison de plus d'écrire **une
contrainte par règle**. Pour savoir si un test vérifie vraiment quelque
chose, il faut des mutations (leçon 4.1).

## 8. L'analyse d'impact d'une demande de changement

La coordinatrice écrit : « l'assemblée a voté, le plafond passe à 200 000
FCFA par **famille** ». Avant de répondre « deux jours », suis le fil.

| Question | Réponse pour ce changement |
|---|---|
| Quelle règle ? | R4, décidée par l'assemblée : demande légitime |
| Est-ce un réglage ou un changement de sens ? | 200 000 est un **réglage** ; « par famille » change le **sens** |
| Quels critères deviennent faux ? | AC3, AC4, AC8 |
| Quel modèle bouge ? | le plafond quitte la personne pour la famille : autre agrégat, autre verrou |
| Quelles données existantes ? | les remboursements déjà faits cette année : à recompter par famille |
| Depuis quand ? | au 1er janvier, ou tout de suite ? **question à poser** |
| Qu'est-ce qui peut mal tourner ? | deux factures de la même famille déposées ensemble |
| Qui prévenir ? | les familles proches du plafond |

Le premier chiffre demandait une heure de travail ; les deux mots suivants,
des semaines. **C'est l'analyse d'impact qui les sépare**, et elle tient en
une page.

**Comment répondre.** Donne une réponse en deux morceaux : « le montant,
cette semaine ; le passage par famille, après avoir tranché la date
d'effet ». Le métier choisit en connaissance de cause.

## 9. Le plan d'un document de spécifications

Assez court pour être lu, assez complet pour être vérifié :

```text
1. Contexte et objectif         le problème d'aujourd'hui, en chiffres
2. Périmètre                    dedans, dehors, systèmes extérieurs
3. Acteurs et parties prenantes
4. Glossaire                    (leçon 4.3)
5. Règles de gestion            R1…Rn, avec décideur, exemple, date
6. Cas d'utilisation            les 3 à 5 principaux, avec extensions
7. Critères d'acceptation       AC1…ACn, avec la colonne « Règles »
8. Exigences de qualité         scénarios chiffrés (leçon 4.2)
9. Données à reprendre          volumes, défauts connus
10. Priorités                   Must, Should, Could, Won't
11. Questions ouvertes          en rouge, avec un responsable et une date
12. Historique                  ce qui a changé, et qui l'a décidé
```

**Ce qui n'y est pas** : les tables SQL, les noms de paquets, le choix du
courtier de messages. Ce sont des décisions techniques, et elles vont dans
les ADR (leçon 4.5).

## 10. Relire une spécification, en huit questions

1. Chaque adjectif (« rapide », « simple ») a-t-il un chiffre ?
2. Chaque règle a-t-elle un décideur et un exemple ?
3. Peut-on écrire un test pour chaque phrase ?
4. Deux règles peuvent-elles se contredire ? Laquelle gagne ?
5. Que se passe-t-il au bord : zéro, le premier jour, le dernier, deux
   demandes ensemble ?
6. Un mot est-il employé dans deux sens ?
7. Quelqu'un a-t-il écrit ce qui est **hors** du périmètre ?
8. Les questions ouvertes ont-elles toutes un nom et une date ?

## Sources

- Alistair Cockburn, *Writing Effective Use Cases*, Addison-Wesley, 2001.
- OMG, [Unified Modeling Language 2.5.1](https://www.omg.org/spec/UML/2.5.1),
  chapitre *UseCases* — les définitions de `Include` et `Extend`.
- Agile Business Consortium, *DSDM Agile Project Framework*, chapitre
  *MoSCoW Prioritisation* — les quatre classes de priorité.
- Karl Wiegers, Joy Beatty, *Software Requirements*, 3e édition, Microsoft
  Press, 2013 — règles de gestion, traçabilité, analyse d'impact.
- Documentation de Go : [`regexp`](https://pkg.go.dev/regexp),
  [`filepath.WalkDir`](https://pkg.go.dev/path/filepath#WalkDir).
