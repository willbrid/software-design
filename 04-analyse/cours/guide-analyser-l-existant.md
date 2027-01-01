# Guide — Analyser un système existant avant de le modifier

Le [premier guide](guide-analyser-un-projet-nouveau.md) du niveau part d'une
page blanche. La situation la plus fréquente est l'autre : un programme
tourne depuis cinq ans, son auteur est parti, et l'on te demande « juste »
d'ajouter quelque chose. Ce guide donne une méthode en huit étapes, avec les
commandes Go à lancer. Il n'a pas d'exercices.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On juge un système existant en une heure,
d'après son style, alors que ce qui compte est ce qu'il **fait**, ce qui
**change** souvent, et ce qui **casserait**.

**L'image.** Un plombier appelé dans une vieille maison. Il ne commence pas
par dire que les tuyaux sont laids. Il cherche la vanne d'arrêt, ouvre un
robinet, regarde où l'eau sort, et note quel mur est humide. Ensuite
seulement il parle de travaux.

**Les règles à retenir.**

1. **Faire tourner avant de lire.** Un système qu'on ne sait pas démarrer ni
   arrêter ne se modifie pas.
2. **L'historique dit la vérité** : les fichiers qui changent souvent
   comptent plus que les fichiers laids.
3. **Séparer le constat du jugement.** « 14 paquets importent `db` » est un
   constat ; « c'est mal conçu » n'aide personne.
4. **Protéger avant de toucher** : un test qui fige le comportement actuel,
   même s'il est étrange.
5. **Un risque a une probabilité, un effet, et un responsable.** Sinon,
   c'est une inquiétude.

---

## Étape 1 — Faire tourner, et trouver la vanne d'arrêt

**Le but.** Savoir construire, démarrer, arrêter et revenir en arrière.

**Ce qu'il faut pouvoir répondre en une demi-journée.**

| Question | Où chercher |
|---|---|
| comment le construit-on ? avec quelle version de Go ? | `go.mod`, le `Dockerfile`, l'intégration continue |
| de quoi a-t-il besoin pour démarrer ? | variables d'environnement, base, files, certificats |
| comment sait-on qu'il va bien ? | sonde de santé, tableau de bord, journaux |
| comment revient-on à la version d'hier ? | la procédure de déploiement ; **l'a-t-on déjà fait ?** |
| qui s'en sert ? | journaux d'accès, autres équipes |

**C'est fini quand** tu l'as démarré sur ta machine, et que tu sais qui
appeler s'il tombe.

**Le piège.** Commencer à lire le code le premier jour. On lit mieux quand
on a vu le programme répondre.

## Étape 2 — Dresser la carte

**Le but.** Voir les morceaux et leurs liens, sans encore juger.

```text
go list ./...                                            les paquets
go list -f '{{.ImportPath}} -> {{join .Imports " "}}' ./...   qui importe qui
go list -m all                                           les modules extérieurs
go doc ./internal/billing                                ce qu'un paquet promet
```

**Ce qu'on cherche.**

- Le paquet **importé par tous** : le modifier touche tout le monde.
- Le paquet qui **importe tout** : souvent le vrai centre du programme.
- Une règle métier qui importe `database/sql` ou `net/http` (leçon 2.5).
- Les dépendances extérieures sans version récente.

### Le diagramme de composants

Il montre les morceaux **remplaçables** et ce qui les relie. La
spécification UML définit un composant comme « a modular part of a system
that encapsulates its contents and whose manifestation is replaceable within
its environment ». C'est proche du niveau 3 de C4 (leçon 4.5).

```mermaid
flowchart LR
    subgraph app["billing-api (un seul programme)"]
        http["http<br/>routes, validation"]
        invoices["invoices<br/>règles de facturation"]
        pdf["pdf<br/>mise en page"]
        db["db<br/>toutes les requêtes SQL"]
    end
    pg[("PostgreSQL")]
    smtp["Serveur de courriel"]
    http --> invoices
    http --> db
    invoices --> db
    invoices --> pdf
    db --> pg
    invoices --> smtp
```

Deux constats se lisent sans ouvrir un fichier : `http` contourne
`invoices` pour aller en base, et la facturation envoie elle-même le
courriel.

### Le diagramme de déploiement

Il montre **où** tourne chaque morceau. C'est lui qui révèle ce que le code
ne dit pas : deux instances, un seul disque, un serveur oublié.

```mermaid
flowchart TB
    client["Navigateur"]
    subgraph dc["Centre de données A"]
        lb["Répartiteur"]
        subgraph s1["Serveur 1"]
            a1["billing-api"]
            cron["cron : relances"]
        end
        subgraph s2["Serveur 2"]
            a2["billing-api"]
        end
        pg[("PostgreSQL, sans réplique")]
        nfs[("Disque partagé : PDF")]
    end
    client -->|HTTPS| lb
    lb --> a1
    lb --> a2
    a1 --> pg
    a2 --> pg
    cron --> pg
    a1 --> nfs
    a2 --> nfs
```

Pose trois questions à ce dessin :

1. **Qu'est-ce qui n'existe qu'une fois ?** La base, le disque, et le
   `cron` du serveur 1. Ce sont les points de panne uniques.
2. **Qu'est-ce qui traverse une frontière de réseau ?** Chaque flèche peut
   être lente ou coupée (niveau 9).
3. **Que se passe-t-il si j'ajoute un serveur 3 copié du serveur 1 ?** Les
   relances partent deux fois.

Le modèle de document arc42 consacre une section entière à cette vue.

## Étape 3 — Lire l'historique avant le code

**Le but.** Trouver où le système **change**, et donc où un défaut coûte.

Voici les commandes lancées sur un vrai projet public,
[`google/uuid`](https://github.com/google/uuid), au commit `2d3c2a9` :

```text
$ git log --since=2018-01-01 --format= --name-only -- '*.go' \
    | grep -v _test.go | sort | uniq -c | sort -rn | head -5
     12 uuid.go
      5 version7.go
      5 version4.go
      4 version6.go
      4 hash.go

$ wc -l $(git ls-files '*.go' | grep -v _test) | sort -rn | head -4
 1391 total
  393 uuid.go
  141 time.go
  118 null.go
```

`uuid.go` est à la fois le plus gros et le plus souvent modifié. C'est le
fichier à comprendre en premier, et celui où un bon test rapporte le plus.
`null.go`, le troisième par la taille, n'apparaît pas dans les cinq
premiers changements : même s'il déplaisait, on n'y toucherait pas.

**La grille.**

| | Change rarement | Change souvent |
|---|---|---|
| **Simple** | laisser | laisser, garder les tests à jour |
| **Compliqué** | laisser, et le noter | **c'est ici qu'on investit** |

**Deux autres questions à poser à Git.**

- `git log --oneline --grep='fix\|revert' -i -- internal/billing` : où
  revient-on corriger ?
- `git shortlog -sn -- internal/billing` : combien de personnes connaissent
  ce code ? Une seule, et c'est un risque.

## Étape 4 — Mesurer ce que les outils savent mesurer

**Le but.** Remplacer les impressions par des faits, en une heure.

| Commande | Ce qu'elle dit | Ce qu'elle ne dit pas |
|---|---|---|
| `go vet ./...` | des erreurs probables | que la conception est bonne |
| `go test -race ./...` | les accès concurrents **rencontrés pendant les tests** | ceux qu'aucun test ne provoque |
| `go test -cover ./...` | les lignes exécutées | si elles sont vérifiées (leçon 1.6) |
| `govulncheck ./...` | les vulnérabilités connues dans des fonctions que le code **appelle** | les failles de ta propre logique |
| `go mod tidy -diff` | un `go.mod` qui ne correspond plus au code | si les versions sont récentes |
| `go tool pprof` | où passent le temps et la mémoire | pourquoi l'utilisateur attend (niveau 9) |

Sur `google/uuid`, au même commit : 87,6 % de couverture, et
`No vulnerabilities found.`

`govulncheck` mérite sa place ici. Sa documentation explique qu'il ne
signale que les vulnérabilités qui touchent réellement le programme, parce
qu'il suit les appels. Une alerte y est donc rarement du bruit.

**Le piège.** Transformer ces chiffres en note. « 40 % de couverture » ne
dit rien ; « le calcul de TVA n'a aucun test » dit quoi faire lundi.

## Étape 5 — Suivre une demande de bout en bout

**Le but.** Comprendre **un** chemin complet, plutôt que tous à moitié.

1. Choisis l'opération la plus importante : « émettre une facture ».
2. Suis-la depuis la route HTTP jusqu'au `COMMIT`, et note chaque effet de
   bord (leçon 1.1).
3. Dessine le diagramme de séquence (leçon 4.4).
4. À chaque flèche, demande : **« et si ça échoue ici ? »**

**Exemple de ce qu'on trouve.**

```text
1. POST /invoices
2. INSERT invoices            ← écrit
3. génération du PDF          ← peut échouer : la facture existe sans PDF
4. envoi du courriel          ← peut échouer : le client n'est pas prévenu
5. UPDATE invoices SET sent   ← peut échouer : on renverra le courriel
6. 201 Created
```

Trois trous, et aucun n'est visible en lisant les fichiers un par un. Les
niveaux 5 et 8 donnent les remèdes : transaction, boîte d'envoi.

## Étape 6 — Retrouver les règles cachées

**Le but.** Le code contient des règles que personne n'a écrites ailleurs.
Certaines sont des décisions, d'autres des accidents.

```go
package billing

// Fee is shown as it was found in production. Is 2019 a decision or a
// leftover? Nobody can tell from here.
func Fee(amount int64, year int, vip bool) int64 {
    if vip && year > 2019 {
        return 0
    }
    if amount == 50_000 {
        return 499
    }
    return amount / 100
}
```

**La méthode.** Pour chaque condition étrange :

1. `git log -L :Fee:internal/billing/fee.go` affiche l'histoire de cette
   seule fonction ;
2. lis le message du commit, et le ticket qu'il cite ;
3. compte en production combien de fois la condition sert ;
4. demande au métier, avec un exemple chiffré : « un client VIP paie zéro
   depuis 2020 : c'est voulu ? » ;
5. écris la réponse comme une **règle de gestion** numérotée
   ([guide des spécifications](guide-specifications-et-tracabilite.md)).

**Le piège.** « Corriger » le 499 en passant. Un client compte peut-être
dessus. Tant que la question est ouverte, on **conserve**.

## Étape 7 — Figer le comportement, puis créer une couture

**Le but.** Pouvoir modifier sans casser ce qu'on ne comprend pas encore.

### Le test de caractérisation

Michael Feathers appelle ainsi un test qui décrit ce que le code **fait**,
pas ce qu'il devrait faire.

```go
package billing_test

import "testing"

func fee(amount int64, year int, vip bool) int64 { // stands for billing.Fee
    if vip && year > 2019 {
        return 0
    }
    if amount == 50_000 {
        return 499
    }
    return amount / 100
}

// TestFeeAsFound freezes today's behavior. A line here is not a rule: it is
// what the program does. Change one only with an answer from the business.
func TestFeeAsFound(t *testing.T) {
    for _, c := range []struct {
        amount int64
        year   int
        vip    bool
        want   int64
    }{
        {10_000, 2026, false, 100},
        {10_000, 2026, true, 0},
        {10_000, 2019, true, 100},  // question Q3 to accounting
        {50_000, 2026, false, 499}, // question Q4 to accounting
        {99, 2026, false, 0},
    } {
        if got := fee(c.amount, c.year, c.vip); got != c.want {
            t.Errorf("Fee(%d, %d, %v) = %d, was %d", c.amount, c.year, c.vip, got, c.want)
        }
    }
}
```

On l'écrit vite : on met une valeur au hasard, on lance, et l'on recopie ce
que le programme a répondu.

### La couture

Si la fonction lit l'horloge ou la base, elle ne se teste pas. On ouvre
alors la **plus petite** couture possible (leçon 1.6) : un paramètre pour
l'heure, une interface d'une méthode pour la lecture. Rien d'autre ne change
dans ce commit.

**L'ordre est la sécurité** : test qui fige → couture → test de la nouvelle
règle → changement. Chaque étape est un commit qui peut être annulé seul.

## Étape 8 — Conclure : risques, options, décision

**Le but.** Rendre une analyse qui permet de **décider**.

### Le registre des risques

| Risque | Probabilité | Effet | Ce qu'on fait | Qui | Signal d'alerte |
|---|---|---|---|---|---|
| les relances partent deux fois si l'on ajoute un serveur | forte : prévu en mars | des clients relancés à tort | verrou en base avant l'ajout (leçon 9.6) | équipe facturation | deux lignes de relance pour une facture |
| la base n'a pas de réplique | faible | arrêt de plusieurs heures | mesurer la restauration (leçon 11.4) | exploitation | durée de la dernière restauration |
| une seule personne connaît `pdf` | moyenne | blocage d'un changement légal | deux jours en binôme | responsable d'équipe | — |

Une ligne sans « Qui » ne sera pas traitée. arc42 range d'ailleurs risques
et dette technique dans la même section, **classés par priorité**.

### Trois options, toujours

| Option | Coût | Ce qu'elle règle | Ce qu'elle laisse |
|---|---|---|---|
| ne rien changer, ajouter au même endroit | 3 jours | la demande | tous les risques |
| isoler la facturation, puis ajouter | 8 jours | la demande, et le prochain changement de tarif | la base sans réplique |
| réécrire | 6 mois, avec un aléa fort | tout, en théorie | deux systèmes à maintenir en attendant |

**Recommande-en une**, et dis ce qui te ferait changer d'avis. La réécriture
complète est rarement la bonne réponse : elle jette aussi les règles cachées
de l'étape 6. L'extraction progressive de la leçon 7.6 est presque toujours
préférable.

### Le rapport, en une page

```text
Question posée      peut-on ajouter la facturation groupée avant mars ?
Réponse             oui, en 8 jours, si l'on isole d'abord le calcul des frais
Faits               le chemin suivi à l'étape 5, les chiffres des étapes 3 et 4
Ce qui inquiète     3 risques, avec responsable
Questions ouvertes  Q3, Q4 pour la comptabilité
Ce qu'on n'a PAS regardé   le module pdf, les sauvegardes
```

La dernière ligne est une question d'honnêteté. Une analyse qui ne dit pas
ce qu'elle a laissé de côté passe pour complète.

## Les erreurs qui reviennent

**Juger les auteurs.** Ils avaient d'autres contraintes, souvent oubliées.
« Pourquoi ce choix était-il raisonnable à l'époque ? » mène plus souvent à
la bonne réponse que « qui a écrit ça ? ».

**Tout cartographier.** On dessine ce qui répond à la question posée. Une
carte complète sera fausse avant d'être finie.

**Mélanger nettoyage et changement.** Un commit qui déplace 2 000 lignes
**et** change une règle est impossible à relire. Deux commits.

**Faire confiance à la documentation.** Elle dit ce que le système devait
être. Vérifie une affirmation au hasard ; si elle est fausse, vérifie les
autres.

## Sources

- Michael Feathers, *Working Effectively with Legacy Code*, Prentice Hall,
  2004 — les coutures et les tests de caractérisation.
- Go, [Vulnerability Management](https://go.dev/doc/security/vuln/) —
  ce que fait `govulncheck`.
- Go, [Coverage profiling support](https://go.dev/doc/build-cover), et la
  documentation de la [commande `go`](https://pkg.go.dev/cmd/go) :
  `go list`, `go mod tidy -diff`.
- arc42, sections [7. Deployment View](https://docs.arc42.org/section-7/) et
  [11. Risks and Technical Debt](https://docs.arc42.org/section-11/).
- OMG, [Unified Modeling Language 2.5.1](https://www.omg.org/spec/UML/2.5.1),
  chapitres *Structured Classifiers* (les composants) et *Deployments*.
- Documentation de Git, [`git log`](https://git-scm.com/docs/git-log) :
  les options `-L`, `--since` et `--name-only`.
- Martin Fowler, [TechnicalDebtQuadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).
