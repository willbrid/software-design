# Guide — Concevoir une base de données à partir de zéro

Les leçons du niveau 5 partent d'un modèle déjà réfléchi (leçon 4.3). Ce
guide montre comment on y arrive quand on n'a qu'un tableur et des gens qui
s'en servent. Il déroule un exemple complet, du fichier de départ au schéma
final, et n'a pas d'exercices. Tout le SQL a été exécuté sur PostgreSQL 17.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On dessine des tables en regardant les
écrans, et l'on se retrouve avec le même nom écrit à cinq endroits, dont un
qui n'a pas été corrigé.

**L'image.** Un carnet d'adresses. Si le numéro de ta sœur est noté sur la
page « famille », sur la page « Yaoundé » et au dos d'une enveloppe, le jour
où elle en change, tu corriges deux endroits et tu appelles l'ancien
pendant un an.

**Les règles à retenir.**

1. **Un fait, un seul endroit.** C'est toute l'idée des formes normales.
2. **Une ligne = une phrase vraie.** Si tu ne sais pas écrire la phrase, la
   table est mal découpée.
3. **Les types et les contraintes d'abord, les index ensuite.** Les premiers
   protègent les données, les seconds accélèrent des requêtes **connues**.
4. **Copier un prix dans une facture n'est pas une redondance** : c'est un
   autre fait, daté.
5. On dénormalise **après une mesure**, jamais par avance.

---

## Étape 1 — Partir des questions, pas des colonnes

L'agence Mboa loue des salles de réunion. Tout est dans ce tableur :

| date | salle | places | client | téléphone | de | à | options | prix |
|---|---|---|---|---|---|---|---|---|
| 04/01 | Wouri | 12 | Cabinet Essomba | 677000001 | 9h | 11h | projecteur, café | 30000 |
| 04/01 | Wouri | 12 | Essomba (cabinet) | 677000001 | 14h | 15h | café | 15000 |
| 05/01 | Sanaga | 30 | ONG Lumière | 677000002, 699000003 | 9h | 12h | | 90000 |
| 05/01 | Wouri | 10 | ONG Lumière | 677000002 | 10h | 12h | projecteur | 30000 |

**Avant d'écrire une seule table, demande ce qu'on veut savoir :**

1. la salle Wouri est-elle libre mardi de 10 h à 12 h ?
2. combien le cabinet Essomba a-t-il dépensé cette année ?
3. quelles options rapportent le plus ?
4. que doit-on facturer fin janvier ?

**Puis écris les faits**, une phrase par sorte :

- une **salle** a un nom, et un nombre de places ;
- un **client** a un nom, et un ou plusieurs téléphones ;
- un client **réserve** une salle, de telle heure à telle heure ;
- une réservation comprend des **options** ;
- une salle a un **tarif** horaire, qui change avec le temps.

**Regarde enfin les défauts du tableur.** Ils annoncent les règles :
Wouri a 12 **ou** 10 places ; un client a deux orthographes ; une cellule
contient deux téléphones ; une autre, deux options.

## Étape 2 — Les formes normales, une par une

Les formes normales viennent du modèle relationnel d'Edgar Codd. Chacune
supprime une façon précise de se contredire.

### Première forme normale : une case, une valeur

`projecteur, café` et les deux téléphones violent la règle. Chercher « qui a
pris un projecteur ? » oblige à fouiller du texte.

**Le remède n'est pas** `option1, option2, option3` : le même problème, avec
une limite en plus. C'est une **autre table**, une ligne par option.

### Deuxième forme normale : tout dépend de la clé **entière**

Supposons les options rangées ainsi, avec `(reservation, option)` comme clé :

| reservation | option | quantité | prix catalogue |
|---|---|---|---|
| 1 | café | 12 | 500 |
| 2 | café | 4 | 500 |

La quantité dépend des **deux** colonnes de la clé. Le prix catalogue ne
dépend que de l'**option** : il est recopié à chaque ligne. S'il passe à
600, il faut tout corriger. Il va dans une table `options`.

### Troisième forme normale : rien ne dépend d'une colonne qui n'est pas la clé

Dans le tableur, « places » dépend de **la salle**, pas de la réservation.
Voilà pourquoi Wouri a deux capacités. Même chose pour le téléphone, qui
dépend du client.

### Le résumé qui suffit

> Chaque colonne décrit **la clé**, **toute la clé**, et **rien que la clé**.

| Anomalie dans le tableur | Ce qui arrive | La forme qui l'empêche |
|---|---|---|
| deux capacités pour Wouri | **modification** : on corrige une ligne sur deux | 3e |
| une salle neuve, pas encore louée | **insertion** : impossible de l'enregistrer | 3e |
| on efface la seule réservation de l'ONG | **suppression** : son téléphone disparaît aussi | 3e |
| « qui a pris le projecteur ? » | recherche dans du texte | 1re |

Il existe d'autres formes normales. La troisième suffit à presque tous les
schémas d'application ; si tu t'y tiens, les suivantes sont en général
respectées sans y penser.

## Étape 3 — Choisir les clés

| Table | Clé primaire | Unicité métier |
|---|---|---|
| `rooms` | `id` | le nom de la salle |
| `customers` | `id` | **question au métier** : deux clients peuvent-ils avoir le même nom ? |
| `bookings` | `id` | une salle n'a qu'une réservation à la fois (étape 6) |
| `booking_options` | `(booking_id, option_id)` | la même |

La dernière ligne est une **table de liaison** : sa clé est le couple. Lui
ajouter un `id` n'apporterait rien, et permettrait deux fois « café » pour
la même réservation.

**Numéro ou UUID ?** Un `bigint` généré est plus petit et range les lignes
dans l'ordre. Un UUID se crée hors de la base, et ne révèle pas combien de
clients tu as. Par défaut, le premier en interne ; le second quand
l'identifiant est **public**, ou créé par plusieurs systèmes.

## Étape 4 — Choisir les types

Le type est la première contrainte. Il est gratuit et ne s'oublie jamais.

| La donnée | Le bon type | Pourquoi pas l'autre |
|---|---|---|
| un montant en FCFA | `bigint` | `real` et `double precision` arrondissent ; le type `money` dépend d'un réglage du serveur |
| un montant à décimales | `numeric(12,2)`, ou des centimes en `bigint` | idem |
| un instant | `timestamptz` | `timestamp` oublie le fuseau : 9 h, mais où ? |
| un jour (échéance, anniversaire) | `date` | un instant à minuit change de jour selon le fuseau |
| un intervalle de temps | `tstzrange` | deux colonnes obligent à réécrire la règle de chevauchement partout |
| un texte | `text`, avec un `CHECK` si la longueur compte | `varchar(50)` pose une limite arbitraire, sans accélérer quoi que ce soit |
| un identifiant généré | `bigint GENERATED ALWAYS AS IDENTITY` | `serial` est l'ancienne forme, avec des droits à gérer à part |
| un téléphone, un code postal | `text` | ce n'est pas un nombre : on n'additionne pas des téléphones, et le zéro du début compte |
| un petit ensemble fixe d'états | `text` avec `CHECK (… IN (…))` | un `enum` rend difficile le **retrait** d'une valeur |

La page « Don't Do This » du wiki PostgreSQL défend plusieurs de ces
choix.

## Étape 5 — Traduire les relations

| Dans le modèle | Dans le schéma |
|---|---|
| un client a **plusieurs** réservations | clé étrangère du côté « plusieurs » : `bookings.customer_id` |
| une réservation a **plusieurs** options, une option sert à **plusieurs** réservations | table de liaison `booking_options` |
| un client a **au plus une** adresse de facturation | même table si elle est presque toujours là ; sinon, table à part dont la clé primaire **est** la clé étrangère |
| une salle fait partie d'un étage, qui fait partie d'un bâtiment | deux clés étrangères en chaîne |

```mermaid
erDiagram
    customers ||--o{ customer_phones : "joignable au"
    customers ||--o{ bookings : reserve
    rooms ||--o{ bookings : "est louée par"
    rooms ||--|{ room_rates : "coûte"
    bookings ||--o{ booking_options : comprend
    options ||--o{ booking_options : "est choisie dans"
    rooms {
        bigint id PK
        text name UK
        int seats
    }
    bookings {
        bigint id PK
        bigint room_id FK
        bigint customer_id FK
        tstzrange during
        bigint price_fcfa
    }
```

Lis les pattes : `||` veut dire « exactement un », `o{` « zéro ou
plusieurs », `|{` « un ou plusieurs ». La dernière, sur les tarifs, n'est
**pas** garantie par une clé étrangère : rien n'empêche une salle sans
tarif. Le dessin dit l'intention, il faut un test pour la tenir.

## Étape 6 — Écrire le schéma

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE rooms (
    id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name  text NOT NULL CONSTRAINT room_name_unique UNIQUE,
    seats int  NOT NULL CONSTRAINT room_seats_positive CHECK (seats > 0)
);

CREATE TABLE customers (
    id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL CONSTRAINT customer_name_present CHECK (btrim(name) <> '')
);

CREATE TABLE customer_phones (
    customer_id bigint NOT NULL REFERENCES customers (id) ON DELETE CASCADE,
    phone       text   NOT NULL CONSTRAINT phone_digits CHECK (phone ~ '^[0-9]{9}$'),
    PRIMARY KEY (customer_id, phone)
);

CREATE TABLE room_rates (
    room_id   bigint NOT NULL REFERENCES rooms (id),
    from_date date   NOT NULL,
    hour_fcfa bigint NOT NULL CONSTRAINT rate_positive CHECK (hour_fcfa > 0),
    PRIMARY KEY (room_id, from_date)
);

CREATE TABLE options (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       text   NOT NULL CONSTRAINT option_name_unique UNIQUE,
    price_fcfa bigint NOT NULL CONSTRAINT option_price CHECK (price_fcfa >= 0)
);

CREATE TABLE bookings (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id     bigint    NOT NULL REFERENCES rooms (id),
    customer_id bigint    NOT NULL REFERENCES customers (id),
    during      tstzrange NOT NULL CONSTRAINT booking_bounds
        CHECK (NOT isempty(during) AND lower(during) IS NOT NULL AND upper(during) IS NOT NULL),
    price_fcfa  bigint    NOT NULL CONSTRAINT booking_price CHECK (price_fcfa >= 0),
    CONSTRAINT room_free EXCLUDE USING gist (room_id WITH =, during WITH &&)
);

CREATE TABLE booking_options (
    booking_id bigint NOT NULL REFERENCES bookings (id) ON DELETE CASCADE,
    option_id  bigint NOT NULL REFERENCES options (id),
    qty        int    NOT NULL CONSTRAINT option_qty CHECK (qty > 0),
    unit_fcfa  bigint NOT NULL CONSTRAINT option_unit CHECK (unit_fcfa >= 0),
    PRIMARY KEY (booking_id, option_id)
);
```

### La contrainte qui vaut le détour

`EXCLUDE USING gist (room_id WITH =, during WITH &&)` se lit : « refuse deux
lignes qui ont la **même** salle **et** dont les intervalles **se
chevauchent** ». Aucun code applicatif ne fait mieux, parce que deux
requêtes simultanées se croisent toujours (leçon 5.1).

Trois insertions pour la salle 1 :

```sql
INSERT INTO bookings (room_id, customer_id, during, price_fcfa)
VALUES (1, 1, '[2027-01-04 09:00+01, 2027-01-04 11:00+01)', 30000);
INSERT INTO bookings (room_id, customer_id, during, price_fcfa)
VALUES (1, 2, '[2027-01-04 11:00+01, 2027-01-04 12:00+01)', 15000);
INSERT INTO bookings (room_id, customer_id, during, price_fcfa)
VALUES (1, 2, '[2027-01-04 10:00+01, 2027-01-04 12:00+01)', 30000);
```

```text
INSERT 0 1
INSERT 0 1
ERROR:  conflicting key value violates exclusion constraint "room_free"
```

La deuxième passe : `[` inclut le début, `)` exclut la fin. Une réservation
qui finit à 11 h et une autre qui commence à 11 h **ne se chevauchent
pas**. Avec `]`, elles se seraient gênées.

`btree_gist` est une extension fournie avec PostgreSQL. Elle est nécessaire
pour utiliser `=` sur un `bigint` dans un index GiST.

## Étape 7 — Le temps : ce qui change et ce qui reste

Le prix de la réservation est **copié** dans `bookings.price_fcfa`, alors
qu'on pourrait le recalculer. Est-ce une entorse à la règle « un fait, un
seul endroit » ?

Non, car ce sont **deux faits** :

- « la salle Wouri coûte 15 000 l'heure depuis le 1er janvier » ;
- « le cabinet Essomba a **accepté** de payer 30 000 pour le 4 janvier ».

Le premier changera. Le second, jamais. Recalculer une vieille facture avec
le tarif d'aujourd'hui est un des défauts les plus fréquents et les plus
chers.

| La question | La réponse dans le schéma |
|---|---|
| « quel est le prix **convenu** ? » | copié au moment de l'accord |
| « quel tarif s'appliquait **à cette date** ? » | une ligne par période : `room_rates` |
| « qui a changé quoi, et quand ? » | un journal d'audit (leçon 10.5) |
| « est-ce encore actif ? » | `archived_at timestamptz`, plutôt qu'un booléen : il dit aussi quand |

Le tarif en vigueur à une date se lit ainsi :

```sql
SELECT hour_fcfa
FROM room_rates
WHERE room_id = 1 AND from_date <= DATE '2027-01-04'
ORDER BY from_date DESC
LIMIT 1;
```

## Étape 8 — Reprendre les questions, et poser les index

On revient à l'étape 1 et l'on écrit les quatre requêtes. Si l'une est
impossible ou tordue, c'est le schéma qu'on corrige, maintenant.

```sql
-- 1. Is the room free on Tuesday from 10 to 12?
SELECT NOT EXISTS (
    SELECT FROM bookings
    WHERE room_id = 1
      AND during && tstzrange('2027-01-05 10:00+01', '2027-01-05 12:00+01')
) AS free;

-- 2. What has this customer spent this year?
SELECT COALESCE(sum(price_fcfa), 0) AS spent_fcfa
FROM bookings
WHERE customer_id = 1
  AND lower(during) >= '2027-01-01 00:00+01'
  AND lower(during) <  '2028-01-01 00:00+01';

-- 3. Which options bring in the most?
SELECT o.name, sum(bo.qty * bo.unit_fcfa) AS total_fcfa
FROM booking_options bo
JOIN options o ON o.id = bo.option_id
GROUP BY o.name
ORDER BY total_fcfa DESC, o.name;

-- 4. What do we invoice for January?
SELECT c.name, sum(b.price_fcfa + COALESCE(x.options_fcfa, 0)) AS due_fcfa
FROM bookings b
JOIN customers c ON c.id = b.customer_id
LEFT JOIN (
    SELECT booking_id, sum(qty * unit_fcfa) AS options_fcfa
    FROM booking_options
    GROUP BY booking_id
) x ON x.booking_id = b.id
WHERE lower(b.during) >= '2027-01-01 00:00+01'
  AND lower(b.during) <  '2027-02-01 00:00+01'
GROUP BY c.id, c.name
ORDER BY c.name;
```

Dans la quatrième, les options sont additionnées **avant** la jointure. Une
jointure directe répéterait le prix de la salle autant de fois qu'il y a
d'options : une facture fausse, sans aucune erreur affichée.

**Quels index manquent ?** Une clé primaire, une contrainte `UNIQUE` et une
contrainte `EXCLUDE` créent chacune le leur : la question 1 est déjà
servie. **Une clé étrangère n'en crée pas** du côté qui référence. La
question 2 en a besoin :

```sql
CREATE INDEX bookings_by_customer ON bookings (customer_id, lower(during));
```

La leçon 5.5 montre comment vérifier qu'un index sert vraiment.

## Étape 9 — Faut-il dénormaliser ?

**Dénormaliser**, c'est recopier un fait pour lire plus vite, et s'engager à
tenir les deux copies d'accord.

Pose les questions dans cet ordre :

1. La lecture est-elle lente **mesurée**, sur des données à la taille
   réelle ?
2. A-t-on essayé un index et supprimé les N+1 (leçon 5.5) ?
3. Qui met la copie à jour, et **dans la même transaction** ?
4. Comment détecte-t-on qu'elle est fausse ? Une requête de contrôle doit
   exister dès le premier jour.

Sans réponse à la question 4, n'y va pas.

**Et `jsonb` ?** Il est à sa place pour une donnée dont on ne connaît pas la
forme, et qu'on ne filtre presque jamais : la réponse brute d'un
fournisseur, des préférences d'affichage. Dès que le métier a une **règle**
sur un champ, ce champ mérite une colonne.

## Étape 10 — Et le code Go ?

Le schéma ne doit pas traverser tout le programme. Un type **dépôt**
(*repository*) parle la langue du métier, et cache le SQL :

```go
package booking

import (
    "context"
    "errors"
    "time"
)

// ErrRoomTaken is what the rest of the program knows about "room_free".
var ErrRoomTaken = errors.New("room already booked")

// Booking is the domain's view; no column name appears here.
type Booking struct {
    Room, Customer int64
    From, To       time.Time
    PriceFCFA      int64
}

// Repository is declared by the code that books rooms.
type Repository interface {
    // Add returns ErrRoomTaken when the room is not free.
    Add(ctx context.Context, b Booking) (id int64, err error)
    FreeBetween(ctx context.Context, room int64, from, to time.Time) (bool, error)
}
```

**Trois erreurs fréquentes.**

- **Un dépôt par table.** `BookingOptionRepository` n'a aucun sens pour le
  métier : les options s'enregistrent **avec** la réservation (leçon 7.1).
- **Des méthodes génériques** : `FindBy(column string, value any)`. Le SQL
  est revenu, sans vérification.
- **Un dépôt qui ouvre sa propre transaction.** C'est le cas d'usage qui
  sait ce qui va ensemble (leçon 5.2).

## La relecture, en douze questions

1. Sais-tu écrire la phrase que raconte une ligne de chaque table ?
2. Un fait est-il écrit à deux endroits ? Si oui, est-ce vraiment **le
   même** fait ?
3. Chaque table a-t-elle une clé primaire, **et** son unicité métier ?
4. Chaque colonne est-elle `NOT NULL`, sauf raison écrite ?
5. Que veut dire `NULL` là où il reste : « inconnu », « sans objet » ou
   « pas encore » ?
6. Les montants sont-ils en entiers ou en `numeric`, avec l'unité dans le
   nom ?
7. Les instants sont-ils en `timestamptz` ?
8. Que devient chaque ligne liée quand on supprime son parent ?
9. Chaque contrainte a-t-elle un nom qu'on saura traduire ?
10. Les questions de l'étape 1 s'écrivent-elles simplement ?
11. Chaque clé étrangère utilisée pour chercher a-t-elle un index ?
12. Combien de lignes dans trois ans, et quelle table grossit sans fin ?

## Sources

- Edgar F. Codd, « A Relational Model of Data for Large Shared Data Banks »,
  *Communications of the ACM* 13(6), 1970 — le modèle relationnel et la
  normalisation.
- PostgreSQL 17, [Constraints](https://www.postgresql.org/docs/17/ddl-constraints.html)
  — clés, `CHECK`, contraintes d'exclusion, et l'absence d'index
  automatique sur une clé étrangère.
- PostgreSQL 17, [Range Types](https://www.postgresql.org/docs/17/rangetypes.html)
  et [btree_gist](https://www.postgresql.org/docs/17/btree-gist.html) —
  l'exemple de réservation sans chevauchement.
- PostgreSQL 17, [Monetary Types](https://www.postgresql.org/docs/17/datatype-money.html),
  [Date/Time Types](https://www.postgresql.org/docs/17/datatype-datetime.html)
  et [Identity Columns](https://www.postgresql.org/docs/17/ddl-identity-columns.html).
- Wiki PostgreSQL, [Don't Do This](https://wiki.postgresql.org/wiki/Don't_Do_This).
- Martin Fowler, [Repository](https://martinfowler.com/eaaCatalog/repository.html),
  *Patterns of Enterprise Application Architecture*.
- Mermaid, [Entity Relationship Diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html).
