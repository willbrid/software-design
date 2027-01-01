# Guide — DRY, KISS, YAGNI, Déméter et la dette technique : quand les suivre, quand s'arrêter

Ce guide complète les six leçons du niveau 1. Il n'a pas d'exercices. On y
revient pendant une relecture de code, quand quelqu'un écrit « il faudrait
factoriser » ou « c'est de la dette ».

## L'essentiel en deux minutes

**Le problème, en une phrase.** Ces principes tiennent en quelques lettres, on
les cite donc de mémoire, et l'on finit par les opposer les uns aux autres
sans savoir lequel doit gagner.

**L'image.** Des panneaux sur une route. « Céder le passage » et « 50 »
n'ont pas de contradiction : chacun répond à une situation. Celui qui
roule à 50 au milieu d'un carrefour parce que « c'est la règle » a lu un
panneau et pas la route.

**Les règles à retenir.**

1. **DRY** parle de **connaissance**, pas de texte : une règle du métier
   s'écrit à un seul endroit. Deux bouts de code qui se ressemblent par
   hasard ne sont pas une répétition.
2. **KISS** : à résultat égal, la solution que le prochain lecteur comprend
   le plus vite.
3. **YAGNI** : ne construis pas aujourd'hui une **capacité** dont personne
   n'a besoin aujourd'hui. Rendre le code facile à changer n'est pas
   concerné.
4. **Déméter** : parle à tes voisins directs, pas aux voisins de tes
   voisins.
5. **La dette technique** se paie en intérêts : le temps perdu à **chaque**
   changement. Une dette dans du code qu'on ne touche jamais coûte peu.

---

## 1. DRY — une connaissance, un seul endroit

### Ce que dit le principe

*Don't Repeat Yourself* vient de Andrew Hunt et David Thomas :

> Every piece of knowledge must have a single, unambiguous, authoritative
> representation within a system.

Le mot important est *knowledge*, la **connaissance**. Les auteurs ont
d'ailleurs titré une section de leur chapitre « Not All Code Duplication is
Knowledge Duplication ».

### Exemple : deux fonctions identiques, deux connaissances

```go
package shop

import "errors"

// ErrOutOfRange is returned for a value outside its bounds.
var ErrOutOfRange = errors.New("out of range")

// CheckAge is a legal rule: the law decides.
func CheckAge(n int) error {
    if n < 18 || n > 120 {
        return ErrOutOfRange
    }
    return nil
}

// CheckQuantity is a warehouse rule: the size of a pallet decides.
func CheckQuantity(n int) error {
    if n < 18 || n > 120 {
        return ErrOutOfRange
    }
    return nil
}
```

Le texte est le même, l'acteur ne l'est pas (leçon 1.2). Les réunir dans
un `CheckRange` ferait dépendre la loi de la taille d'une palette. Le jour
où l'entrepôt passe à 144, on ajoute un paramètre, puis un booléen : c'est
la mauvaise abstraction que mesure la leçon 2.6.

### Exemple inverse : deux textes différents, une seule connaissance

Le taux de TVA écrit `1.1925` dans le code Go, `19.25` dans un modèle de
facture et `0.1925` dans un rapport SQL. Aucun outil ne verra de
ressemblance, et c'est pourtant la répétition la plus dangereuse : un
changement de taux oubliera l'un des trois.

### Comment décider

Pose **une** question : « si cette règle change, les deux endroits
doivent-ils changer **ensemble, toujours** ? »

| Réponse | Décision |
|---|---|
| oui, toujours | réunir : c'est une seule connaissance |
| non, ou seulement par hasard | laisser séparé |
| je ne sais pas encore | laisser séparé, et attendre un changement réel |

La troisième ligne est celle qu'on oublie. Séparer deux choses réunies à
tort coûte bien plus cher que réunir deux copies : il faut d'abord
comprendre tous les appelants.

Entre deux modules, le proverbe Go va dans le même sens : « A little
copying is better than a little dependency. »

## 2. KISS — la solution que le prochain lecteur comprend

### Ce que dit le principe

*Keep it simple*. Simple ne veut pas dire court, ni familier, ni naïf :
une solution est simple quand on peut **prédire ce qu'elle fait** sans tenir
beaucoup de choses en tête.

### Exemple

```go
package discount

// Clever is short. Try to say what Clever(true, false) returns.
func Clever(member, sale bool) int {
    return map[bool]int{true: 10}[member] + map[bool]int{true: 5}[sale && !member]
}

// Plain is longer, and answers by reading from top to bottom.
func Plain(member, sale bool) int {
    if member {
        return 10
    }
    if sale {
        return 5
    }
    return 0
}
```

Les deux rendent la même chose pour les quatre combinaisons. La seconde se
lit une fois.

### Une grille qui tranche

Kent Beck a donné quatre règles pour un code simple. Martin Fowler les
rapporte dans cet ordre, qui est un ordre de **priorité** :

1. il passe les tests ;
2. il révèle son intention ;
3. il ne contient pas de duplication ;
4. il a le moins d'éléments possible.

La conséquence est utile en relecture : si supprimer une duplication rend
le code plus difficile à comprendre, la règle 2 l'emporte sur la règle 3.

### Le piège

Confondre **simple** et **simpliste**. Ignorer le cas où le réseau tombe ne
simplifie pas le programme : cela déplace la complexité vers la personne
d'astreinte.

## 3. YAGNI — pas de capacité dont personne n'a besoin

### Ce que dit le principe

*You Aren't Gonna Need It* est une maxime d'Extreme Programming. Une
capacité qu'on **suppose** utile plus tard ne se construit pas maintenant.
Martin Fowler distingue les coûts de cette capacité supposée : la
construire ; retarder ce qui servait tout de suite ; la porter, puisque le
code ajouté complique chaque changement suivant ; et la réparer quand on
découvre qu'on l'avait mal imaginée.

### Exemple

La clinique n'a qu'un moyen de paiement, l'espèce.

| Ce qu'on a envie d'écrire | Ce que ça suppose | Verdict |
|---|---|---|
| `type PaymentProvider interface` avec six méthodes | qu'on devine le deuxième fournisseur | YAGNI |
| un fichier de configuration pour choisir le fournisseur | qu'on en aura deux **en même temps** | YAGNI |
| `func TakeCash(amount int64) error`, isolée dans son paquet | rien | bien : facile à remplacer |
| un test sur le montant encaissé | rien | bien : le changement futur sera sûr |

### Ce que YAGNI ne dit pas

Il ne vise pas ce qui rend le code **facile à modifier** : découpage,
noms, tests. Au contraire : on ne peut se permettre d'attendre que si le
code se change facilement le jour venu.

Il ne vise pas non plus les décisions **chères à changer** : la clé d'une
table, le format d'une API publique, la séparation des données entre
clients. Pour celles-là, réfléchir tôt est rentable (leçon 4.6).

## 4. Déméter — ne parle qu'à tes voisins

### Ce que dit le principe

La *loi de Déméter*, ou principe de la moindre connaissance, a été
proposée en 1987 par Ian Holland à la Northeastern University. Sa devise :
« Only talk to your friends ». Une méthode n'utilise que son propre objet,
ses paramètres, ce qu'elle a créé et ses champs directs. Elle ne traverse
pas un objet pour en atteindre un autre.

### Exemple

```go
package invoice

// City belongs to an address.
type City struct{ TaxPerMille int64 }

// Address belongs to a customer.
type Address struct{ City City }

// Customer belongs to an order.
type Customer struct{ Address Address }

// TaxPerMille answers for the customer; how it is found stays here.
func (c Customer) TaxPerMille() int64 { return c.Address.City.TaxPerMille }

// Order is one order.
type Order struct {
    Customer Customer
    Amount   int64
}

// TaxFar walks through three types. It breaks if any of them changes.
func TaxFar(o Order) int64 {
    return o.Amount * o.Customer.Address.City.TaxPerMille / 1000
}

// TaxNear asks its neighbour.
func TaxNear(o Order) int64 {
    return o.Amount * o.Customer.TaxPerMille() / 1000
}
```

`TaxFar` sait qu'un client **a** une adresse, qui **a** une ville, qui
**porte** le taux. Trois connaissances de structure (leçon 1.3) pour une
multiplication. Dans `TaxNear`, le jour où le taux dépend de la région, un
seul endroit change.

### Ce qu'elle ne dit pas

**Compter les points n'est pas le principe.** Un enchaînement comme
`strings.NewReplacer("a", "b").Replace(s)` ne traverse aucune structure
cachée. De même, parcourir une structure de **données** (un message JSON
décodé, une configuration) est normal : il n'y a pas de comportement à
qui demander.

Le piège inverse est réel : ajouter vingt méthodes de passage à `Customer`
pour respecter la règle à la lettre. Si l'appelant a besoin de beaucoup de
choses de la ville, donne-lui la ville en paramètre.

## 5. Commande ou question : deux sortes de méthodes

Bertrand Meyer a proposé de séparer les méthodes en deux familles : les
**questions** rendent un résultat et ne changent rien d'observable ; les
**commandes** changent l'état et ne rendent rien. C'est la leçon 1.1 dite
autrement : poser une question ne doit pas modifier la réponse.

En Go, on l'assouplit sur deux points :

- une commande rend une `error`, puisqu'elle peut échouer ;
- une commande peut rendre ce qu'elle vient de **créer** (un identifiant).
  `Pop()` sur une pile est l'exemple classique d'exception assumée.

Le signal d'alarme reste le même : une méthode nommée `Get…` ou `Is…` qui
écrit quelque part.

## 6. La dette technique — un emprunt, avec des intérêts

### Ce que c'est

La métaphore est de Ward Cunningham. Fowler la résume ainsi : le surplus
d'effort pour ajouter une fonctionnalité est l'**intérêt** de la dette. Le
travail de remise en ordre est le **principal**.

| | Dans une banque | Dans le code |
|---|---|---|
| le principal | la somme à rembourser | cinq jours pour séparer la facturation de l'envoi |
| l'intérêt | ce qu'on paie chaque mois | deux jours perdus à **chaque** changement de tarif |
| la bonne question | combien me coûte ce prêt ? | combien de fois ce code change-t-il ? |

**Une dette dans un code que personne ne modifie ne coûte presque rien.**
C'est pourquoi « réécrire le vieux module » n'est pas une bonne raison en
soi.

### Les quatre sortes de dette

Le quadrant de Fowler croise deux questions : était-ce **délibéré** ?
était-ce **prudent** ?

| | Imprudente | Prudente |
|---|---|---|
| **Délibérée** | « pas le temps de concevoir » | « on livre ainsi, et l'on sait ce qu'il faudra reprendre » |
| **Involontaire** | « c'est quoi, une couche ? » | « maintenant, on sait comment on aurait dû faire » |

Seule la dette délibérée et prudente est un vrai emprunt. La dernière case
est inévitable : on comprend un métier en construisant.

### Comment la tenir à jour

Une dette qui n'est pas écrite n'est pas un emprunt, c'est un oubli. Une
ligne par dette suffit :

```text
Quoi      la remise est recopiée dans l'export comptable
Pourquoi  livraison du 1er mars ; export demandé la veille
Intérêt   environ une demi-journée à chaque changement de remise (3 en 2026)
Principal deux jours : extraire le paquet discount
Signal    on rembourse au prochain changement de remise, avant de le faire
```

La ligne « Signal » est la plus importante. Elle transforme « un jour »
en un événement précis. Et rembourser **juste avant** de modifier le code
concerné garantit de ne payer que les dettes qui coûtent.

### Le piège

Appeler « dette » tout code qu'on n'aime pas. Si personne ne sait dire quel
changement il ralentit, c'est une affaire de goût.

## 7. Quand deux principes se contredisent

| La situation | Les principes en présence | Ce qui tranche |
|---|---|---|
| deux copies se ressemblent, une seule a évolué | DRY contre KISS | l'acteur : s'il diffère, garde les deux |
| une interface « pour plus tard » | ouverture contre YAGNI | existe-t-il déjà un deuxième cas réel, tests compris ? |
| une constante partagée par deux services | DRY contre couplage | copie-la, et vérifie l'égalité dans un test de contrat (6.4) |
| dix méthodes de passage | Déméter contre KISS | passe directement l'objet utile en paramètre |
| un raccourci pour livrer vendredi | délai contre qualité | l'intérêt futur est-il écrit, et accepté par celui qui le paiera ? |

Le même critère revient à chaque ligne : **qu'est-ce qui changera, qui le
demandera, et combien cela coûtera-t-il ce jour-là ?** Les principes sont
des réponses toutes faites à cette question ; quand ils hésitent, on
revient à elle.

## 8. Une relecture en dix questions

1. Chaque nom exporté est-il compris par quelqu'un du métier ? (1.4)
2. Une fonction modifie-t-elle ce qu'on lui a prêté sans le dire ? (1.1)
3. Combien d'acteurs peuvent exiger un changement dans ce fichier ? (1.2)
4. Un changement d'unité ou d'ordre d'appel compilerait-il encore ? (1.3)
5. Chaque erreur exportée correspond-elle à une conduite ? (1.5)
6. Le contrat dit-il ce qui reste vrai en cas d'échec ? (1.5)
7. Peut-on tester la règle sans horloge, sans base et sans réseau ? (1.6)
8. Une même **connaissance** est-elle écrite deux fois ? (DRY)
9. Y a-t-il une capacité que personne n'a demandée ? (YAGNI)
10. Si l'on accepte un raccourci, l'intérêt et le signal sont-ils écrits ?

## Sources

- Andrew Hunt et David Thomas, *The Pragmatic Programmer*, édition du 20e
  anniversaire, [extrait sur DRY](https://media.pragprog.com/titles/tpp20/dry.pdf)
  — la définition citée, et « Not All Code Duplication is Knowledge
  Duplication ».
- Martin Fowler, [Yagni](https://martinfowler.com/bliki/Yagni.html), 2015
  — les coûts d'une capacité supposée.
- Martin Fowler,
  [Beck Design Rules](https://martinfowler.com/bliki/BeckDesignRules.html)
  — les quatre règles, « in priority order ».
- Karl Lieberherr, [Law of Demeter](https://www.ccs.neu.edu/home/lieber/LoD.html),
  Northeastern University — l'origine et la devise.
- Martin Fowler,
  [CommandQuerySeparation](https://martinfowler.com/bliki/CommandQuerySeparation.html)
  — la séparation proposée par Bertrand Meyer, et l'exception de la pile.
- Martin Fowler,
  [Technical Debt](https://martinfowler.com/bliki/TechnicalDebt.html) et
  [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).
- Rob Pike, [Go Proverbs](https://go-proverbs.github.io/).
