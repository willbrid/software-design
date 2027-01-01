# Guide — Choisir une architecture, et savoir le défendre

Couches, hexagone, Clean Architecture, monolithe modulaire, microservices,
événements : ces mots sont souvent présentés comme des concurrents. Ils
répondent en réalité à **trois questions différentes**. Ce guide les sépare,
compare les réponses à chacune, puis décide pour trois projets. Il n'a pas
d'exercices. Le code Go a été compilé.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On choisit une architecture par son nom
(« on fait de l'hexagonal », « on fait des microservices »), et l'on ne sait
plus dire quel problème elle devait résoudre.

**L'image.** Construire une maison. Le plan des pièces, le nombre de
bâtiments et la façon de se parler d'une pièce à l'autre sont trois
décisions. « Une villa à interphone » ne dit rien du plan.

**Les trois questions.**

| Question | Réponses possibles |
|---|---|
| 1. Comment le code est-il **rangé** ? | script direct, couches, hexagone, cercles |
| 2. En combien de morceaux est-il **déployé** ? | monolithe, monolithe modulaire, services |
| 3. Comment les morceaux se **parlent**-ils ? | appel direct, appel réseau, événements |

**Les règles à retenir.**

1. Chaque question a sa réponse : un monolithe peut être hexagonal, et un
   microservice peut être un script direct.
2. On découpe d'abord **par sujet**, puis on range **à l'intérieur** de
   chaque sujet.
3. Le défaut raisonnable : **monolithe modulaire, appels directs, hexagone
   là où il y a des règles, script direct ailleurs**.
4. On s'éloigne du défaut pour une **raison mesurable**, écrite dans un ADR.
5. L'organisation des équipes pèse autant que la technique.

---

## Question 1 — Comment ranger le code

On prend une seule action, « prêter un livre », et on la range de quatre
façons.

### Le script direct

La fonction HTTP lit la requête, exécute le SQL, répond. Un fichier.

- **Bon quand** il n'y a pas de règle : afficher et modifier un profil.
- **Se paie quand** une deuxième entrée (un import, une tâche de nuit) a
  besoin de la même règle : on la copie.

### Les couches

```text
presentation ──► domain ──► data
```

Trois étages, chacun appelle celui du dessous. Le domaine **connaît** la
couche de données.

- **Bon quand** l'application lit et écrit surtout des données, avec
  quelques règles.
- **Se paie quand** on veut tester une règle : il faut une base, puisque le
  domaine l'appelle.
- **Attention au premier niveau.** Martin Fowler conseille, dès qu'une couche
  devient trop grosse : « you should split your top level into domain
  oriented modules which are internally layered ». Donc `loans/` et
  `members/`, pas `controllers/` et `models/`.

### L'hexagone

```text
HTTP ──► loans (règles + interfaces) ◄── PostgreSQL
```

La flèche de la base est **retournée** : c'est le domaine qui déclare ce dont
il a besoin, et la base qui s'y conforme (leçon 7.3).

```go
package loans

import (
    "context"
    "errors"
    "time"
)

// ErrTooMany is returned when a member already holds the maximum.
var ErrTooMany = errors.New("member already holds 3 books")

// Loans is the port: the domain says what it needs, in its own words.
type Loans interface {
    CountOpen(ctx context.Context, member string) (int, error)
    Add(ctx context.Context, member, book string, due time.Time) error
}

// Desk holds the use case. It imports neither SQL nor HTTP.
type Desk struct {
    Loans Loans
    Now   func() time.Time
}

// Lend applies the rule, then asks for the loan to be recorded. Two
// requests at once can both read 2: the adapter must also hold the limit
// (lesson 5.3).
func (d Desk) Lend(ctx context.Context, member, book string) (time.Time, error) {
    n, err := d.Loans.CountOpen(ctx, member)
    if err != nil {
        return time.Time{}, err
    }
    if n >= 3 {
        return time.Time{}, ErrTooMany
    }
    due := d.Now().AddDate(0, 0, 21)
    return due, d.Loans.Add(ctx, member, book, due)
}
```

- **Bon quand** il y a des règles à tester et plusieurs entrées.
- **Se paie** en fichiers, et en faux qu'il faut garder fidèles.

### Les cercles (Clean Architecture)

La même flèche retournée, avec plus d'étages nommés : entités, cas
d'utilisation, adaptateurs, outils ; et une structure de données à chaque
passage.

- **Bon quand** le domaine est gros, vit longtemps, et que plusieurs équipes
  y travaillent.
- **Se paie** à chaque champ ajouté : la leçon 7.4 l'a mesuré.

### Comparer

| | Script direct | Couches | Hexagone | Cercles |
|---|---|---|---|---|
| fichiers pour une action | 1 | 3 | 3 à 4 | 5 et plus |
| tester une règle sans base | non | non, en général | oui | oui |
| ajouter une entrée (USSD, import) | copier | réutiliser le domaine | un adaptateur | un adaptateur |
| ajouter un simple champ | 1 endroit | 2 à 3 | 2 à 3 | 4 et plus |
| risque principal | règles copiées | le domaine suit la base | des interfaces inutiles | de la cérémonie |

Les nombres sont des ordres de grandeur pour situer les styles entre eux,
pas des mesures ; celles du cours sont dans la leçon 7.4.

**Hexagone ou cercles ?** L'idée importante est la même : **le domaine ne
dépend de rien**. Si tu la respectes, le nom compte peu.

### Le dépôt (*repository*), la pièce commune

Le mot revient dans tous ces styles. Un **dépôt** donne au domaine l'illusion
d'une collection : « donne-moi ce prêt », « garde ce prêt ». Fowler le
définit comme ce qui « mediates between the domain and data mapping layers
using a collection-like interface for accessing domain objects ».

Trois repères :

- **un dépôt par agrégat**, pas un par table : les lignes d'une commande
  n'ont pas le leur ;
- son interface parle **métier** (`OverdueAt(day)`), pas SQL
  (`FindWhere(clause)`) ;
- un écran de liste n'en a pas besoin : une requête directe, qui rend
  exactement les colonnes affichées, est plus simple et plus rapide.

---

## Question 2 — Combien de morceaux déployer

| | Monolithe | Monolithe modulaire | Services |
|---|---|---|---|
| programmes | 1 | 1 | plusieurs |
| frontières | aucune garantie | compilateur, test, droits SQL | réseau |
| transaction entre deux sujets | oui | possible, à éviter | **non** : saga (niveau 8) |
| appel entre deux sujets | une fonction | une fonction | réseau : lent, peut échouer |
| déployer un sujet seul | non | non | oui |
| déplacer une frontière | facile | facile | long : données et contrats à migrer |
| à exploiter | 1 journal, 1 alerte | 1 journal, 1 alerte | traces, versions, délais, files… |

Fowler appelle ce surcoût la *microservice premium*, et conclut : « don't
even consider microservices unless you have a system that's too complex to
manage as a monolith ».

### Les bonnes raisons d'extraire un service

Chacune se **constate** :

- une partie a besoin de dix fois plus de machines que le reste ;
- deux équipes s'attendent pour livrer, et on peut dire combien de jours ;
- une panne de cette partie ne doit pas arrêter les autres ;
- une obligation impose d'isoler des données ;
- elle doit être écrite dans une autre technologie.

### Les mauvaises

« C'est plus propre. » « On en aura besoin. » « Tout le monde le fait. » Un
code mal découpé reste mal découpé une fois séparé par un réseau ; il est
seulement devenu plus difficile à corriger. On appelle le résultat un
**monolithe distribué** : des services qu'il faut déployer ensemble.

### La loi de Conway

En 1968, Melvin Conway écrit : « Any organization that designs a system
(defined broadly) will produce a design whose structure is a copy of the
organization's communication structure. »

**Ce que cela veut dire.** Deux équipes qui se parlent peu produiront deux
morceaux avec une frontière entre eux, même si ce n'est pas le bon endroit.

**Ce qu'on en fait.**

- Une équipe de quatre personnes et douze services : chacun en porte trois,
  et personne ne gagne en autonomie. Le découpage ne correspond à rien.
- Une équipe « écran », une « serveur », une « base » : chaque fonctionnalité
  demande trois équipes. Mieux vaut une équipe par **sujet**.
- Avant de tracer une frontière de service, écris **quelle équipe** en sera
  propriétaire. S'il n'y en a pas, ce n'est pas un service, c'est un module.

---

## Question 3 — Comment les morceaux se parlent

| | Appel direct ou réseau | Événement |
|---|---|---|
| la phrase | « fais ceci, et dis-moi » | « ceci s'est passé » |
| qui connaît qui | l'appelant connaît l'appelé | l'émetteur ne connaît pas ses lecteurs |
| si l'autre est en panne | l'appel échoue | le message attend |
| la réponse | immédiate | plus tard, ou jamais |
| suivre ce qui s'est passé | la pile d'appels | des traces à construire |
| bien pour | une réponse nécessaire **maintenant** | des conséquences qui peuvent attendre |

**La question qui tranche.** « Si la deuxième action échoue, faut-il annuler
la première ? » Oui : un appel, et si possible la même transaction. Non : un
événement.

**Ce qu'on paie.** Fowler décrit le risque d'un enchaînement par
événements : « it can be hard to see such a flow as it's not explicit in any
program text ». Aucun fichier ne raconte l'histoire complète. Il faut donc la
documenter, et la tracer.

Les événements ne demandent **pas** de services : deux modules d'un même
programme peuvent s'en échanger, avec une table pour file (niveau 8).

---

## Décider : trois projets

On part toujours des **attributs de qualité** (leçon 4.5), jamais du style.

### La bibliothèque municipale

Une développeuse, 2 000 membres, des règles de prêt, un seul écran.

| Question | Décision | Parce que |
|---|---|---|
| rangement | hexagone pour `loans`, script direct pour `catalog` | les règles sont toutes dans le prêt |
| déploiement | un programme | une personne, une charge faible |
| échanges | appels directs | rien ne justifie d'attendre |

**Ce qui ferait changer d'avis** : un réseau de vingt bibliothèques, avec des
échanges de livres entre elles.

### La billetterie de concerts

Six personnes, deux équipes. Un jour ordinaire : 50 ventes. À l'ouverture
d'un grand concert : 30 000 personnes en dix minutes.

| Question | Décision | Parce que |
|---|---|---|
| rangement | hexagone pour la vente | ne jamais vendre deux fois un siège |
| déploiement | un monolithe modulaire, **plus un service** : la file d'attente d'entrée | cette partie seule reçoit la foule, et la vente doit survivre si elle tombe |
| échanges | vente : appels directs ; courriel, statistiques : événements | un courriel en retard n'annule pas un billet |

**À noter.** Un service, pas huit. Il a une raison chiffrée.

### La banque de trois cents développeurs

Quarante équipes, des dizaines de sujets, des obligations par pays.

| Question | Décision | Parce que |
|---|---|---|
| rangement | libre par équipe, avec **une** règle commune : le domaine ne dépend de rien | quarante équipes n'ont pas les mêmes problèmes |
| déploiement | des services, un ou plusieurs par équipe | livrer sans s'attendre est le premier besoin |
| échanges | événements entre sujets, appels dans un sujet | l'arrêt d'un sujet ne doit pas arrêter la banque |

**Ce que cela suppose, et qu'il faut payer** : des contrats testés (6.4), des
traces (9.4), des délais et des disjoncteurs (9.2), et une équipe qui
entretient la plate-forme.

## Écrire la décision

Une architecture qu'on ne sait pas défendre en une page sera refaite au
prochain changement d'équipe. Le format ADR (leçon 4.6) suffit :

```text
ADR-0004 — A separate service for the waiting room

Context      On opening day, 30,000 people arrive in 10 minutes; a normal
             day sees 50 sales. In March the crowd took the shop down.
Decision     The waiting room becomes its own service. Sales stay in the
             modular monolith.
Rejected     - More machines for everything: the database is the limit.
             - One service per module: no other module has this load.
Consequences + Sales survive a crash of the waiting room.
             - A second deployment, a network call, a contract to test.
Review when  A second module needs to scale on its own.
```

Les deux lignes qu'on oublie sont les plus utiles : **ce qu'on a refusé**, et
**quand reposer la question**.

## Les erreurs qui reviennent

- **Choisir par le nom.** Demande plutôt : « quel problème constaté est-ce
  que cela résout ? »
- **Une interface pour chaque type.** Une interface sert à retourner une
  dépendance ou à remplacer une pièce. Sinon, elle ne fait que doubler le
  nombre de fichiers.
- **Le même style partout, par cohérence.** Ce qui doit être partout pareil,
  c'est le **sens** des dépendances.
- **Des services qui partagent une base.** Ils ont le coût des services et le
  couplage du monolithe : changer une colonne demande de les déployer
  ensemble.
- **Une décision sans date de révision.** Elle devient une habitude, puis une
  règle que personne ne sait expliquer.

## Sources

- Martin Fowler, [PresentationDomainDataLayering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html),
  citation sur le premier niveau de découpage.
- Martin Fowler, [Repository](https://martinfowler.com/eaaCatalog/repository.html), citation.
- Martin Fowler, [MicroservicePremium](https://martinfowler.com/bliki/MicroservicePremium.html), citation ;
  et [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html).
- Martin Fowler, [What do you mean by “Event-Driven”?](https://martinfowler.com/articles/201701-event-driven.html), citation.
- Melvin Conway, [Conway's Law](https://www.melconway.com/Home/Conways_Law.html), citation.
- Alistair Cockburn, [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
- Robert C. Martin, [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
- Go, [Organizing a Go module](https://go.dev/doc/modules/layout).
