# Guide — Modéliser les menaces avant d'écrire la route

La leçon 9.5 montre trois failles et leur remède. Ce guide donne la méthode
pour les trouver **avant** de coder, sur un dessin, en une heure. Il n'a pas
d'exercices. Les sorties d'outils ont été obtenues en les exécutant.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On vérifie la sécurité à la fin, en cherchant
des erreurs dans le code, alors que la plupart des failles sont des
questions que personne n'a posées en concevant.

**L'image.** Le propriétaire d'une boutique fait le tour avec quelqu'un qui
joue le voleur : « Et cette fenêtre ? Et si je me cache jusqu'à la
fermeture ? » Il n'a besoin d'aucun outil, seulement du plan et d'une liste
de questions.

**Les règles à retenir.**

1. Quatre questions : **que construit-on ? qu'est-ce qui peut mal tourner ?
   qu'en fait-on ? a-t-on bien travaillé ?**
2. On regarde d'abord **là où une donnée change de maître**.
3. **STRIDE** donne six questions à poser à chaque endroit.
4. Une menace reçoit une **décision** : réduire, éviter, transférer ou
   accepter. « On verra » n'en est pas une.
5. Chaque défense devient un **test**.

---

## Étape 1 — Que construit-on ?

Un laboratoire d'analyses publie ses résultats. On dessine les échanges, et
l'on trace une ligne là où la donnée passe de quelqu'un qu'on ne contrôle
pas à quelqu'un qu'on contrôle : la **frontière de confiance**.

```mermaid
flowchart LR
    patient[Patient] -->|1 - login, read a result| api[API]
    machine[Analyser] -->|2 - sends a result| api
    subgraph trusted [What we control]
        api -->|3 - SQL| db[(Results)]
        api -->|4 - e-mail: a result is ready| mail[Mail queue]
    end
    mail -->|5| provider[Mail provider]
```

Les flèches 1, 2 et 5 traversent la frontière : on commence par elles.

**Ce qu'on protège**, dans l'ordre : la confidentialité des résultats, leur
exactitude, puis la disponibilité. L'ordre vient du métier ; un site de
paris en aurait un autre.

## Étape 2 — Qu'est-ce qui peut mal tourner ?

STRIDE, un modèle de Microsoft, est une liste de six familles. Chacune
attaque une propriété :

| | Menace | La propriété visée | La question |
|---|---|---|---|
| **S** | *Spoofing*, usurper | l'identité | peut-on se faire passer pour un autre ? |
| **T** | *Tampering*, altérer | l'intégrité | peut-on changer la donnée en route ou au repos ? |
| **R** | *Repudiation*, nier | la preuve | pourra-t-on prouver qui a fait quoi ? |
| **I** | *Information disclosure*, divulguer | la confidentialité | qui peut lire sans y avoir droit ? |
| **D** | *Denial of service*, empêcher | la disponibilité | peut-on bloquer le service ? |
| **E** | *Elevation of privilege*, s'élever | l'autorisation | peut-on obtenir plus de droits ? |

On prend chaque flèche, et l'on pose les six questions. La plupart n'ont pas
de réponse intéressante ; on passe vite.

| # | Flèche | Menace | Ce qui arrive |
|---|---|---|---|
| M1 | 1 | I | un patient change le numéro dans l'adresse et lit le résultat d'un autre |
| M2 | 1 | S | quelqu'un essaie mille mots de passe |
| M3 | 2 | S, T | un faux automate envoie un faux résultat |
| M4 | 2 | T | un vrai message est capturé et renvoyé |
| M5 | 3 | E | une recherche transforme le nom du patient en SQL |
| M6 | 5 | I | le courriel contient le résultat, et il est lu par d'autres |
| M7 | 3 | R | un technicien corrige un résultat, puis le nie |
| M8 | 1 | D | un script demande mille PDF par minute |

**Une bonne menace raconte une histoire** : qui, par où, avec quel effet.
« Problème de sécurité sur l'API » ne permet aucune décision.

## Étape 3 — Qu'en fait-on ?

On range par **effet** et par **facilité**, sans calcul savant : trois
niveaux suffisent pour savoir par quoi commencer.

| # | Effet | Facilité | Décision | Défense |
|---|---|---|---|---|
| M1 | grave | très facile | **réduire** | le patient est dans la requête SQL ; `404` sinon |
| M3 | grave | moyenne | **réduire** | signature avec un secret par automate |
| M5 | grave | facile | **réduire** | paramètres SQL ; rôle sans droit d'écriture pour la lecture |
| M6 | grave | facile | **éviter** | le courriel dit « un résultat est prêt », sans le contenu |
| M4 | moyen | moyenne | **réduire** | date signée, identifiant accepté une seule fois |
| M2 | grave | moyenne | **transférer** | un service d'identité, avec second facteur |
| M7 | moyen | facile | **réduire** | journal d'audit, dans la même transaction (leçon 10.5) |
| M8 | faible | facile | **réduire** | limite par patient, `429` |

**Regarde M6.** La meilleure défense n'a pas de code : on a **retiré** la
donnée. Ce qui n'est pas envoyé, pas copié, pas gardé, ne fuit pas.

**Accepter est permis**, à deux conditions : c'est écrit, et c'est quelqu'un
qui en a l'autorité qui le signe.

## Étape 4 — A-t-on bien travaillé ?

Chaque ligne devient un test qui **joue l'attaque**. Pour M1, avec un serveur
réduit au nécessaire :

```go
package results

import (
    "io"
    "net/http"
    "net/http/httptest"
    "testing"
)

// owners says whose result it is: 8812 belongs to paul.
var owners = map[string]string{"8811": "awa", "8812": "paul"}

// read answers only when the result belongs to the caller. The header
// stands for an identity already checked before this function.
func read(w http.ResponseWriter, r *http.Request) {
    if owner, ok := owners[r.PathValue("id")]; !ok || owner != r.Header.Get("X-Patient") {
        http.Error(w, "no such result", http.StatusNotFound)
        return
    }
    io.WriteString(w, "glucose: 0.9 g/L")
}

func TestPatientCannotReadAnotherResult(t *testing.T) {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /results/{id}", read)
    get := func(id string) *httptest.ResponseRecorder {
        r := httptest.NewRequest("GET", "/results/"+id, nil)
        r.Header.Set("X-Patient", "awa")
        w := httptest.NewRecorder()
        mux.ServeHTTP(w, r)
        return w
    }
    if got := get("8811").Code; got != http.StatusOK {
        t.Fatalf("own result: %d", got)
    }
    other, missing := get("8812"), get("9999")
    if other.Code != http.StatusNotFound || other.Body.String() != missing.Body.String() {
        t.Fatalf("another patient's result differs from a missing one: %d %q", other.Code, other.Body)
    }
}
```

La dernière vérification est la plus fine : « pas à toi » et « n'existe pas »
doivent donner **la même réponse, au caractère près**.

---

## Les dépendances : le code des autres

Une application Go contient surtout du code qu'on n'a pas écrit.
`govulncheck` compare les dépendances à la base de vulnérabilités de Go, et
« only surfaces vulnerabilities that actually affect you, based on which
functions in your code are transitively calling vulnerable functions ».

**Vérification.** Deux programmes dépendent de la même version vulnérable,
`golang.org/x/text@v0.3.7`. Le premier appelle la fonction touchée :

```text
Vulnerability #1: GO-2022-1059
    Denial of service via crafted Accept-Language header in
    golang.org/x/text/language
    Found in: golang.org/x/text@v0.3.7
    Fixed in: golang.org/x/text@v0.3.8
      #1: main.go:10:46: a.main calls language.ParseAcceptLanguage

Your code is affected by 1 vulnerability from 1 module.
```

(sortie abrégée ; le programme rend le code 3). Le second utilise le même
paquet, sans cette fonction :

```text
No vulnerabilities found.

Your code is affected by 0 vulnerabilities.
This scan also found 1 vulnerability in packages you import and 2
vulnerabilities in modules you require, but your code doesn't appear to call
these vulnerabilities.
```

Il rend 0. C'est ce qui rend l'outil utilisable à **chaque** changement : il
se tait quand il n'y a rien à faire.

**Sa limite.** Il ne connaît que les failles **publiées**, et rien de **tes**
erreurs. M1 lui est invisible.

## Ce qui tourne à chaque changement

| Vérification | Trouve |
|---|---|
| `go vet ./...` | des erreurs courantes |
| `go test -race ./...` | deux goroutines sur la même donnée |
| `govulncheck ./...` | des failles connues, appelées |
| les tests d'attaque de l'étape 4 | le retour d'une faille déjà traitée |
| `go test -fuzz=…`, la nuit | une entrée qui fait paniquer |
| une recherche de secrets dans les fichiers | une clé ajoutée par erreur |

## Quand recommencer

Une heure suffit pour une fonctionnalité. On refait l'exercice quand
**le dessin change** : une nouvelle flèche, un nouveau type d'utilisateur, une
donnée plus sensible. Une correction de couleur n'en a pas besoin.

## Les erreurs qui reviennent

- **Inviter seulement des développeurs.** La personne de l'accueil sait que les
  patients se prêtent leur téléphone.
- **Chercher l'attaquant génial.** La plupart des fuites viennent d'un numéro
  changé dans une adresse, ou d'un courriel envoyé à la mauvaise personne.
- **Une liste de soixante menaces.** Les huit premières, traitées et testées,
  valent mieux.
- **Ranger le document.** Il vit avec le code, et chaque menace cite son test.

## Sources

- OWASP, [Threat Modeling](https://owasp.org/www-community/Threat_Modeling) :
  les quatre questions.
- Microsoft, [STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- OWASP, [API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/).
- Go, [Vulnerability Management](https://go.dev/doc/security/vuln/), citation ;
  [Security Best Practices](https://go.dev/doc/security/best-practices) ;
  [GO-2022-1059](https://pkg.go.dev/vuln/GO-2022-1059).
