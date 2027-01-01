# Guide — Concevoir une API, de la question à la description

Les leçons du niveau 6 traitent chacune un danger : une entrée fausse, un
renvoi, une rupture. Ce guide donne l'ordre dans lequel on conçoit une API
complète, et comble ce que les leçons ne traitent pas : les listes longues,
les travaux longs, la description OpenAPI, et le choix entre REST, gRPC et
GraphQL. Il n'a pas d'exercices. Le code Go a été exécuté, et la description
OpenAPI validée par un outil.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On expose ses tables, une adresse par table,
et l'on découvre que chaque écran doit en appeler six et que plus aucune
colonne ne peut changer.

**L'image.** Le guichet d'une administration. Le public ne voit pas les
armoires : il voit une liste de démarches, avec les pièces à fournir et les
réponses possibles. On peut réorganiser les armoires sans prévenir personne.

**Les règles à retenir.**

1. **Partir de ce que les gens font**, pas des tables.
2. **Toute liste est paginée dès le premier jour.** L'ajouter ensuite casse
   les clients.
3. **Un curseur plutôt qu'un numéro de page** quand la liste bouge.
4. **Ce qui est long rend `202`** et une adresse où suivre le travail.
5. **Décrire, puis vérifier** que le serveur fait bien ce qui est décrit.
6. **REST par défaut.** gRPC ou GraphQL répondent à un besoin qu'on doit
   pouvoir nommer.

---

## Étape 1 — Lister les actions

Une clinique veut ouvrir ses rendez-vous à une application mobile. On écrit
d'abord **qui fait quoi**, avec les mots de la clinique :

| Qui | Veut | Ce qui peut l'empêcher |
|---|---|---|
| patient | voir les créneaux libres d'un médecin | |
| patient | prendre un créneau | il vient d'être pris |
| patient | annuler | c'est dans moins de 24 h |
| accueil | voir la journée | |
| comptable | obtenir le relevé de l'année | il est long à produire |

La troisième colonne est la plus utile : elle donne les **erreurs** de l'API
avant la première ligne de code.

## Étape 2 — En tirer les ressources

| Action | Requête | Réussite | Échecs propres à l'action |
|---|---|---|---|
| créneaux libres | `GET /doctors/{id}/slots?day=2027-01-04` | `200` | `404` |
| prendre | `POST /appointments` + clé d'idempotence | `201` + `Location` | `409` créneau pris |
| annuler | `POST /appointments/{id}/cancellation` | `201` | `409` trop tard |
| la journée | `GET /appointments?day=2027-01-04` | `200`, paginé | |
| le relevé | `POST /statements` | `202` + `Location` | |

À cela s'ajoutent, partout, `400`, `401`, `403`, `422` et `429` : on les
décrit **une fois** pour toute l'API.

**Deux choix à remarquer.**

- L'annulation n'est pas un `DELETE`. Le rendez-vous ne disparaît pas : il
  reste dans l'historique, avec un motif et une heure.
- Le créneau n'est pas une table. C'est un **calcul** (horaires du médecin,
  moins les rendez-vous, moins les congés). L'API montre la notion que le
  patient comprend.

## Étape 3 — Paginer

Une liste sans limite marche le premier mois. Google en fait une règle :
les appels qui rendent des collections « must provide pagination at the
outset, as it is a backwards-incompatible change to add pagination to an
existing method » (AIP-158).

### Le numéro de page, et son défaut

`?page=2&size=2` se traduit par `OFFSET 2 LIMIT 2` : « saute deux lignes ».
Si quelqu'un ajoute une ligne **au début** pendant que tu lis, tout se
décale :

```text
page 1 lue :            [2 3] 4 5
on insère 1 au début :  1 2 [3 4] 5     ← page 2 par numéro : 3 revient
```

Avec une suppression, c'est pire : une ligne n'apparaît **jamais**. De plus,
la base doit parcourir toutes les lignes sautées : la page 5 000 est lente.

### Le curseur

On ne dit plus « saute deux lignes » mais « **après celle-ci** ». Le curseur
porte la position de la dernière ligne envoyée :

```go
// Package page walks through a long list, one page at a time.
package page

import (
    "encoding/base64"
    "encoding/json"
    "errors"
    "sort"
    "time"
)

// Appointment is what we list: sorted by date, then by id.
type Appointment struct {
    ID int64
    At time.Time
}

// Cursor is the position of the last row already sent.
type Cursor struct {
    At time.Time `json:"at"`
    ID int64     `json:"id"`
}

// ErrCursor is returned for a cursor we did not produce.
var ErrCursor = errors.New("invalid cursor")

// Encode makes a cursor fit in a URL.
func (c Cursor) Encode() string {
    b, _ := json.Marshal(c) // a time and a number always encode
    return base64.RawURLEncoding.EncodeToString(b)
}

// Decode reads a cursor back. It comes from outside: it can be wrong.
func Decode(s string) (Cursor, error) {
    b, err := base64.RawURLEncoding.DecodeString(s)
    if err != nil {
        return Cursor{}, ErrCursor
    }
    var c Cursor
    if err := json.Unmarshal(b, &c); err != nil || c.ID == 0 {
        return Cursor{}, ErrCursor
    }
    return c, nil
}

// After returns at most size rows after c, and the next cursor, empty on
// the last page. all must be sorted by (At, ID).
func After(all []Appointment, c Cursor, size int) ([]Appointment, string) {
    start := sort.Search(len(all), func(i int) bool {
        if d := all[i].At.Compare(c.At); d != 0 {
            return d > 0
        }
        return all[i].ID > c.ID
    })
    end := min(start+size, len(all))
    rows := all[start:end]
    if end == len(all) {
        return rows, ""
    }
    last := rows[len(rows)-1]
    return rows, Cursor{At: last.At, ID: last.ID}.Encode()
}
```

La liste est triée par date **puis par identifiant**. Sans ce second
critère, deux rendez-vous à la même heure n'ont pas d'ordre, et l'un des
deux peut disparaître entre deux pages.

Le test insère un rendez-vous entre les deux lectures, et compare :

```text
cursor: [2 3] [4 5] offset: [2 3] [3 4]
```

Le curseur rend chaque ligne une fois. Le numéro de page rend la ligne 3 deux
fois. Le rendez-vous 1, ajouté avant la position du
lecteur, n'apparaît pas dans la suite : il faut recharger la liste pour le
voir, et c'est le comportement attendu.

En SQL, la même idée s'écrit avec une comparaison de lignes, qu'un index sur
`(at, id)` sert directement :

```sql
SELECT id, at FROM appointments
WHERE (at, id) > ($1, $2)
ORDER BY at, id
LIMIT 51;  -- one more than the page: tells whether a next page exists
```

### Trois précautions

- **Plafonner la taille.** `size=100000` est une panne qu'on offre à un
  inconnu.
- **Le curseur est opaque** : le client le rend sans le lire. AIP-158 prévient
  que « Base-64 encoding an otherwise-transparent page token is not a
  sufficient obfuscation mechanism ». Notre curseur se lit donc facilement :
  n'y mets rien de secret, et contrôle-le comme toute entrée. S'il doit être
  vraiment illisible, chiffre-le.
- **Les droits se revérifient à chaque page.** Le curseur dit *où* reprendre,
  jamais *ce qu'on a le droit* de lire.

| | Numéro de page | Curseur |
|---|---|---|
| aller à la page 12 | oui | non |
| liste qui bouge | doublons, oublis | stable |
| pages lointaines | de plus en plus lentes | constantes, avec le bon index |
| à choisir pour | une petite liste d'administration | un fil, un export, une application mobile |

## Étape 4 — Le travail long

Le relevé annuel prend deux minutes. Aucun client n'attend deux minutes. La
RFC 9110 a un statut pour cela : `202`, « the request has been accepted for
processing, but the processing has not been completed ».

```text
POST /statements                →  202   Location: /statements/88
GET  /statements/88             →  200   {"status": "running"}
GET  /statements/88             →  200   {"status": "done", "file": "/files/88.pdf"}
```

Le travail est devenu une **ressource** : il a une adresse, un état, et peut
échouer (`"status": "failed"`) sans que l'appel HTTP soit une erreur. Ce qui
l'exécute derrière est le sujet du niveau 8.

## Étape 5 — Qui appelle, et combien

- **L'identité** voyage dans l'en-tête `Authorization`, jamais dans
  l'adresse : les adresses finissent dans les journaux et l'historique des
  navigateurs.
- **Le droit** se vérifie sur **l'objet**, pas seulement sur l'adresse. « Ce
  patient peut lire des rendez-vous » ne dit pas qu'il peut lire le
  numéro 13. C'est la première faille de la liste de l'OWASP pour les API :
  *Broken Object Level Authorization*.
- **La limite** rend `429`, avec `Retry-After` pour dire quand revenir
  (RFC 6585). Elle se compte par client, pas au total ; sinon un seul client
  bavard bloque tous les autres.

## Étape 6 — Décrire avec OpenAPI

OpenAPI décrit une API HTTP dans un fichier qu'un programme sait lire. La
version courante est la 3.2 ; l'exemple utilise la 3.1 : vérifie ce que
tes outils savent lire avant de choisir. Cette description est complète, et
`redocly lint` la déclare valide :

```yaml
openapi: 3.1.0
info:
  title: Clinic appointments
  version: 1.0.0
paths:
  /appointments/{id}:
    get:
      summary: Read one appointment
      parameters:
        - name: id
          in: path
          required: true
          schema: {type: string}
      responses:
        "200":
          description: The appointment
          content:
            application/json:
              schema: {$ref: "#/components/schemas/Appointment"}
        "404":
          description: No such appointment, or not yours
          content:
            application/problem+json:
              schema: {$ref: "#/components/schemas/Problem"}
components:
  schemas:
    Appointment:
      type: object
      required: [id, starts_at, duration_minutes, status]
      properties:
        id: {type: string}
        starts_at: {type: string, format: date-time}
        duration_minutes: {type: integer, minimum: 5, examples: [20]}
        status: {type: string, enum: [booked, cancelled, done]}
    Problem:
      type: object
      required: [type, title, status]
      properties:
        type: {type: string}
        title: {type: string}
        status: {type: integer}
```

Ce qu'elle dit et qu'un exemple de JSON ne dirait pas : quels champs sont
**toujours** là (`required`), l'unité (`duration_minutes`), les valeurs
possibles, et la forme des erreurs.

**Avant ou après le code ?**

| | Description d'abord | Code d'abord |
|---|---|---|
| comment | on écrit le fichier, on en discute, puis on code | le fichier est produit depuis le code |
| bien pour | plusieurs équipes, des clients externes | une équipe, une API interne |
| le risque | le code s'en écarte | l'API ressemble au code |

Dans les deux cas, il manque la même chose : un **test** qui compare les
vraies réponses au fichier (leçon 6.4). Sans lui, la description est une
intention.

## Étape 7 — REST, gRPC ou GraphQL ?

**REST** est ce qu'on a fait jusqu'ici : des ressources et les méthodes de
HTTP.

**gRPC** décrit des **fonctions** dans un fichier `.proto`, d'où l'on génère
le client et le serveur. Les messages sont binaires, et un appel peut être un
flux : gRPC définit « four kinds of service method », dont trois avec flux.
Un navigateur ne sait pas le parler directement : « It is currently
impossible to implement the HTTP/2 gRPC spec in the browser » ; il faut
gRPC-Web et, en général, un intermédiaire.

**GraphQL** laisse le **client** écrire la forme de la réponse : il demande le
rendez-vous, le nom du médecin et l'adresse, en une requête. La contrepartie
est que le client choisit aussi le **travail** du serveur. La documentation
officielle conseille donc de borner la profondeur et la complexité des
requêtes.

| Ta situation | Choix |
|---|---|
| des clients que tu ne connais pas | **REST** : tout le monde sait l'appeler |
| des services internes, très bavards, en plusieurs langages | **gRPC** : clients générés, flux |
| beaucoup d'écrans différents sur des données très reliées, et une équipe pour s'en occuper | **GraphQL** |
| un ou deux écrans trop bavards | **REST + BFF** (leçon 6.6) |
| tu hésites | **REST** |

Ce qui **ne change pas** selon le choix : valider à la frontière, être
idempotent, vérifier les droits par objet, faire évoluer sans casser. Les
leçons du niveau valent pour les trois.

## La liste avant de publier

- [ ] Chaque action du tableau de l'étape 1 a une requête, et chaque
      empêchement a un statut et un `type` d'erreur.
- [ ] Toutes les listes sont paginées, avec une taille maximale.
- [ ] Chaque `POST` qui coûte accepte une clé d'idempotence.
- [ ] Les durées et les montants portent leur unité dans leur nom.
- [ ] Les dates sont au format RFC 3339, avec le fuseau.
- [ ] Un client qui demande l'objet d'un autre reçoit `404` ou `403`, et un
      test le prouve.
- [ ] Chaque client est identifiable : sans cela, pas d'arrêt de version
      possible (leçon 6.5).
- [ ] La description est vérifiée contre le serveur par un test.

## Sources

- IETF, [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html),
  méthodes et statuts ; citation de la section sur `202`.
- IETF, [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html).
- IETF, [RFC 6585 — Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html),
  `429` et `Retry-After`.
- IETF, [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html),
  le jeton dans l'en-tête plutôt que dans l'adresse.
- Google, [AIP-158 — Pagination](https://google.aip.dev/158), citations.
- OpenAPI Initiative, [OpenAPI Specification](https://spec.openapis.org/oas/latest.html).
- OWASP, [API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/).
- gRPC, [Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) et
  [The state of gRPC in the browser](https://grpc.io/blog/state-of-grpc-web/),
  citations.
- GraphQL, [Security](https://graphql.org/learn/security/), limites de
  profondeur et de complexité.
- PostgreSQL, [Row-wise comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON).
