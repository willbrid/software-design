# Guide — Les données personnelles, dans la conception

Une plateforme qui sert des organisations garde des noms, des téléphones, des
habitudes. La loi en parle, et la plupart de ses demandes se règlent **au
moment du modèle de données**. Ce guide les traduit en décisions de
conception. Il n'a pas d'exercices. Le SQL a été exécuté sur PostgreSQL 17.

> Ce guide explique comment **concevoir** pour pouvoir obéir à la loi. Il ne
> dit pas **quelle** loi s'applique à toi, ni pour combien de temps garder
> une facture. Ces questions vont à un juriste.

## L'essentiel en deux minutes

**Le problème, en une phrase.** Une cliente demande l'effacement de ses
données, et l'on découvre son nom dans onze tables, trois exports, les
journaux et un outil de courriels.

**L'image.** Un cabinet médical de papier. Si chaque dossier est dans **une**
armoire, on sait le retrouver, le copier, le détruire. S'il en traîne des
photocopies dans chaque tiroir, plus personne ne peut promettre quoi que ce
soit.

**Les règles à retenir.**

1. **La donnée qu'on ne demande pas** ne fuit pas, ne s'exporte pas, ne
   s'efface pas.
2. Chaque donnée a une **raison** et une **durée**, écrites.
3. Le nom vit à **un seul endroit** ; ailleurs, on garde un identifiant.
4. Effacer n'est pas tout supprimer : ce que la loi oblige à garder reste.
5. Une sauvegarde **ressuscite** les effacés, si l'on n'y pense pas.

---

## 1. De quoi parle-t-on ?

Le règlement européen (RGPD) définit la donnée à caractère personnel comme
« toute information se rapportant à une personne physique identifiée ou
identifiable ». Le mot important est le dernier. Un numéro de membre, une
adresse IP liée à un compte, une position : si l'on peut remonter à la
personne, même **indirectement**, c'en est une.

**Quelle loi ?** Cela dépend des personnes et du pays, pas de l'endroit où
tourne le serveur seulement. L'Union européenne a le RGPD. Beaucoup de pays
ont la leur ; le Cameroun, par exemple, a la loi n° 2024/017 du 23 décembre
2024. Ce guide s'appuie sur le texte du RGPD, parce qu'il est public et
détaillé. Les **mécanismes** de conception servent partout ; les durées et
les obligations exactes se vérifient dans la loi applicable.

**Deux rôles.** Dans une plateforme, l'organisation cliente décide
généralement **pourquoi** les données sont traitées : le RGPD l'appelle
*responsable du traitement*. La plateforme agit pour son compte : c'est un
*sous-traitant*. Conséquence concrète : quand un membre écrit à la
plateforme, c'est souvent à l'organisation de décider, et à la plateforme de
lui donner les moyens de le faire.

## 2. Ce que les principes demandent au modèle

| Le texte dit (article 5) | La conception répond |
|---|---|
| données « adéquates, pertinentes et limitées à ce qui est nécessaire » | pas de colonne « au cas où » |
| utilisées pour la finalité annoncée | la raison est écrite avec la colonne |
| « exactes et, si nécessaire, tenues à jour » | un seul endroit où corriger |
| gardées pas plus que nécessaire | une durée par table, et un travail qui l'applique |
| sécurité | droits, chiffrement, isolement (leçons 9.5 et 10.1) |
| pouvoir le **démontrer** | un journal (leçon 10.5), un registre |

Et l'article 25 ajoute que « par défaut, seules les données à caractère
personnel qui sont nécessaires » sont traitées. **Par défaut** : la case est
décochée, le profil est privé.

### Le registre, dans la base

L'inventaire dans un tableur est faux au bout d'un mois. On peut l'écrire
**sur les colonnes** :

```sql
COMMENT ON COLUMN patients.phone IS
    'personal; appointment reminders; erased 1 year after the last visit';
```

Et demander à la base ce qui n'a pas été classé :

```sql
SELECT c.relname AS "table", a.attname AS "column"
FROM pg_attribute a JOIN pg_class c ON c.oid = a.attrelid
WHERE c.relkind IN ('r', 'p') AND c.relnamespace = 'public'::regnamespace
  AND a.attnum > 0 AND NOT a.attisdropped
  AND col_description(c.oid, a.attnum) IS NULL
ORDER BY c.relname, a.attnum;
```

Un test d'intégration qui échoue si cette liste n'est pas vide oblige à se
poser la question **le jour où l'on ajoute la colonne**.

## 3. Un modèle qui sait oublier

Un cabinet garde des patients, des factures et des messages :

```sql
CREATE TABLE patients (
    id         bigint PRIMARY KEY,
    name       text NOT NULL,
    phone      text,
    left_on    date,
    erased_at  timestamptz
);
CREATE TABLE invoices (
    number     text PRIMARY KEY,
    patient    bigint NOT NULL REFERENCES patients,
    issued_on  date   NOT NULL,
    name       text   NOT NULL,  -- copied: an invoice never changes
    amount     bigint NOT NULL
);
CREATE TABLE messages (
    id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient bigint NOT NULL REFERENCES patients ON DELETE CASCADE,
    sent_at timestamptz NOT NULL,
    body    text NOT NULL
);
CREATE TABLE erasures (
    patient bigint PRIMARY KEY,
    done_at timestamptz NOT NULL DEFAULT now()
);
```

On décide **table par table**, avec le métier et le juriste :

| Table | Raison | Après le départ |
|---|---|---|
| `patients` | soigner, rappeler | on vide le nom et le téléphone, on garde la ligne |
| `messages` | rappeler | on supprime |
| `invoices` | obligation comptable | on garde, nom compris, jusqu'à la durée légale |
| `erasures` | prouver, et refaire après une restauration | on garde l'identifiant seul |

La troisième ligne surprend souvent. Le droit à l'effacement a des
exceptions : il ne s'applique pas quand le traitement est nécessaire « pour
respecter une obligation légale » (article 17, paragraphe 3).

### Effacer

```sql
BEGIN;
DELETE FROM messages WHERE patient = 7;
UPDATE patients SET name = 'erased', phone = NULL, erased_at = now()
WHERE id = 7;
INSERT INTO erasures (patient) VALUES (7) ON CONFLICT DO NOTHING;
COMMIT;
```

Ce qui reste, après exécution :

```text
 id |  name   |   phone   | erased
----+---------+-----------+--------
  7 | erased  |           | t
  8 | Paul E. | 677000002 | f

   number   |  name   | amount
------------+---------+--------
 F-2026-104 | Awa N.  |  15000
 F-2026-105 | Paul E. |   9000
```

**Pourquoi ne pas supprimer la ligne.** La facture y fait référence, et les
statistiques comptent des patients.

**Anonyme, ou pseudonyme ?** Ne dis pas trop vite « anonymisé ». Tant que la
facture 104 relie encore le patient 7 à un nom, il est identifiable **par
qui a accès aux factures**. Le RGPD parle de *pseudonymisation* quand on a
besoin de recourir « à des informations supplémentaires », gardées
séparément, pour retrouver la personne : ces données restent personnelles. D'où un droit
d'accès aux factures plus étroit que le reste.

### Donner une copie

La portabilité demande « un format structuré, couramment utilisé et lisible
par machine » (article 20). Si le modèle est propre, c'est une requête :

```sql
SELECT jsonb_build_object(
    'patient',  (SELECT to_jsonb(p) - 'erased_at' FROM patients p WHERE id = 7),
    'invoices', (SELECT coalesce(jsonb_agg(to_jsonb(i) ORDER BY issued_on), '[]')
                 FROM invoices i WHERE patient = 7),
    'messages', (SELECT coalesce(jsonb_agg(to_jsonb(m) ORDER BY sent_at), '[]')
                 FROM messages m WHERE patient = 7)
);
```

**La précaution.** Vérifier **qui** demande. Un export envoyé à la mauvaise
personne est une fuite, organisée par nous.

### Appliquer les durées

Une durée que rien n'applique n'est qu'une intention. Un travail de nuit,
par petits lots (leçon 11.5), cherche ceux qui sont partis depuis plus d'un
an et appelle **le même code** d'effacement. Un seul chemin à tester.

## 4. Là où la donnée se cache

Le schéma n'est que la partie visible.

| Endroit | Le risque | La conception |
|---|---|---|
| **journaux applicatifs** | un nom, un téléphone, un corps de requête | n'écrire que des identifiants ; durée courte |
| **journal d'audit** | immuable, donc ineffaçable | des identifiants seulement (leçon 10.5) |
| **événements** | gardés, relus, copiés chez d'autres | l'identifiant, pas le nom ; sinon une durée |
| **recherche, cache, statistiques** | des copies oubliées | reconstruites depuis la source |
| **environnement d'essai** | une copie de la production, sans ses protections | des données **fabriquées** |
| **prestataires** (courriel, SMS) | leurs propres copies | les lister ; leur transmettre l'effacement |
| **exports téléchargés** | sur un ordinateur portable | un lien qui expire, et une trace |

### Les sauvegardes

On ne modifie pas une sauvegarde. Si l'on restaure celle d'il y a dix jours,
Awa **revient**. C'est le rôle de la table `erasures`, copiée hors de la
base : après toute restauration, on rejoue les effacements **avant** de
rouvrir. Et les sauvegardes ont une durée, elles aussi.

L'autre voie est de chiffrer les données de chacun avec **sa** clé, et de
détruire la clé : les copies deviennent illisibles partout en même temps. Il
faut alors gérer et sauvegarder ces clés, séparément. C'est puissant, et
c'est du travail.

## 5. Le jour de la fuite

L'article 33 demande de notifier l'autorité dans les meilleurs délais et, si
possible, **72 heures** au plus tard après en avoir pris connaissance, sauf
si un risque pour les personnes est peu probable. On ne conçoit pas cela ce
jour-là. Il faut déjà savoir répondre à :

- **Qui** est concerné ? Les lectures sensibles sont-elles journalisées ?
- **Quelles** données ? Le registre le dit.
- **Depuis quand ?** Les journaux remontent-ils assez loin ?
- **Qui prévenir ?** Pour chaque organisation, un contact à jour.

## 6. Quand une organisation s'en va

Un client qui part demande la même chose, en plus grand :

```text
résiliation ──► lecture seule ──► export complet ──► délai annoncé ──► suppression
                                                       (il peut revenir)     │
                                                                             ▼
                                                     preuve : date, tables, volumes
```

`tenant_id` dans **chaque** table (leçon 10.1) rend l'export et la
suppression possibles par une boucle. Une seule table sans cette colonne, et
il faut enquêter.

## La liste, à la conception

- [ ] Chaque colonne personnelle a une raison et une durée.
- [ ] On a retiré au moins une donnée qu'on demandait « au cas où ».
- [ ] Les noms vivent à un endroit ; les copies volontaires sont listées.
- [ ] L'effacement est **un** code, testé, appelé par la demande et par la
      purge.
- [ ] L'export existe, et vérifie qui demande.
- [ ] La restauration rejoue les effacements, et on l'a essayé.
- [ ] L'environnement d'essai ne contient personne de réel.
- [ ] Un juriste a relu les durées.

## Sources

- Union européenne, [Règlement (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/fra)
  (RGPD), articles 4, 5, 17, 20, 25 et 33 ; citations.
- CNIL, [le texte du règlement, par chapitre](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre2).
- CIO Mag, [La protection des données à caractère personnel au Cameroun, à la
  lecture de la loi du 23 décembre 2024](https://cio-mag.com/la-protection-des-donnees-a-caractere-personnel-au-cameroun-a-la-lecture-de-la-loi-du-23-decembre-2024/) :
  source **secondaire** pour la loi n° 2024/017 ; le texte officiel est à
  consulter au Journal officiel.
- PostgreSQL, [`COMMENT`](https://www.postgresql.org/docs/current/sql-comment.html)
  et [fonctions d'information](https://www.postgresql.org/docs/current/functions-info.html)
  (`col_description`).
