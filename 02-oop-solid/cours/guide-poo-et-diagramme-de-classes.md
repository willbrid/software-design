# Guide — La POO en Go, et le diagramme de classes qui la dessine

Ce guide complète les six leçons du niveau 2. Il n'a pas d'exercices. Il
sert dans deux situations : lire un document de conception écrit pour un
langage à classes, et dessiner la structure d'un programme Go pour en
discuter.

## L'essentiel en deux minutes

**Le problème, en une phrase.** Presque tous les livres de conception
parlent de classes, d'héritage et de diagrammes UML, et Go n'a pas de
classes : il faut savoir traduire, dans les deux sens.

**L'image.** Un plan de maison dessiné pour la brique, sur un chantier en
bois. Les pièces, les portes et la circulation restent valables. La façon
de monter les murs, non. Celui qui pose des briques en bois parce que le
plan en montre a suivi le dessin et pas l'intention.

**Les règles à retenir.**

1. La POO repose sur quatre idées : encapsulation, abstraction,
   polymorphisme, héritage. Go offre les trois premières, et remplace la
   quatrième par la composition.
2. Un diagramme de classes montre des **types et leurs relations**. Il ne
   dit rien de l'ordre des appels.
3. Cinq relations suffisent : dépendance, association, composition,
   réalisation, et généralisation (qu'on ne dessine presque jamais pour du
   Go).
4. Un trait qu'on ne sait pas justifier par une ligne de code est un trait
   à effacer.
5. Dessine **ce qui fait débat**, pas tout le paquet.

---

## 1. Les quatre idées de la POO, et leur forme en Go

La FAQ de Go répond à la question « Is Go an object-oriented language? » par
« Yes and no » : le langage a des types et des méthodes, et permet un style
orienté objet, mais « there is no type hierarchy ».

| L'idée | Ce qu'elle veut dire | En Java ou C# | En Go | Leçon |
|---|---|---|---|---|
| **Encapsulation** | l'état n'est modifié que par du code qui garde les règles | `private` sur un champ | un nom en minuscule, protégé par le **paquet** | 2.1, 7.1 |
| **Abstraction** | on se sert d'une chose sans savoir comment elle marche | interface, classe abstraite | une interface, souvent petite, ou une fonction | 1.4 |
| **Polymorphisme** | un même appel, plusieurs comportements | redéfinition, interface | interface, générique, fonction | 2.2 |
| **Héritage** | un type reprend un autre et le spécialise | `extends` | n'existe pas : composition, incorporation, interfaces | 2.3 |

**La différence qui surprend le plus : l'unité de protection.** En Java, un
champ `private` est caché aux autres **classes**. En Go, un nom en minuscule
est caché aux autres **paquets** : deux types du même paquet voient tout
l'un de l'autre. La conséquence est concrète. Pour protéger un invariant,
il faut parfois donner au type **son propre paquet**.

### Le vocabulaire, traduit

| On lit | On écrit en Go |
|---|---|
| classe | `type T struct { … }` et ses méthodes |
| attribut | champ |
| méthode d'instance | fonction avec receveur : `func (t *T) M()` |
| méthode statique | fonction du paquet |
| attribut statique | variable de paquet (à éviter, leçon 3.6) |
| constructeur | fonction `NewT(…) (*T, error)` |
| classe abstraite | une interface **et** une fonction qui reçoit ce qui varie |
| `implements` | rien ; au besoin `var _ I = T{}` pour le vérifier |
| exception | valeur `error` (leçon 1.5) |

## 2. L'exemple : un atelier de réparation de vélos

Le guide dessine ce code. Il compile tel quel.

```go
// Package workshop repairs bicycles.
package workshop

import (
    "context"
    "errors"
    "fmt"
    "time"
)

// ErrNoWork is returned when an order is closed without any line.
var ErrNoWork = errors.New("no work recorded")

// Customer exists with or without repair orders.
type Customer struct {
    Name  string
    Phone string
}

// Line is one piece of work. It has no meaning outside its order.
type Line struct {
    label string
    price int64
}

// Order is one repair order.
type Order struct {
    number   string
    customer *Customer
    lines    []Line
    closedAt time.Time
}

// NewOrder opens an order for a customer.
func NewOrder(number string, c *Customer) *Order {
    return &Order{number: number, customer: c}
}

// Add records one piece of work.
func (o *Order) Add(label string, price int64) {
    o.lines = append(o.lines, Line{label: label, price: price})
}

// Total adds up the lines.
func (o *Order) Total() int64 {
    var t int64
    for _, l := range o.lines {
        t += l.price
    }
    return t
}

// Notifier tells a customer something.
type Notifier interface {
    Notify(ctx context.Context, phone, text string) error
}

// Desk closes orders.
type Desk struct {
    notifier Notifier
}

// NewDesk builds a desk with its notifier.
func NewDesk(n Notifier) *Desk { return &Desk{notifier: n} }

// Close closes the order, then tells the customer. When the message fails,
// the order stays closed and the error says so.
func (d *Desk) Close(ctx context.Context, o *Order, now time.Time) error {
    if len(o.lines) == 0 {
        return fmt.Errorf("close %s: %w", o.number, ErrNoWork)
    }
    o.closedAt = now
    text := fmt.Sprintf("bike ready, %d FCFA", o.Total())
    if err := d.notifier.Notify(ctx, o.customer.Phone, text); err != nil {
        return fmt.Errorf("order %s closed, customer not notified: %w", o.number, err)
    }
    return nil
}

// SMS is one way to notify.
type SMS struct{ Sender string }

// Notify would call the operator; here it only checks the context.
func (s SMS) Notify(ctx context.Context, phone, text string) error { return ctx.Err() }
```

## 3. Le diagramme de classes

```mermaid
classDiagram
    direction LR
    class Customer {
        +Name string
        +Phone string
    }
    class Order {
        -number string
        -closedAt time.Time
        +Add(label, price)
        +Total() int64
    }
    class Line {
        -label string
        -price int64
    }
    class Desk {
        +Close(ctx, order, now) error
    }
    class Notifier {
        <<interface>>
        +Notify(ctx, phone, text) error
    }
    class SMS {
        +Sender string
        +Notify(ctx, phone, text) error
    }
    Order "1" *-- "0..*" Line : contient
    Order "0..*" --> "1" Customer : pour
    Desk --> "1" Notifier : prévient par
    Desk ..> Order : clôture
    Notifier <|.. SMS
```

### Lire une boîte

Trois étages : le nom, les attributs, les opérations. Le signe devant
chaque ligne donne la visibilité.

| Signe | En UML | En Go |
|---|---|---|
| `+` | public | nom en majuscule |
| `-` | privé (à la classe) | nom en minuscule — en réalité visible dans tout le paquet |
| `~` | paquet | c'est le sens exact de la minuscule en Go ; on écrit pourtant souvent `-` |
| `#` | protégé (sous-classes) | n'existe pas |

`<<interface>>` est un **stéréotype** : une étiquette qui précise la nature
de la boîte.

### Lire les traits

| Relation | Dessin | Ce qu'elle affirme | La ligne de Go qui la prouve |
|---|---|---|---|
| **Dépendance** | pointillé, flèche ouverte `..>` | A utilise B sans le garder | un paramètre : `Close(ctx, o *Order, …)` |
| **Association** | trait plein, flèche `-->` | A garde un lien vers B | un champ : `customer *Customer` |
| **Composition** | losange plein `*--` | B est une **partie** de A, et disparaît avec lui | un champ possédé : `lines []Line` |
| **Réalisation** | pointillé, triangle `..\|>` | A satisfait l'interface B | les méthodes de `SMS` |
| **Généralisation** | trait plein, triangle `--\|>` | A hérite de B | n'existe pas en Go |

### Association ou composition ?

C'est la question qui revient toujours. La spécification UML donne le
critère : « If a composite object is deleted, all of its part instances that
are objects are deleted with it. » Elle ajoute qu'une partie appartient à
**un seul** tout à la fois.

Applique-le en supprimant l'ordre de réparation :

- ses **lignes** n'ont plus de sens → composition ;
- le **client** existe toujours → association.

Ce critère n'est pas qu'un dessin. Il décide de la suite : `ON DELETE
CASCADE` ou non en base (leçon 5.1), et ce qui appartient à un même agrégat
(leçon 7.1).

### Et le losange vide ?

Le losange vide (`o--`) est l'**agrégation partagée**. La spécification dit
elle-même : « Precise semantics of shared aggregation varies by application
area and modeler. » Autrement dit, deux lecteurs y verront deux choses.
**Évite-le** : une association avec un libellé dit mieux ce que tu penses.

### Lire les multiplicités

Le nombre écrit **près de B** dit combien de B correspondent à **un** A.

| Écrit | Se lit | En Go | En base |
|---|---|---|---|
| `1` | exactement un | champ requis, contrôlé par le constructeur | clé étrangère `NOT NULL` |
| `0..1` | zéro ou un | pointeur qui peut être `nil`, ou `(T, bool)` | clé étrangère qui accepte `NULL` |
| `0..*` | autant qu'on veut | slice | table liée |
| `1..*` | au moins un | slice, **et** une règle à vérifier | rien de simple : à tester |

La dernière ligne mérite l'attention. Dans l'exemple, on peut **ouvrir** un
ordre sans ligne, mais pas le **clôturer** : la multiplicité dessinée est
donc `0..*`, et la règle « au moins une à la clôture » vit dans `Close`. Le
dessin ne sait pas exprimer une règle qui dépend du moment.

## 4. Du diagramme au code, sans se tromper de langage

Un document conçu pour un langage à classes montre souvent ceci : une
classe abstraite, et deux sous-classes.

```mermaid
classDiagram
    class Repair {
        <<abstract>>
        +Run()
        #diagnose()*
        #fix()*
    }
    Repair <|-- BrakeRepair
    Repair <|-- WheelRepair
```

La traduction mot à mot en Go incorpore `Repair` dans `BrakeRepair`, et ne
marche pas : `Repair.Run` n'appellera jamais le `diagnose` de
`BrakeRepair` (leçon 2.3). Il faut traduire l'**intention** : « les étapes
sont fixes, leur contenu varie ».

```go
package repair

import "fmt"

// Steps is what varies.
type Steps interface {
    Diagnose() (fault string, err error)
    Fix(fault string) error
}

// Run is what does not vary. It receives the steps; it inherits nothing.
func Run(s Steps) error {
    fault, err := s.Diagnose()
    if err != nil {
        return fmt.Errorf("diagnose: %w", err)
    }
    if err := s.Fix(fault); err != nil {
        return fmt.Errorf("fix %s: %w", fault, err)
    }
    return nil
}
```

**La méthode, en trois questions**, devant chaque triangle plein d'un
diagramme :

1. Le parent sert-il à être accepté **à la place** des enfants ? → une
   interface.
2. Sert-il à **partager du code** ? → une fonction commune, ou un champ.
3. Le parent **appelle-t-il** ses enfants ? → ce qui varie devient un
   argument, comme `Steps`.

## 5. Du code au diagramme : que dessiner ?

1. **Écris la question** à laquelle le dessin répond : « qui peut modifier
   un ordre ? », « que faut-il pour ajouter WhatsApp ? ». Sans question, pas
   de dessin.
2. **Choisis cinq à neuf types**, pas davantage. Les autres ne répondent
   pas à la question.
3. **N'écris que les membres utiles** à la question. Recopier tous les
   champs refait, en moins bien, ce que `go doc` affiche déjà.
4. **Trace les traits à partir du code** : champ, paramètre, interface.
5. **Relis avec les multiplicités à voix haute** : « un ordre est pour
   exactement un client ; un client a zéro ou plusieurs ordres ».
6. **Date le dessin ou jette-le.** Un diagramme de discussion se jette après
   la réunion. Un diagramme gardé doit être vérifié (leçons 4.4 et 4.5).

## 6. Les erreurs qui reviennent

**Dessiner des classes qui sont des verbes.** `OrderManager`,
`PriceCalculator`, `DataProcessor` sans aucun champ : ce sont des fonctions.
En Go, écris des fonctions.

**Un getter et un setter par champ.** Cela rend public ce qu'on venait de
cacher, avec plus de lignes. Expose des **opérations du métier** (`Add`,
`Close`), pas des champs. En Go, quand un accesseur est utile, on l'appelle
`Number()` et non `GetNumber()`, comme le recommande *Effective Go*.

**Une interface par type, en miroir.** `OrderInterface` au-dessus de
`Order`, avec les mêmes méthodes : le diagramme a deux fois plus de boîtes
et n'apprend rien de plus (leçon 2.5).

**Croire que le diagramme montre le comportement.** Il montre qui connaît
qui. Pour montrer qui appelle qui, et dans quel ordre, il faut un diagramme
de séquence (leçon 4.4).

## Sources

- [FAQ de Go](https://go.dev/doc/faq#Is_Go_an_object-oriented_language),
  « Is Go an object-oriented language? ».
- *Effective Go*, sections [Getters](https://go.dev/doc/effective_go#Getters)
  et [Embedding](https://go.dev/doc/effective_go#embedding).
- OMG, [Unified Modeling Language 2.5.1](https://www.omg.org/spec/UML/2.5.1),
  section *Properties* — la définition de l'agrégation composite, et la
  réserve sur l'agrégation partagée.
- Mermaid, [Class diagrams](https://mermaid.js.org/syntax/classDiagram.html)
  — la notation des relations et de la visibilité.
- Martin Fowler, *UML Distilled*, 3e édition, Addison-Wesley, 2003 —
  UML comme esquisse.
