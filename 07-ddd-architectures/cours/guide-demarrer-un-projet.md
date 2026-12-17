# Guide — Démarrer un nouveau projet : du dossier d'analyse au premier code

## L'essentiel en deux minutes

**Le problème, en une phrase.** Le dossier d'analyse est prêt, le dépôt
est vide. Par où commencer ? Si l'on commence par « le framework, la base,
les tables », on fige l'architecture avant d'avoir écrit une seule règle,
et les règles se glissent ensuite où elles peuvent.

**Une image.** Construire une maison : on ne commence ni par la peinture
ni par les meubles. On trace d'abord les pièces sur le terrain (les
contextes), on coule les fondations de la pièce la plus importante (le
cœur du domaine), on pose les portes et leurs serrures (les ports, les
frontières), puis on branche l'eau et l'électricité (les adaptateurs). La
peinture vient à la fin, et se change sans toucher aux murs.

**Les dix étapes.**

| # | Étape | La question | Leçon |
|---|---|---|---|
| 0 | Relire le dossier d'analyse | qu'est-ce qui guide le code ? | niveau 4 |
| 1 | Tracer les contextes | quels morceaux ont chacun leur langage ? | 7.2, 4.6 |
| 2 | Choisir la forme de départ | un programme ou plusieurs ? | 7.5, 7.6 |
| 3 | Poser le squelette du dépôt | où va chaque chose ? | 7.5 |
| 4 | Écrire le cœur d'abord | quelles règles, dans quel agrégat ? | 7.1 |
| 5 | Déclarer les ports, écrire le service | de quoi le cœur a-t-il besoin ? | 7.3 |
| 6 | Écrire des faux fidèles | comment tester vite, sans mentir ? | 7.3 |
| 7 | Brancher, et traverser tout le système | le premier parcours marche-t-il de bout en bout ? | 7.3, 7.5 |
| 8 | Poser les serrures | qu'est-ce qui empêche de casser les frontières ? | 7.5, 4.5 |
| 9 | Doser, mesurer, et prévoir la suite | combien d'architecture pour chaque module ? | 7.4, 7.6 |

**Les règles à retenir.**

1. **Le domaine d'abord, la technologie ensuite.** Le premier code est un
   agrégat et ses tests, sans base, sans HTTP.
2. **Un monolithe modulaire pour commencer** : un module par contexte,
   un seul programme. On découpe en services le jour où une raison le
   demande.
3. **Les ports sont déclarés par celui qui en a besoin**, et chaque faux
   passe le même test de contrat que le vrai.
4. **Un premier parcours de bout en bout très tôt** : les critères
   d'acceptation du niveau 4 passent, même avec des adaptateurs en
   mémoire.
5. **Les frontières sont tenues par des serrures**, pas par la bonne
   volonté : `internal/`, un test d'architecture, un rôle par module en
   base.

La suite déroule ces étapes sur la mutuelle du [guide du niveau
4](../../04-analyse/cours/guide-analyser-un-projet-nouveau.md), jusqu'à
un squelette qui fonctionne.

---

Tout le code cité est extrait d'un module vert sous `gofmt -l`,
`go vet ./...` et `go test -race -count=1 ./...` (Go 1.27). Le squelette
fait 666 lignes, tests compris ; la mutuelle est fictive.

## Étape 0 — Relire le dossier d'analyse : ce que le code y prend

**Le but.** Le dossier d'analyse n'est pas un document qu'on range : c'est
la **liste de courses** du code. Chaque livrable du niveau 4 devient
quelque chose de précis.

| Dans le dossier | Devient dans le code | Exemple de la mutuelle |
|---|---|---|
| le glossaire | les noms des types, méthodes, erreurs | bénéficiaire → `Beneficiary`, plafond → `Ceiling` |
| les règles du compte rendu | les invariants d'un agrégat | R4 : jamais plus de 150 000 par an |
| les multiplicités | des validations, des contraintes `UNIQUE` | une facture remboursée au plus une fois |
| les critères d'acceptation | des tests d'acceptation, via un pilote | AC1 à AC8 |
| les mots à deux sens | des contextes, donc des modules | « bénéficiaire » : mutuelle et Mobile Money |
| les systèmes extérieurs du diagramme de contexte | des ports de sortie, et une couche anti-corruption | Mobile Money, SMS |
| les scénarios (H, H) | des *fitness functions* | la confidentialité : chaque consultation journalisée |
| les ADR | une structure de dépôt, et des tests d'architecture | ADR-0002 : aucun module n'importe un autre |
| les questions ouvertes | **rien** : un refus, ou une décision laissée à une personne | R8 : les pharmacies de rue |

**C'est fini quand** tu sais, pour chaque ligne du tableau, où elle ira.
Si le dossier n'a pas de critères chiffrés ou pas de glossaire, reviens
au niveau 4 : coder sans eux, c'est revenir à la v1 de la tontine.

## Étape 1 — Tracer les contextes

**Le but.** Découper le domaine en **contextes délimités**, chacun avec
son langage, avant d'écrire un seul paquet (leçon 7.2).

**Comment faire.**

1. Reprends les **mots à deux sens** du glossaire : chaque sens est un
   contexte candidat.
2. Regroupe les règles qui **changent ensemble, pour les mêmes raisons**.
3. Classe chaque contexte : **cœur** (la valeur propre du métier),
   **support** (nécessaire, propre au métier), **générique** (le même
   partout) (leçon 4.6).
4. Pour chaque paire qui échange, décide de la relation : qui pose la
   question, qui répond, qui traduit.

**Sur la mutuelle.**

| Contexte | Ce qu'il sait | Ses règles | Sorte |
|---|---|---|---|
| **remboursements** (`claims`) | les factures, les comptes annuels | 70 %, arrondi, plafond, doublons (R3 à R5, R7) | **cœur** |
| **adhésions** (`membership`) | les familles, les bénéficiaires, les cotisations | carence, suspension (R1, R2, R6) | support |
| **paiements** (`payouts`) | les virements Mobile Money | envoyer une fois, suivre la confirmation | générique, avec une couche anti-corruption |

La carte des relations :

```mermaid
flowchart LR
    claims["remboursements<br/>(cœur)"]
    membership["adhésions<br/>(support)"]
    payouts["paiements<br/>(générique)"]
    mm["Opérateur Mobile Money"]
    claims -->|"« ce bénéficiaire était-il couvert ce jour-là ? »"| membership
    claims -->|"« envoie ce montant, clé = n° de facture »"| payouts
    payouts -->|"couche anti-corruption"| mm
```

Le mot « bénéficiaire » est réglé : dans `claims` et `membership`, c'est
une personne couverte ; dans `payouts`, il n'y a pas de bénéficiaire, il y
a un **numéro de téléphone** et un montant. Ce que les contextes
partagent, c'est une **clé** (`B-0042`, le numéro de facture), pas un
type.

**C'est fini quand** chaque règle du compte rendu a un contexte, et un
seul.

**Le piège.** Un contexte par table (« le contexte des factures », « le
contexte des cotisations »). Un contexte se trace autour d'un **langage**
et de règles qui changent ensemble, pas autour des données.

## Étape 2 — Choisir la forme de départ

**Le but.** Décider combien de programmes déployer **au départ**.

**La réponse par défaut : un monolithe modulaire** (leçon 7.5). Un seul
programme, un module par contexte, des frontières imposées. Martin
Fowler le résume dans *MonolithFirst* : même quand on pense avoir un jour
besoin de services, on commence par un monolithe.

**Les questions qui pourraient justifier un service dès le départ**
(leçon 7.6) :

| Question | La mutuelle |
|---|---|
| Des équipes séparées doivent-elles livrer à des rythmes différents ? | non : une petite équipe |
| Une partie a-t-elle une charge très différente du reste ? | non : 400 cotisations le 10 du mois |
| Une contrainte légale impose-t-elle d'isoler des données ? | les données de santé : un **module** isolé suffit (schéma et rôle à part) |
| Une partie doit-elle être écrite dans une autre technologie ? | non |

Quatre « non » : un monolithe modulaire. La décision s'écrit dans
l'ADR-0002, avec ses conséquences : un seul déploiement, des frontières
qu'on peut déplacer en une journée, et l'obligation de passer par la face
publique de chaque module.

## Étape 3 — Poser le squelette du dépôt

**Le but.** Créer l'arborescence **avant** le code, pour que chaque
fichier ait une place évidente.

**Le squelette de la mutuelle.**

```text
mutuelle/
├── go.mod                          module example/mutuelle
├── arch_test.go                    les règles d'architecture (étape 8)
├── cmd/
│   └── mutuelled/main.go           la racine de composition : seul à tout connaître
├── modules/
│   ├── claims/                     le cœur
│   │   ├── claims.go               face publique : le service, ses ports, ses erreurs
│   │   ├── internal/account/       l'agrégat : personne d'autre ne peut l'importer
│   │   ├── claimstest/             le test de contrat du port Accounts
│   │   └── memory/                 l'adaptateur en mémoire (le faux fidèle)
│   ├── membership/                 adhésions : du code direct, pour commencer
│   └── payouts/                    paiements : un journal, en attendant l'opérateur
├── acceptance/                     les critères du niveau 4, via un pilote
└── docs/
    ├── analyse/                    le dossier du niveau 4
    └── adr/
```

**Pourquoi cette forme.**

- **`modules/<contexte>/`** : un dossier par contexte de l'étape 1. Le
  nom vient du glossaire.
- **`internal/`** dans chaque module : ce qui est dedans n'est importable
  que depuis le module. La documentation de Go le recommande : « *It's
  recommended to keep packages in internal as much as possible* ».
- **`cmd/`** : les programmes. `main` est le seul à importer tous les
  modules (étape 7).
- **`acceptance/`** à part : les critères parlent au système entier, pas à
  un module.

**Le piège.** Les dossiers par couche technique à la racine
(`models/`, `controllers/`, `repositories/`). Chaque fonctionnalité
traverse alors tous les dossiers, et les contextes disparaissent. On
découpe **d'abord par sujet**, puis en couches **à l'intérieur** des
modules qui en ont besoin (leçon 7.4).

## Étape 4 — Écrire le cœur d'abord : l'agrégat

**Le but.** Écrire les règles du domaine cœur **en premier**, dans un
agrégat qui les garde, avec des tests qui tournent en millisecondes, sans
base ni réseau (leçon 7.1).

**Comment faire.**

1. Prends les règles du cœur (R3, R4, R5, R7) et cherche les
   **invariants** : ce qui doit être vrai tout le temps.
2. Demande, pour chacun : **quels objets doivent changer ensemble** pour
   qu'il reste vrai ? C'est la frontière de l'agrégat.
3. Choisis le **plus petit** agrégat qui garde la règle.
4. Cache les champs ; n'offre que des méthodes qui vérifient.

**Sur la mutuelle : quelle taille ?** Le plafond (R4) lie toutes les
factures **d'un bénéficiaire, pour une année**. Il ne lie pas deux
bénéficiaires, ni deux années. L'agrégat est donc le **compte annuel**
d'un bénéficiaire, pas la famille, ni toute la mutuelle. Deux enfants
d'une même famille peuvent être remboursés en même temps sans se heurter ;
deux factures du même enfant, déposées le même jour, se départagent
(l'étape 6 de l'analyse l'avait demandé).

```go
// Annual is the account of one beneficiary for one calendar year. Its
// invariants:
//   - what was paid never goes over the ceiling;
//   - an invoice is reimbursed once (R7), and paid is the sum of the invoices.
type Annual struct {
    beneficiary string
    year        int
    paid        int64
    invoices    map[string]line
}
```

Les champs sont en minuscules : hors du paquet `account`, personne ne
peut écrire `a.paid = 0`. La seule porte :

```go
// Reimburse records invoice, of cost, and returns what the mutual pays for it.
// Asked again for the same invoice and cost, it returns the same answer: a
// retry after a lost payout is safe.
func (a *Annual) Reimburse(invoice string, cost int64) (int64, error) {
    if l, ok := a.invoices[invoice]; ok {
        if l.cost != cost {
            return 0, ErrOtherAmount
        }
        return l.paid, nil
    }
    if cost <= 0 {
        return 0, ErrBadAmount
    }
    left := Ceiling - a.paid
    if left == 0 {
        return 0, ErrCeilingReached
    }
    pay := min(Share(cost), left)
    a.invoices[invoice] = line{cost, pay}
    a.paid += pay
    return pay, nil
}
```

Remarque la première branche : redemander la même facture **avec le même
coût** rend la même réponse, sans payer deux fois. C'est ce qui rendra le
renvoi d'un virement perdu sans danger (l'ADR-0004 du niveau 4, et
l'idempotence de la leçon 6.3).

Les règles chiffrées viennent tout droit du compte rendu, avec leur
numéro :

```go
// The rules of the mutual (meeting of 12 January, R3 to R5).
const (
    RateBP  = 7_000   // R3: 70 % of the cost, in basis points
    Ceiling = 150_000 // R4: at most 150 000 FCFA a beneficiary and a calendar year
)
```

```go
// Share is what the mutual pays for a cost, before the ceiling: 70 %, rounded
// down to the franc (R5).
func Share(cost int64) int64 { return cost * RateBP / 10_000 }
```

Les tests de l'agrégat sont des tests unitaires purs :

```go
func TestTheCeilingIsNeverPassed(t *testing.T) {
    a := New("B-0042", 2027)
    if _, err := a.Reimburse("F-1", 210_000); err != nil { // 147 000 paid
        t.Fatal(err)
    }
    got, err := a.Reimburse("F-2", 10_000) // 7 000 due, 3 000 left
    if err != nil || got != 3_000 || a.Paid() != Ceiling {
        t.Fatalf("got %d, %v, paid %d; want 3000 and the ceiling", got, err, a.Paid())
    }
    if _, err := a.Reimburse("F-3", 10_000); !errors.Is(err, ErrCeilingReached) {
        t.Fatalf("after the ceiling: %v", err)
    }
}
```

**C'est fini quand** chaque règle du cœur est gardée par une méthode, et
testée sans rien d'autre que le paquet.

## Étape 5 — Déclarer les ports, écrire le service

**Le but.** Écrire ce que l'application **fait** (le cas d'utilisation
« se faire rembourser ») en ne dépendant que de **ports** qu'elle déclare
elle-même (leçon 7.3).

**Comment faire.**

1. Reprends le scénario nominal du cas d'utilisation : chaque étape qui
   demande quelque chose à l'extérieur est un **port de sortie**.
2. Déclare chaque port **dans le module qui en a besoin**, avec ses mots
   à lui, et **le moins de méthodes possible**.
3. Écris le service : il orchestre, il ne décide pas. Les règles restent
   dans l'agrégat.

**Sur la mutuelle.** Le cas « se faire rembourser » demande trois choses
à l'extérieur : savoir si la personne était couverte (étape 3 du cas),
lire et enregistrer le compte annuel, envoyer l'argent (étape 6). Trois
ports, déclarés dans `claims` :

```go
// Coverage is what claims need of the membership module: one question.
type Coverage interface {
    Covered(ctx context.Context, beneficiary string, day time.Time) (bool, error)
}

// Payouts is what claims need of the payouts module. The key makes a second
// send of the same payout harmless.
type Payouts interface {
    Send(ctx context.Context, key, phone string, amount int64) error
}
```

```go
// Accounts is the port to the stored annual accounts. Load returns an account
// of its own, that the caller may change, and the version it read (a new
// account has version 0); Save stores it if the version is still the current
// one, or returns ErrConflict.
type Accounts interface {
    Load(ctx context.Context, beneficiary string, year int) (*account.Annual, int, error)
    Save(ctx context.Context, a *account.Annual, version int) error
}
```

`Coverage` ne demande **qu'une** question aux adhésions. `claims` ne
connaît ni les familles, ni les cotisations, ni la règle de suspension :
si l'assemblée change la carence, `claims` ne bouge pas.

Le service suit le scénario nominal, étape par étape :

```go
// Reimburse decides what the mutual pays for c, records it, and sends it.
func (s *Service) Reimburse(ctx context.Context, c Claim) (int64, error) {
    ok, err := s.coverage.Covered(ctx, c.Beneficiary, c.CareDay)
    if err != nil {
        return 0, err // no answer is not a "no"
    }
    if !ok {
        return 0, ErrNotCovered
    }
    pay, err := s.record(ctx, c)
    if err != nil {
        return 0, err
    }
    if err := s.payouts.Send(ctx, c.Invoice, c.Phone, pay); err != nil {
        return 0, fmt.Errorf("invoice %s recorded, payout to send again: %w", c.Invoice, err)
    }
    return pay, nil
}
```

Trois décisions du dossier d'analyse sont visibles ici :

- « **no answer is not a "no"** » : si les adhésions ne répondent pas, on
  ne refuse pas la facture, on renvoie l'erreur (leçon 7.6) ;
- le remboursement est **enregistré avant d'être envoyé**, et la clé du
  virement est le numéro de facture : un renvoi ne paie pas deux fois
  (ADR-0004) ;
- l'enregistrement recharge et recommence en cas de **conflit de
  version** (leçon 5.3) :

```go
// record applies the claim to the annual account, again on a conflict.
func (s *Service) record(ctx context.Context, c Claim) (int64, error) {
    for range Tries {
        a, version, err := s.accounts.Load(ctx, c.Beneficiary, c.CareDay.Year())
        if err != nil {
            return 0, err
        }
        pay, err := a.Reimburse(c.Invoice, c.Cost)
        if err != nil {
            return 0, err
        }
        err = s.accounts.Save(ctx, a, version)
        if !errors.Is(err, ErrConflict) {
            return pay, err
        }
    }
    return 0, fmt.Errorf("invoice %s: %w, %d times", c.Invoice, ErrConflict, Tries)
}
```

**Le piège.** Un port « générique » qui expose tout (`Repository` avec
vingt méthodes, `MembershipAPI` qui rend toute la famille). Un port dit ce
dont **ce** module a besoin, et rien d'autre.

## Étape 6 — Écrire des faux fidèles, et leur contrat

**Le but.** Avoir des adaptateurs en mémoire pour tester vite, **et** une
preuve qu'ils se comportent comme les vrais (leçon 7.3).

**Comment faire.**

1. Écris le **contrat** du port une fois, comme un jeu de tests qui prend
   l'adaptateur en paramètre.
2. Écris le faux en mémoire, et fais-lui passer le contrat.
3. Le jour où l'adaptateur PostgreSQL arrive, il passe **le même**
   contrat.

**Sur la mutuelle.** Le contrat du port `Accounts`, en quatre clauses ;
la dernière est celle que les faux naïfs oublient :

```go
    t.Run("a loaded account is a copy", func(t *testing.T) {
        s := fresh()
        a, v, _ := s.Load(ctx, "B-1", 2027)
        a.Reimburse("F-1", 10_000)
        s.Save(ctx, a, v)
        b, _, _ := s.Load(ctx, "B-1", 2027)
        b.Reimburse("F-2", 10_000) // changed, never saved
        c, _, _ := s.Load(ctx, "B-1", 2027)
        if c.Paid() != 7_000 {
            t.Fatalf("paid %d: an unsaved change leaked into the store", c.Paid())
        }
    })
```

Et le faux, qui rend une **copie** à chaque chargement et refuse une
version périmée, comme le fera la base :

```go
func (s *Accounts) Save(_ context.Context, a *account.Annual, version int) error {
    s.mu.Lock()
    defer s.mu.Unlock()
    b, y := a.Key()
    k := key{b, y}
    if s.m[k].version != version {
        return claims.ErrConflict
    }
    s.m[k] = entry{a.Clone(), version + 1}
    return nil
}
```

L'étape 9 mesure ce que ce contrat attrape, et que les critères
d'acceptation ne voient pas.

## Étape 7 — Brancher, et traverser tout le système

**Le but.** Avoir, **le plus tôt possible**, un programme qui fait le
parcours principal **de bout en bout** (de la facture déposée au virement
envoyé), même avec des adaptateurs en mémoire. On l'appelle souvent un
*walking skeleton* : un squelette qui marche, sur lequel on ajoute
ensuite la chair.

**Pourquoi si tôt.** Les problèmes de branchement (un port mal défini, un
module qui a besoin d'un autre qu'on n'avait pas prévu) apparaissent dès
qu'on relie tout. Les découvrir avec trois règles coûte une heure ; avec
trente, une semaine.

**La racine de composition.** `main` est le seul code qui connaît tous
les modules :

```go
func main() {
    members := membership.New()
    sent := payouts.New()
    service := claims.New(memory.New(), members, sent)

    // A first walk through the system, end to end.
    members.Join("B-0042", time.Date(2027, 3, 15, 0, 0, 0, 0, time.UTC))
    pay, err := service.Reimburse(context.Background(), claims.Claim{
        Invoice: "CS-2027-0001", Beneficiary: "B-0042", Phone: "+237690000042",
        CareDay: time.Date(2027, 7, 2, 0, 0, 0, 0, time.UTC), Cost: 10_000,
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("reimbursed", pay, "sent", sent.All())
}
```

```text
reimbursed 7000 sent map[CS-2027-0001:{+237690000042 7000}]
```

Remarque que `membership.Members` satisfait `claims.Coverage` **sans le
savoir** : il a une méthode `Covered` de la bonne forme, et Go n'en
demande pas plus. Les adhésions ignorent que les remboursements existent.

**Les critères du niveau 4, enfin verts.** Le pilote branche les vrais
modules comme `main` le fait, et les huit critères du guide d'analyse
passent :

```go
// system plugs the real modules together, as main does.
type system struct {
    members *membership.Members
    journal *payouts.Journal
    claims  *claims.Service
}

func newDriver() Driver {
    m, j := membership.New(), payouts.New()
    return &system{m, j, claims.New(memory.New(), m, j)}
}
```

```text
--- PASS: TestAC1SeventyPerCent (0.00s)
--- PASS: TestAC2RoundedDownToTheFranc (0.00s)
--- PASS: TestAC3UpToTheCeiling (0.00s)
--- PASS: TestAC4NothingOverTheCeiling (0.00s)
--- PASS: TestAC5TheWaitingPeriod (0.00s)
--- PASS: TestAC6AnInvoiceIsPaidOnce (0.00s)
--- PASS: TestAC7AnInvoiceCannotChange (0.00s)
--- PASS: TestAC8ANewYearANewCeiling (0.00s)
ok      example/mutuelle/acceptance    0.002s
```

**C'est fini quand** le parcours principal tourne de bout en bout, et que
les critères du premier lot sont verts.

## Étape 8 — Poser les serrures

**Le but.** Rendre les frontières des étapes 1 et 3 **impossibles à
franchir par mégarde** (leçon 7.5). Trois serrures, de la moins chère à
la plus complète.

**Serrure 1 : `internal/`, tenue par le compilateur.** Un développeur
pressé, dans les adhésions, veut lire le plafond directement dans
l'agrégat des remboursements :

```text
package example/mutuelle/modules/membership
        modules/membership/shortcut.go:3:8: use of internal package example/mutuelle/modules/claims/internal/account not allowed
```

Le programme ne compile pas. Rien à surveiller.

**Serrure 2 : le test d'architecture, qui lit les imports.** `internal/`
ne protège pas les faces publiques : `claims` peut encore importer
`membership`. L'ADR-0002 dit qu'aucun module n'en importe un autre ; un
test le vérifie à chaque `go test` :

```go
// ADR-0002: a module imports no other module; only cmd/ and the acceptance
// tests know them all. The imports are read from the code, at every go test.
func TestNoModuleImportsAnother(t *testing.T) {
    const prefix = "example/mutuelle/modules/"
    err := filepath.WalkDir("modules", func(path string, d fs.DirEntry, err error) error {
        if err != nil || d.IsDir() || !strings.HasSuffix(path, ".go") {
            return err
        }
        f, err := parser.ParseFile(token.NewFileSet(), path, nil, parser.ImportsOnly)
        if err != nil {
            return err
        }
        own := strings.SplitN(filepath.ToSlash(path), "/", 3)[1] // modules/<own>/...
        for _, imp := range f.Imports {
            p, _ := strconv.Unquote(imp.Path.Value)
            if !strings.HasPrefix(p, prefix) {
                continue
            }
            if other := strings.SplitN(strings.TrimPrefix(p, prefix), "/", 2)[0]; other != own {
                t.Errorf("%s: module %s imports module %s", path, own, other)
            }
        }
        return nil
    })
    if err != nil {
        t.Fatal(err)
    }
}
```

Le raccourci « `claims` importe `membership` pour lire la carence » :

```text
--- FAIL: TestNoModuleImportsAnother (0.00s)
    arch_test.go:32: modules/claims/shortcut.go: module claims imports module membership
FAIL
```

**Serrure 3 : un schéma et un rôle par module, en base.** Elle arrive
avec l'adaptateur PostgreSQL : le rôle de `claims` est le seul à pouvoir
lire les factures, ce qui sert aussi le scénario de confidentialité
(ADR-0003). La leçon 7.5 en montre la mise en place et le refus
(`permission denied for schema`).

**C'est fini quand** chaque frontière de l'étape 1 est tenue par au moins
une serrure qui échoue **à la compilation ou dans la CI**.

## Étape 9 — Doser, mesurer, et prévoir la suite

**Doser l'architecture, module par module** (leçon 7.4). Les trois
modules n'ont pas reçu la même structure, et c'est voulu :

| Module | Ce qu'il a | Pourquoi |
|---|---|---|
| `claims` | agrégat caché, ports, faux fidèle, contrat | le cœur : l'argent commun, des règles votées qui changent chaque année |
| `membership` | un type direct, une méthode `Covered` | peu de règles pour l'instant ; il grandira avec la suspension (R6) |
| `payouts` | un journal en mémoire | générique ; la couche anti-corruption de l'opérateur viendra avec le vrai branchement (leçon 7.2) |

La règle commune à tous, elle, ne se dose pas : aucun module n'importe un
autre, et les dépendances pointent vers le domaine.

**Mesurer ce que les tests verrouillent.** Une campagne introduit une
erreur à la fois dans le squelette. Avec les seuls critères d'acceptation
et les tests de l'agrégat :

```text
arrondi au plus proche           tuee
plafond non appliqué             tuee
plafond atteint accepté          tuee
carence de 2 mois                tuee
carence comptée du jour          tuee
le 1er jour exclu                tuee
plafond sur toute la vie         tuee
seconde demande payée à 0        tuee
autre montant accepté            tuee
non couvert accepté              tuee
rien envoyé                      tuee
version jamais vérifiée          SURVIT
faux sans copie                  SURVIT
11/13 tuees
```

Les critères du niveau 4 tuent **toutes** les erreurs de règles. Les deux
survivantes sont dans l'adaptateur en mémoire : un faux qui ne vérifie pas
la version, un faux qui rend l'original au lieu d'une copie. Aucun
critère ne peut les voir, parce que les critères ne font jamais deux
choses en même temps. C'est exactement le rôle du **test de contrat** de
l'étape 6. Avec lui :

```text
version jamais vérifiée          tuee
faux sans copie                  tuee
13/13 tuees
```

Chaque sorte de test a son travail : les critères vérifient les règles
du métier, le contrat vérifie la fidélité des adaptateurs, le test
d'architecture vérifie les frontières.

**La suite, dans l'ordre.**

1. **L'adaptateur PostgreSQL** du compte annuel, qui passe le même
   contrat, avec la version dans le `WHERE` (leçon 5.3), et un schéma et
   un rôle pour `claims` (serrure 3).
2. **La couche anti-corruption** de l'opérateur Mobile Money dans
   `payouts/internal/`, qui refuse tout statut inconnu (leçon 7.2).
3. **Le journal des consultations** (ADR-0003), et sa *fitness function* :
   aucune lecture d'une facture sans ligne de journal.
4. **Un envoi rejouable** : ce qui est enregistré mais pas encore envoyé
   doit l'être plus tard, même après un redémarrage. Le niveau 8 le
   construit avec une boîte d'envoi (*outbox*).
5. **La suspension (R6)** dans `membership`, qui grandit : peut-être un
   agrégat à son tour.

**Quand extraire un module en service ?** Pas maintenant. Les signaux à
surveiller (leçon 7.6) : une deuxième équipe qui veut livrer `payouts` à
son rythme, une obligation légale d'héberger les données de santé
ailleurs, une charge qui n'a plus rien à voir. Le jour venu, les
frontières sont déjà tenues, les appels déjà regroupés, et l'extraction se
fait en ombre, par étapes.

## La première semaine, jour par jour

| Jour | Travail | Résultat visible |
|---|---|---|
| 1 | étapes 0 à 3 : relire le dossier, tracer les contextes, écrire l'ADR-0002, poser le squelette | un dépôt qui compile, des dossiers vides, un ADR |
| 2 | étape 4 : l'agrégat du cœur et ses tests | les règles R3 à R7 vertes, sans base |
| 3 | étapes 5 et 6 : les ports, le service, le faux, le contrat | le cas « se faire rembourser » testé en mémoire |
| 4 | étapes 7 et 8 : `main`, le pilote, les critères, les serrures | les 8 critères verts, un raccourci refusé |
| 5 | étape 9 : la campagne, la démonstration à la coordinatrice | 13/13, et une démonstration de bout en bout |

Le vendredi, la coordinatrice voit une facture remboursée de bout en
bout. Ce n'est pas encore une application : il manque la base, l'écran,
l'opérateur. Mais chaque règle qu'elle a votée est déjà vérifiée, et
chaque morceau qui manque a sa place.

## Les erreurs qui reviennent

### « On commence par la base et les écrans, les règles viendront »

Les règles viennent alors se loger où elles peuvent : dans les
gestionnaires HTTP, dans les requêtes SQL, dans le JavaScript de l'écran.
Le deuxième canal les réécrit (leçon 7.1). Commencer par l'agrégat, c'est
donner aux règles une adresse avant que le reste n'arrive.

### « On fait des microservices, c'est plus propre »

Trois services pour la mutuelle, c'est trois déploiements, des appels
réseau qui peuvent ne pas répondre, et des frontières qu'on ne pourra plus
déplacer à bas prix, au moment même où l'on se trompe le plus sur elles.
Les frontières propres, le monolithe modulaire les donne déjà.

### « Tous les modules suivent la même architecture, pour la cohérence »

`membership` avec des cercles, des structures de frontière et six copies
de champ protégerait une comparaison de dates. La cohérence qui compte est
celle de la règle des dépendances (leçon 7.4).

### « Les faux, c'est pour aller vite ; on testera sur la vraie base plus tard »

Sans contrat, deux erreurs de stockage sur treize passaient tous les
tests. Le contrat s'écrit **avec** le faux, et le vrai adaptateur devra le
passer le jour où il arrive.

## Le réflexe à installer

Au premier jour d'un nouveau projet :

1. Ouvre le dossier d'analyse, et dis où ira chacun de ses livrables.
2. Trace les contextes autour des mots et des règles ; classe-les.
3. Un monolithe modulaire, sauf raison écrite ; un ADR.
4. Le squelette : `modules/<contexte>/` avec `internal/`, `cmd/`,
   `acceptance/`.
5. L'agrégat du cœur et ses tests, avant toute technologie.
6. Les ports déclarés par celui qui en a besoin ; un faux et son contrat.
7. `main` branche tout ; les critères d'acceptation passent de bout en
   bout.
8. Les serrures : `internal/`, le test d'architecture, puis un rôle par
   module en base.
9. Une campagne pour savoir ce que les tests verrouillent, et un plan
   pour la suite.

## Sources

Ce guide ordonne les outils des leçons 7.1 à 7.6, dont les sources
s'appliquent. Les plus utiles pour démarrer :

- Martin Fowler, [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
  — commencer par un monolithe, même quand on prévoit des services
  (étape 2).
- Eric Evans, [*Domain-Driven Design Reference*](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf),
  2015 — les contextes délimités, le domaine cœur et les sous-domaines
  génériques (étape 1), les agrégats (étape 4).
- Alistair Cockburn, [Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/)
  — les ports et les adaptateurs (étapes 5 à 7).
- The Go Authors, [Organizing a Go module](https://go.dev/doc/modules/layout) :
  « *It's recommended to keep packages in internal as much as possible* »
  (étape 3) ; et la [documentation de la commande `go`](https://pkg.go.dev/cmd/go),
  pour la règle des répertoires `internal` (étape 8).
- Martin Fowler, [MicroservicePremium](https://martinfowler.com/bliki/MicroservicePremium.html)
  — le prix des services, et quand il vaut la peine (étape 9).

---

⬅️ Avant : le [guide du niveau 4](../../04-analyse/cours/guide-analyser-un-projet-nouveau.md),
qui produit le dossier d'analyse de la mutuelle.
