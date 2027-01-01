# Guide — Les 23 patterns du Gang of Four, traduits en Go

Ce guide complète les six leçons du niveau 3, qui étudient en détail les
patterns les plus fréquents. Il passe en revue **tout** le catalogue de
1994, pour deux usages : reconnaître un pattern dans du code ou un document
existant, et savoir ce qu'il devient en Go. Il n'a pas d'exercices.

## L'essentiel en deux minutes

**Le problème, en une phrase.** Le catalogue a été écrit pour des langages
à classes ; recopié tel quel en Go, il produit beaucoup de types pour peu
d'effet.

**L'image.** Un livre de recettes venu d'un pays où l'on cuisine au gaz. Les
plats restent bons ; les temps et les ustensiles changent. Certaines
recettes (« comment garder la flamme allumée ») n'ont plus d'objet.

**Les règles à retenir.**

1. Un pattern se reconnaît à son **problème**, pas à la forme de son code.
   Décorateur et proxy s'écrivent pareil.
2. Trois familles : **création** (comment naît un objet), **structure**
   (comment on assemble), **comportement** (comment on se répartit le
   travail).
3. En Go, beaucoup se réduisent à une fonction, une petite interface ou un
   `range`. C'est une réussite, pas un manque.
4. Cherche d'abord dans la bibliothèque standard : presque tous y sont, et
   bien écrits.
5. Un pattern qu'on ne sait pas justifier par un **changement déjà arrivé**
   attendra.

---

## 1. Le catalogue en un coup d'œil

« Forme en Go » résume ce que le pattern devient. La dernière colonne dit
où le voir dans la bibliothèque standard, ou dans ce cours.

### Création

| Pattern | Le problème | Forme en Go | Où le voir |
|---|---|---|---|
| Fabrique abstraite | créer une **famille** d'objets qui vont ensemble | une fonction qui rend la famille | leçon 3.6 |
| Monteur (*Builder*) | construire par étapes | `Builder`, ou options fonctionnelles | `strings.Builder`, leçon 3.2 |
| Méthode de fabrique | laisser une variante décider **quel** objet créer | une fonction en champ ou en paramètre | §2.1 |
| Prototype | créer en **copiant** un modèle | une méthode `Clone` | `http.Request.Clone`, §2.2 |
| Singleton | une seule instance | `main` la crée et la passe ; `sync.OnceValue` si elle doit être paresseuse | leçon 3.6 |

### Structure

| Pattern | Le problème | Forme en Go | Où le voir |
|---|---|---|---|
| Adaptateur | deux interfaces qui ne s'accordent pas | un type qui traduit | `http.HandlerFunc`, leçon 3.3 |
| Pont (*Bridge*) | deux choses varient **indépendamment** | un champ d'interface | `slog.Logger` et `slog.Handler`, §3.1 |
| Composite | traiter un élément et un groupe **pareillement** | un slice d'interface qui satisfait l'interface | `io.MultiWriter`, §3.2 |
| Décorateur | ajouter un comportement autour | une enveloppe | `bufio.Reader`, leçon 3.3 |
| Façade | une porte simple devant un sous-système | une fonction ou un petit type | `http.ListenAndServe`, §3.3 |
| Poids-mouche | des milliers d'objets identiques en mémoire | partager les valeurs | `unique.Make`, §3.4 |
| Proxy | contrôler l'accès | une enveloppe qui décide | `httputil.ReverseProxy`, leçon 3.3 |

### Comportement

| Pattern | Le problème | Forme en Go | Où le voir |
|---|---|---|---|
| Chaîne de responsabilité | plusieurs candidats, le premier qui sait répond | un slice de fonctions | §4.1 |
| Commande | transformer une demande en donnée | une structure avec une clé | leçon 3.5 |
| Interpréteur | évaluer un petit langage | un arbre d'interfaces | `text/template`, `regexp`, §4.2 |
| Itérateur | parcourir sans montrer la structure | `iter.Seq` et `range` | `maps.Keys`, §4.3 |
| Médiateur | beaucoup d'objets qui se parlent tous | un coordinateur | §4.4 |
| Mémento | sauver et restaurer un état | une valeur copiée, opaque | §4.5 |
| Observateur | prévenir sans connaître | un bus, un canal | leçon 3.4 |
| État | un comportement qui dépend de l'état | une table, parfois une interface | leçon 3.5 |
| Stratégie | une règle interchangeable | une fonction ou une interface | `slices.SortFunc`, leçon 3.1 |
| Patron de méthode | un squelette fixe, des étapes variables | une fonction qui reçoit les étapes | `sort.Sort`, leçon 3.1 |
| Visiteur | ajouter des opérations sur une structure stable | `switch` sur le type, ou une fonction | `ast.Inspect`, §4.6 |

La suite développe les douze patterns que les leçons n'ont pas traités.
Chaque extrait compile seul.

## 2. Création

### 2.1 La méthode de fabrique

**Le problème.** Un algorithme a besoin de créer un objet, mais seule la
variante sait lequel. Dans le livre, une sous-classe redéfinit la méthode
qui crée. Go n'a pas de sous-classe : la création devient une **fonction
qu'on passe**.

```go
package export

import (
    "fmt"
    "io"
)

// Importer reads files. open is the factory: it decides what "a source" is.
type Importer struct {
    open func(name string) (io.ReadCloser, error)
}

// NewImporter receives the factory.
func NewImporter(open func(string) (io.ReadCloser, error)) *Importer {
    return &Importer{open: open}
}

// Size never knows if the source is a file, a bucket or a test string.
func (i *Importer) Size(name string) (int64, error) {
    src, err := i.open(name)
    if err != nil {
        return 0, fmt.Errorf("open %s: %w", name, err)
    }
    defer src.Close()
    return io.Copy(io.Discard, src)
}
```

**À ne pas faire.** Une interface `SourceFactory` à une méthode, quand
personne ne lui demandera jamais rien d'autre.

### 2.2 Le prototype

**Le problème.** Partir d'un modèle déjà réglé, et n'en changer qu'un
détail. Le danger est la copie **superficielle** : en Go, copier une
structure copie ses champs, mais un slice ou une map copiés désignent
toujours les mêmes données (leçon 1.1).

```go
package campaign

import "slices"

// Mail is a template for a campaign.
type Mail struct {
    Subject string
    Tags    []string
}

// Clone returns an independent copy: the tags are copied too.
func (m Mail) Clone() Mail {
    m.Tags = slices.Clone(m.Tags)
    return m
}
```

**Le point à vérifier.** Un test modifie la copie et regarde que l'original
n'a pas bougé. Dans la bibliothèque standard, `http.Request.Clone` fait une
copie profonde, **sauf** du corps : sa documentation le précise, et c'est
exactement le genre d'exception qu'un `Clone` doit annoncer.

## 3. Structure

### 3.1 Le pont

**Le problème.** Deux choses varient chacune de leur côté : **quoi** dire
(une alerte, un rapport) et **par où** (SMS, courriel). Avec un type par
combinaison, trois messages et quatre canaux font douze types. Avec un
pont, sept.

```go
package notice

import "fmt"

// Channel is one side: how a text leaves.
type Channel interface{ Send(to, text string) error }

// Alert is the other side: what is said. It holds a channel.
type Alert struct {
    Via   Channel
    Level string
}

// Raise builds the text; the channel carries it.
func (a Alert) Raise(to, what string) error {
    return a.Via.Send(to, fmt.Sprintf("[%s] %s", a.Level, what))
}

// Report is a second kind of message. It works with every channel.
type Report struct{ Via Channel }

// Publish sends a count.
func (r Report) Publish(to string, done int) error {
    return r.Via.Send(to, fmt.Sprintf("%d tasks done", done))
}
```

**Dans la bibliothèque standard.** `slog.Logger` offre les méthodes qu'on
appelle ; `slog.Handler` décide du format et de la destination. Les deux
évoluent séparément.

### 3.2 Le composite

**Le problème.** Un dossier contient des fichiers **et** des dossiers, et
l'appelant veut la taille sans se demander lequel il tient.

```go
package files

// Node is a file or a folder.
type Node interface{ Size() int64 }

// File is a leaf.
type File int64

// Size is the size of the file.
func (f File) Size() int64 { return int64(f) }

// Folder is a group of nodes, and a node itself.
type Folder []Node

// Size adds up what is inside, at any depth.
func (f Folder) Size() int64 {
    var total int64
    for _, n := range f {
        total += n.Size()
    }
    return total
}
```

`Folder{File(10), Folder{File(5), File(7)}}.Size()` vaut 22.

**Le piège.** Une structure qui se contient elle-même. Si l'arbre vient de
données extérieures, limite la profondeur.

### 3.3 La façade

**Le problème.** Un sous-système demande cinq appels dans le bon ordre, et
presque tout le monde veut la même chose.

```go
package media

import "fmt"

type decoder struct{}

func (decoder) decode(raw []byte) ([]byte, error) { return raw, nil }

type resizer struct{}

func (resizer) fit(img []byte, width int) []byte { return img[:min(len(img), width)] }

type store struct{ saved map[string][]byte }

func (s store) put(name string, img []byte) { s.saved[name] = img }

// Library is the simple door. The three parts stay available inside.
type Library struct {
    dec decoder
    res resizer
    sto store
}

// NewLibrary builds the parts.
func NewLibrary() *Library { return &Library{sto: store{saved: map[string][]byte{}}} }

// AddThumbnail is what nearly everybody wants, in the right order.
func (l *Library) AddThumbnail(name string, raw []byte) error {
    img, err := l.dec.decode(raw)
    if err != nil {
        return fmt.Errorf("thumbnail %s: %w", name, err)
    }
    l.sto.put(name, l.res.fit(img, 200))
    return nil
}
```

**La frontière avec l'adaptateur.** L'adaptateur **change** une interface
pour satisfaire quelqu'un ; la façade en **invente** une plus simple.

**Le piège.** La façade où tout s'accumule. Quand elle a vingt méthodes,
elle n'est plus une porte : c'est le bâtiment.

### 3.4 Le poids-mouche

**Le problème.** Un million de lignes portent le même nom de ville. Autant
de textes identiques en mémoire. On **partage** la partie commune.

Depuis Go 1.23, le paquet `unique` le fait :

```go
package census

import "unique"

// Person shares its city with everyone who lives there.
type Person struct {
    Name string
    City unique.Handle[string]
}

// New interns the city: equal names give the same handle.
func New(name, city string) Person {
    return Person{Name: name, City: unique.Make(city)}
}

// Neighbors compares two handles, not two texts.
func Neighbors(a, b Person) bool { return a.City == b.City }
```

**La condition.** La partie partagée est **immuable**. Si l'un pouvait la
modifier, il la modifierait pour tous.

**Avant de l'employer.** Mesure la mémoire (`go tool pprof`). C'est une
optimisation, pas une façon de concevoir.

## 4. Comportement

### 4.1 La chaîne de responsabilité

**Le problème.** Une demande de remboursement peut être traitée par
l'agent, par son responsable ou par la direction. Le **premier qui a le
droit** répond, et l'appelant ne sait pas lequel.

```go
package refund

import "errors"

// ErrNobody is returned when the whole chain passes.
var ErrNobody = errors.New("nobody can approve")

// Approver returns its name, or false to pass the request on.
type Approver func(amount int64) (who string, ok bool)

// UpTo builds an approver with a limit.
func UpTo(who string, limit int64) Approver {
    return func(amount int64) (string, bool) { return who, amount <= limit }
}

// Decide asks each one in order.
func Decide(chain []Approver, amount int64) (string, error) {
    for _, ask := range chain {
        if who, ok := ask(amount); ok {
            return who, nil
        }
    }
    return "", ErrNobody
}
```

**La différence avec le décorateur.** Dans une chaîne, un seul traite et les
suivants ne voient rien. Dans une pile de décorateurs, tous participent.

**Le piège.** Oublier le cas où personne ne répond. Ici il a un nom :
`ErrNobody`.

### 4.2 L'interpréteur

**Le problème.** Des règles écrites par des gens du métier (« membre
**et** plus de 3 mois ») doivent être évaluées sans redéployer. Chaque
sorte d'expression devient un type, et l'arbre s'évalue lui-même.

```go
package rules

// Facts are what we know about a member.
type Facts map[string]int

// Expr is one node of the rule.
type Expr interface{ Eval(Facts) bool }

// AtLeast compares one fact with a number.
type AtLeast struct {
    Fact string
    Min  int
}

// Eval reads the fact; an unknown fact counts as zero.
func (e AtLeast) Eval(f Facts) bool { return f[e.Fact] >= e.Min }

// And is true when both sides are.
type And struct{ Left, Right Expr }

// Eval evaluates the right side only when the left one is true.
func (e And) Eval(f Facts) bool { return e.Left.Eval(f) && e.Right.Eval(f) }

// Not reverses a rule.
type Not struct{ Of Expr }

// Eval reverses.
func (e Not) Eval(f Facts) bool { return !e.Of.Eval(f) }
```

C'est un composite dont les nœuds savent s'évaluer.

**Avant de l'employer.** Inventer un langage engage pour longtemps : il
faudra le lire depuis un texte, le documenter et expliquer ses erreurs.
Trois règles qui changent une fois par an sont mieux en Go, dans une
fonction testée.

### 4.3 L'itérateur

**Le problème.** Laisser parcourir une collection sans montrer comment elle
est rangée. Depuis Go 1.23, c'est dans le langage : une fonction de type
`iter.Seq[V]` se parcourt avec `range`.

```go
package history

import "iter"

// Log keeps entries; how is nobody's business.
type Log struct{ entries []string }

// Add appends an entry.
func (l *Log) Add(e string) { l.entries = append(l.entries, e) }

// Latest walks from the newest to the oldest.
func (l *Log) Latest() iter.Seq[string] {
    return func(yield func(string) bool) {
        for i := len(l.entries) - 1; i >= 0; i-- {
            if !yield(l.entries[i]) {
                return // the caller wrote break
            }
        }
    }
}
```

L'appelant écrit `for e := range log.Latest() { … }`.

**Le piège.** Ignorer la valeur rendue par `yield`. Si l'appelant sort de la
boucle et que l'itérateur continue, le programme panique.

**Et les erreurs ?** Un parcours qui peut échouer (une base, un réseau) doit
le dire : `iter.Seq2[T, error]`, ou une méthode `Err()` à consulter après la
boucle, comme `sql.Rows`.

### 4.4 Le médiateur

**Le problème.** Six écrans qui se préviennent tous deux à deux font quinze
liaisons. Un coordinateur en fait six.

```go
package crossing

import "errors"

// ErrBusy means another train holds the track.
var ErrBusy = errors.New("track is busy")

// Signalman knows the rule. Trains know the signalman, never each other.
type Signalman struct{ holder string }

// Enter gives the track to one train at a time.
func (s *Signalman) Enter(train string) error {
    if s.holder != "" && s.holder != train {
        return ErrBusy
    }
    s.holder = train
    return nil
}

// Leave frees the track if this train holds it.
func (s *Signalman) Leave(train string) {
    if s.holder == train {
        s.holder = ""
    }
}
```

**La différence avec l'observateur.** Un bus transmet sans comprendre ; un
médiateur **connaît la règle** et décide.

**Le piège.** Toute la logique finit dans le médiateur. Limite-le à la
**coordination** ; les règles propres à chaque participant restent chez
lui.

### 4.5 Le mémento

**Le problème.** Permettre d'annuler, sans exposer l'intérieur de l'objet.
L'objet rend un instantané **opaque** que lui seul sait relire.

```go
package editor

// Editor holds a text.
type Editor struct{ text string }

// Snapshot can be kept and given back; its content is not readable outside.
type Snapshot struct{ text string }

// Type appends to the text.
func (e *Editor) Type(s string) { e.text += s }

// Save returns the present state.
func (e *Editor) Save() Snapshot { return Snapshot{e.text} }

// Restore goes back to a saved state.
func (e *Editor) Restore(s Snapshot) { e.text = s.text }

// Text returns the present text.
func (e *Editor) Text() string { return e.text }
```

En Go, la copie d'une structure suffit souvent. Dès qu'elle contient un
slice, une map ou un pointeur, il faut une vraie copie (§2.2).

**Sa limite.** Un mémento annule ce qui est **en mémoire**. Un courriel
envoyé ne se dé-envoie pas : il faut une compensation (leçon 3.5).

### 4.6 Le visiteur

**Le problème.** Une structure **stable** (les sortes de documents ne
changent plus), et des opérations qui s'ajoutent sans cesse : taille,
export, impression. C'est l'axe « opérations » de la leçon 2.2.

Dans le livre, chaque nœud a une méthode `Accept(visitor)`. En Go, un
`switch` sur le type dit la même chose plus directement :

```go
package document

import "fmt"

// Block is a closed set: only this package can add a kind.
type Block interface{ block() }

// Title and Image are the two kinds.
type (
    Title struct{ Text string }
    Image struct{ URL, Alt string }
)

func (Title) block() {}
func (Image) block() {}

// Plain is one operation. A new operation is a new function: no type changes.
func Plain(b Block) (string, error) {
    switch v := b.(type) {
    case Title:
        return v.Text, nil
    case Image:
        return v.Alt, nil
    default:
        return "", fmt.Errorf("plain: unknown block %T", b)
    }
}
```

**Le manque.** Le compilateur ne vérifie pas que tous les cas sont traités.
La leçon 2.2 compense par un test d'exhaustivité.

**Dans la bibliothèque standard.** `go/ast` propose les deux formes :
`ast.Walk` avec une interface `Visitor`, et `ast.Inspect`, qui prend une
simple fonction. La seconde suffit presque toujours.

## 5. Ceux que l'on confond

| On hésite entre | La question qui tranche |
|---|---|
| décorateur / proxy | l'appel passe-t-il **toujours** ? oui : décorateur |
| adaptateur / façade | l'interface visée **existait**-elle déjà ? oui : adaptateur |
| adaptateur / pont | répare-t-on **après coup**, ou sépare-t-on **dès le départ** ? après coup : adaptateur |
| stratégie / état | l'objet change-t-il de comportement **tout seul**, selon son histoire ? oui : état |
| stratégie / commande | décrit-on **comment** faire, ou **quoi** faire ? comment : stratégie |
| observateur / médiateur | celui du milieu **connaît-il la règle** ? oui : médiateur |
| fabrique / monteur | choisit-on **quel** type, ou assemble-t-on **par étapes** ? quel : fabrique |

## 6. Choisir, sans partir du nom

1. **Écris le changement** qui fait mal, avec sa date : « le 12 mars, on a
   ajouté un canal et modifié sept fichiers ».
2. **Nomme ce qui varie** en deux mots : « le canal ».
3. **Écris la solution la plus simple** en Go : une fonction, une map, une
   petite interface.
4. **Rejoue le changement** : combien de fichiers maintenant ?
5. **Cherche le nom** dans le tableau du §1, et écris-le dans le
   commentaire du type. Le nom sert au prochain lecteur, pas à la décision.

S'il n'y a rien à écrire à l'étape 1, il n'y a pas de pattern à poser.

## Sources

- Gamma, Helm, Johnson, Vlissides, *Design Patterns: Elements of Reusable
  Object-Oriented Software*, Addison-Wesley, 1994 — le catalogue, et ses
  trois familles.
- Documentation de la bibliothèque standard :
  [`iter`](https://pkg.go.dev/iter), [`unique`](https://pkg.go.dev/unique),
  [`go/ast`](https://pkg.go.dev/go/ast),
  [`log/slog`](https://pkg.go.dev/log/slog),
  [`http.Request.Clone`](https://pkg.go.dev/net/http#Request.Clone),
  [`io.MultiWriter`](https://pkg.go.dev/io#MultiWriter).
- Blog Go, [Range Over Function Types](https://go.dev/blog/range-functions),
  2024 — les itérateurs et le rôle de `yield`.
- Blog Go, [New unique package](https://go.dev/blog/unique), 2024 —
  l'internement de valeurs.
