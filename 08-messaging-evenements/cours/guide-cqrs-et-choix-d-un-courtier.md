# Guide — CQRS, et choisir (ou non) un courtier de messages

Les leçons du niveau 8 expliquent comment publier et recevoir sans perdre.
Deux questions restent : faut-il **séparer** la lecture de l'écriture, et
**dans quoi** faire passer les messages ? Ce guide n'a pas d'exercices. Tout
le SQL a été exécuté sur PostgreSQL 17.

## L'essentiel en deux minutes

**Le problème, en une phrase.** On installe Kafka et l'on parle de CQRS parce
qu'un article le faisait, pour une application qui envoie deux cents
courriels par jour.

**L'image.** Une cuisine de restaurant. Le registre des achats et la carte
affichée en salle parlent des mêmes plats, mais pas de la même façon : deux
documents pour deux lecteurs. Et pour transmettre les commandes, un fil avec
des pinces suffit longtemps avant le tapis roulant.

**Les règles à retenir.**

1. CQRS veut dire **deux modèles**, pas deux bases, ni des événements.
2. On monte **un degré à la fois**, et on s'arrête dès que ça suffit.
3. **Une table PostgreSQL est une file** correcte pour beaucoup
   d'applications.
4. Une **file** répartit du travail ; un **journal** raconte ce qui s'est
   passé, à autant de lecteurs qu'on veut.
5. Aucun courtier ne dispense de l'outbox ni de l'abonné idempotent.

---

## 1. CQRS, sans la légende

**Ce que c'est.** *Command Query Responsibility Segregation* : « you can use a
different model to update information than the model you use to read
information » (Martin Fowler).

**Pourquoi l'envie vient.** L'écriture et la lecture n'ont pas les mêmes
besoins :

| | Écrire | Lire |
|---|---|---|
| forme | des agrégats, petits, avec des règles | des écrans : dix tables mélangées |
| ce qui compte | ne jamais être faux | être rapide |
| volume | faible, en général | élevé |

Un seul modèle pour les deux devient un objet avec trente champs, dont la
moitié ne sert qu'à l'affichage.

**L'avertissement du même auteur.** « For most systems CQRS adds risky
complexity », et il ne devrait servir que « on specific portions of a system
[…] and not the system as a whole ».

### Les quatre degrés

| Degré | Ce qu'on fait | Retard de la lecture | Prix |
|---|---|---|---|
| 0 | un seul modèle | aucun | aucun |
| 1 | des **requêtes de lecture** à part, sur les mêmes tables | aucun | un fichier de plus |
| 2 | une **table de lecture**, mise à jour dans la même transaction | aucun | chaque écriture est plus lente |
| 3 | une vue construite **par des événements** | oui | tout le niveau 8 |

Le degré 1 est presque gratuit et règle la majorité des cas : les agrégats
servent à écrire, et les écrans lisent par des `SELECT` faits pour eux.

### Le degré 2, en entier

Un site de critiques affiche la note moyenne de chaque livre. La calculer à
chaque affichage devient lent. On garde le total à côté :

```sql
CREATE TABLE books (id bigint PRIMARY KEY, title text NOT NULL);

-- The write side: the rule is here. One vote per reader, 1 to 5 stars.
CREATE TABLE ratings (
    book   bigint NOT NULL REFERENCES books,
    reader text   NOT NULL,
    stars  int    NOT NULL CHECK (stars BETWEEN 1 AND 5),
    PRIMARY KEY (book, reader)
);

-- The read side: what the screen shows. It can be rebuilt from ratings.
CREATE TABLE book_scores (
    book  bigint PRIMARY KEY REFERENCES books,
    votes int    NOT NULL,
    total int    NOT NULL
);
```

Chaque vote écrit des deux côtés, dans une transaction :

```sql
BEGIN;
INSERT INTO ratings VALUES (1, 'awa', 5);
INSERT INTO book_scores VALUES (1, 1, 5)
ON CONFLICT (book) DO UPDATE
SET votes = book_scores.votes + 1, total = book_scores.total + EXCLUDED.total;
COMMIT;
```

Après un second vote, de 2 étoiles, l'écran lit une seule ligne :

```text
       title       | votes | score
-------------------+-------+-------
 Things Fall Apart |     2 |   3.5
```

**Ce qu'on garde en plus : un contrôle.** Une copie peut diverger, à cause
d'un correctif fait à la main ou d'un chemin oublié. Cette requête doit
toujours rendre zéro ligne, et s'exécute chaque nuit :

```sql
SELECT s.book FROM book_scores s
JOIN (SELECT book, count(*) AS votes, sum(stars) AS total
      FROM ratings GROUP BY book) r USING (book)
WHERE (s.votes, s.total) IS DISTINCT FROM (r.votes, r.total);
```

**Sa limite.** Tous les votes d'un même livre modifient **la même ligne** de
`book_scores` : ils s'attendent. Si c'est le livre de l'année et que cela se
**mesure**, c'est une raison de passer au degré 3.

### Ce que CQRS n'est pas

- **Ce n'est pas l'event sourcing.** On peut faire l'un sans l'autre. Le
  degré 2 ne contient aucun événement.
- **Ce ne sont pas deux bases.** Deux tables suffisent.
- **Ce n'est pas un dossier `commands/` et un dossier `queries/`** autour du
  même modèle : on a alors le prix, sans le gain.

---

## 2. File ou journal

Tous les courtiers ne rangent pas les messages de la même façon.

**La file.** Un message est **remis à un** lecteur ; une fois acquitté, il
disparaît. Elle sert à **répartir du travail**.

**Le journal.** Les messages restent, dans l'ordre. Chaque lecteur garde
**sa** position, et peut revenir en arrière. Il sert à **raconter** à
plusieurs lecteurs, y compris à ceux qui arriveront l'an prochain.

```text
file :     [m3][m2][m1] ──► un des travailleurs prend m1, puis m1 n'existe plus

journal :  m1 m2 m3 m4 m5 ──►
               ▲        ▲
            facturation  statistiques      chacun sa position
```

| Besoin | File | Journal |
|---|---|---|
| envoyer 10 000 courriels avec cinq travailleurs | **oui** | possible |
| un nouvel abonné relit toute l'année | non | **oui** |
| retarder un message, réessayer un seul | **simple** | à construire |
| garder l'ordre pour un client donné | difficile à plusieurs travailleurs | **oui**, par clé |

---

## 3. Commencer par une table

Si l'application a déjà PostgreSQL, elle a déjà une file :

```sql
CREATE TABLE jobs (
    id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind     text        NOT NULL,
    body     jsonb       NOT NULL,
    run_at   timestamptz NOT NULL DEFAULT now(),
    attempts int         NOT NULL DEFAULT 0
);
CREATE INDEX jobs_due ON jobs (run_at, id);
```

Un travailleur prend **un** travail, et le garde le temps de sa transaction :

```sql
BEGIN;
DELETE FROM jobs
WHERE id = (
    SELECT id FROM jobs
    WHERE run_at <= now()
    ORDER BY run_at, id
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
RETURNING id, kind, body;
-- do the work here
COMMIT;
```

**Ce qui se passe en cas de panne.** La transaction est annulée, la ligne
n'est pas supprimée, un autre la reprendra. C'est un acquittement, sans
courtier.

**Vérifié avec deux travailleurs en même temps.** Le premier tient le travail
1 pendant deux secondes. Le second n'attend pas et prend le 2 :

```text
B 2
A 1
```

**Ce qu'on gagne.** Ajouter un travail dans la **même transaction** que le
changement : l'outbox et la file sont une seule table. Et rien de nouveau à
exploiter, à sauvegarder, à surveiller.

**Ce qui la met en difficulté.**

- un travail **long** tient une transaction ouverte, ce qui gêne le nettoyage
  de toute la base. Pour eux, on marque la ligne « prise jusqu'à 10 h 05 »,
  puis on travaille hors transaction (un bail, leçon 9.6) ;
- un débit très élevé : chaque travail est une insertion **et** une
  suppression. À mesurer sur ta machine, pas à deviner ;
- des lecteurs dans d'autres applications : leur ouvrir ta base serait pire
  que d'installer un courtier.

**Et `LISTEN` / `NOTIFY` ?** C'est une sonnette, pas une file : un programme
déconnecté ne reçoit pas ce qui a été annoncé pendant son absence. Utile pour
réveiller un travailleur plus vite ; la table reste la vérité.

---

## 4. Trois courtiers, d'après leur documentation

| | RabbitMQ | Kafka | NATS |
|---|---|---|---|
| modèle de base | **file** | **journal** | diffusion immédiate ; journal avec JetStream |
| après lecture | supprimé quand il est acquitté | gardé pendant la durée choisie | cœur : jamais gardé ; JetStream : selon le réglage |
| ordre | celui de la file | garanti **par partition** | selon le flux |
| ce qu'il sait bien faire | aiguiller, réessayer, lettres mortes | gros débits, relecture, beaucoup de lecteurs | très léger ; du simple signal au flux gardé |

Quelques précisions utiles, chacune tirée de la documentation :

- **Kafka.** « Events are not deleted after consumption » : on règle une durée
  de garde. Les événements de **même clé** vont dans la même partition, et
  une partition est lue dans l'ordre d'écriture. Choisir la clé (le client ?
  la commande ?) est donc une décision de **conception** : c'est elle qui dit
  ce qui restera ordonné.
- **RabbitMQ.** Une file est « an ordered collection of messages ». Avec
  plusieurs travailleurs, ils **finissent** pourtant dans un autre ordre. Il
  propose aussi des *streams*, un journal « that can be repeatedly read until
  they expire ».
- **NATS.** Sans JetStream, un message n'est remis qu'aux abonnés connectés,
  « at most once, never replayed ». Avec JetStream, « at-least-once ».

**Ce qu'aucun ne fait pour toi.** Écrire dans ta base et dans le courtier en
une fois (leçon 8.2). Empêcher un doublon après une panne de **ton** programme
(leçon 8.3). Traduire l'ancien format (leçon 8.6).

---

## 5. Décider

```text
Ai-je besoin de la réponse maintenant ?
  └─ oui ──► un appel. Pas de message.
  └─ non
      Le travail reste-t-il dans la même application ?
        └─ oui ──► une table `jobs`.
        └─ non : d'autres applications doivent savoir
            Un nouvel abonné devra-t-il relire le passé ?
              └─ non ──► une file (RabbitMQ)
              └─ oui ──► un journal (Kafka, streams, JetStream)
```

**Trois situations.**

| Situation | Choix | Parce que |
|---|---|---|
| une école envoie des bulletins par courriel, 900 élèves | table `jobs` | une application, un envoi par trimestre |
| un transporteur : six applications, des règles de réessai différentes | RabbitMQ | aiguiller et réessayer est son métier |
| un opérateur : des millions d'appels par jour, lus par la facturation, la fraude et les statistiques | Kafka | plusieurs lecteurs, relecture, ordre par abonné |

**Le coût à écrire dans l'ADR.** Un courtier est un système à sauvegarder, à
mettre à jour, à surveiller et à savoir réparer la nuit. Si personne dans
l'équipe ne sait le faire, c'est une ligne de la décision, pas un détail.

## Avant de mettre en production

- [ ] Chaque message a un identifiant, une version et une date.
- [ ] Chaque abonné a été testé avec le **même message deux fois**.
- [ ] Le nombre d'essais est borné, et l'échec final va aux lettres mortes.
- [ ] Une alerte porte sur **l'âge du plus vieux message**, plus parlant que
      le nombre.
- [ ] On sait qui relit les lettres mortes, et comment les rejouer.
- [ ] La clé d'ordre est écrite, avec sa raison.
- [ ] Une vue peut être effacée et reconstruite, et on l'a déjà fait.

## Sources

- Martin Fowler, [CQRS](https://martinfowler.com/bliki/CQRS.html), citations.
- PostgreSQL, [`SELECT` … `SKIP LOCKED`](https://www.postgresql.org/docs/current/sql-select.html)
  et [`NOTIFY`](https://www.postgresql.org/docs/current/sql-notify.html).
- Apache Kafka, [Introduction](https://kafka.apache.org/intro), citation ;
  partitions, clés et durée de garde.
- RabbitMQ, [Queues](https://www.rabbitmq.com/docs/queues),
  [Consumer Acknowledgements](https://www.rabbitmq.com/docs/confirms),
  [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) et
  [Streams](https://www.rabbitmq.com/docs/streams), citations.
- NATS, [JetStream](https://docs.nats.io/nats-concepts/jetstream), citations.
