# Guide — Le dossier d'architecture, et le relier aux onze niveaux

La leçon 11.6 montre une architecture comme une liste de décisions. Ce guide
montre le **document** qui les porte, écrit en entier pour un petit système,
puis comment le relire, comment y suivre la dette, et où chaque niveau du
cours y trouve sa place. Il n'a pas d'exercices.

## L'essentiel en deux minutes

**Le problème, en une phrase.** Le document d'architecture fait soixante
pages, date de deux ans, et personne n'ose dire qu'il est faux.

**L'image.** Le plan affiché à l'entrée d'un hôpital. Il ne montre ni les
tuyaux ni les prises. Il répond à quatre questions de visiteur, il tient sur
un mur, et on le change quand un service déménage.

**Les règles à retenir.**

1. Un dossier répond à **des lecteurs précis**, pas à un modèle de document.
2. Il dit **pourquoi** ; le code dit déjà comment.
3. Chaque qualité demandée a un **nombre**, et chaque nombre une décision.
4. Les risques et la dette sont **dedans**, avec un nom et une date.
5. Il vit dans le dépôt, et se relit à date fixe. Court, il restera vrai.

---

## 1. Le plan : arc42, réduit à ce qui sert

arc42 est un modèle libre en douze sections. On le prend comme une **liste de
questions**, pas comme un formulaire.

| # | Section arc42 | La question | Pour un petit système |
|---|---|---|---|
| 1 | Introduction et objectifs | à quoi cela sert, pour qui ? | une demi-page |
| 2 | Contraintes | qu'est-ce qui nous est imposé ? | une liste |
| 3 | Contexte et périmètre | qui est autour ? | un diagramme |
| 4 | Stratégie | quelles sont les 3 ou 4 grandes idées ? | un paragraphe |
| 5 | Vue des blocs | de quoi est-ce fait ? | un diagramme |
| 6 | Vue d'exécution | que se passe-t-il, dans l'ordre ? | les 1 à 3 cas difficiles |
| 7 | Déploiement | où cela tourne-t-il ? | un diagramme ou six lignes |
| 8 | Concepts transversaux | quelles règles valent partout ? | une liste |
| 9 | Décisions | qu'a-t-on choisi, et refusé ? | les ADR |
| 10 | Exigences de qualité | à quoi verra-t-on que c'est bon ? | un tableau chiffré |
| 11 | Risques et dette | qu'est-ce qui nous inquiète ? | un tableau |
| 12 | Glossaire | que veulent dire les mots ? | dix lignes |

Une section sans contenu utile se **supprime**. « Sans objet », répété huit
fois, apprend aux gens à ne plus lire.

---

## 2. Un dossier complet

Le système : la prise de rendez-vous d'une mairie, pour les cartes d'identité.
Les nombres sont ceux de l'exemple.

### Objectifs (1) et contraintes (2)

> Les habitants prennent rendez-vous sans se déplacer. Les agents voient leur
> journée. La mairie veut supprimer la file de 6 h du matin.

- **Contraintes** : deux développeurs ; un serveur loué par la mairie, un
  second dans une autre ville ; beaucoup d'habitants n'ont qu'un téléphone et
  un réseau lent.

### Qualités (10) : avant de dessiner

| # | Qualité | Le nombre | Comment on le mesure |
|---|---|---|---|
| Q1 | exactitude | jamais deux personnes sur un créneau | test à 50 demandes simultanées |
| Q2 | tenue à l'ouverture du mois | 3 000 personnes en 10 minutes | test de charge, avant chaque ouverture |
| Q3 | réseau lent | page utile sous 100 Ko | contrôle à chaque changement |
| Q4 | perte après sinistre | au plus 5 minutes | restauration mensuelle |
| Q5 | confidentialité | un habitant ne voit que ses rendez-vous | test d'attaque |

**Q2, vérifié de tête** (leçon 11.1) : 3 000 personnes × 6 pages / 600 s = **30
pages par seconde**. Un programme et une base suffisent largement. Ce calcul
d'une ligne évite un trimestre de travail.

### Contexte (3)

```mermaid
flowchart LR
    resident[Resident] -->|books, cancels| app[Town hall booking]
    clerk[Clerk] -->|sees the day, marks a no-show| app
    app -->|reminder the day before| sms[SMS provider]
    app -->|checks the agents| directory[Town hall directory]
```

### Stratégie (4)

Un seul programme Go et une base PostgreSQL. Les règles du créneau sont dans la
base, parce que c'est elle qui voit toutes les demandes. Les SMS partent en
arrière-plan. Les pages sont produites par le serveur, pour les réseaux lents.

### Blocs (5)

```mermaid
flowchart TB
    web[web: pages and forms] --> booking
    web --> agenda
    subgraph program [One Go program]
        web
        booking[booking: slots, rules]
        agenda[agenda: the clerk's day]
        reminders[reminders: what to send, and when]
    end
    agenda --> booking
    reminders --> booking
    booking --> db[(PostgreSQL)]
    reminders --> sms[SMS provider]
```

Les flèches sont des **dépendances** : `booking` ne dépend de personne. Un test
le vérifie (leçon 7.5).

### Exécution (6) : le cas difficile

On ne dessine que ce qui n'est pas évident. Ici, deux personnes choisissent le
même créneau :

```mermaid
sequenceDiagram
    participant A as Resident A
    participant B as Resident B
    participant P as Program
    participant D as PostgreSQL
    A->>P: book slot 9:00
    B->>P: book slot 9:00
    P->>D: INSERT booking (A) and reminder
    P->>D: INSERT booking (B) and reminder
    D-->>P: A is stored
    D-->>P: B violates the unique slot
    P-->>A: 201, booked
    P-->>B: 409, taken, with the three nearest free slots
```

Le diagramme porte une décision du métier, dans sa dernière ligne : on ne dit
pas seulement « pris », on **propose**.

### Déploiement (7)

| Où | Quoi |
|---|---|
| serveur A, à la mairie | le programme, PostgreSQL |
| serveur B, autre ville, **autres mots de passe** | le journal archivé, toutes les 5 minutes ; une sauvegarde par nuit |
| remise en service sur B | 2 heures, mesurées en restaurant |

### Concepts transversaux (8)

- Tout `POST` porte une clé d'idempotence.
- Les dates sont gardées avec leur fuseau, et affichées à l'heure de la mairie.
- Aucun nom ni téléphone dans les journaux.
- Chaque appel vers l'extérieur a un délai.

### Décisions (9)

| ADR | Décision | Écarté | À revoir si |
|---|---|---|---|
| 1 | l'unicité du créneau est une contrainte de la base | un verrou dans le programme : inutile avec deux instances | un créneau accueille plusieurs personnes |
| 2 | un seul programme | un service de rappels : deux développeurs | une autre ville partage le système |
| 3 | pages produites par le serveur | une application mobile : mise à jour, taille, réseau | les agents demandent à travailler hors ligne |
| 4 | SMS par une table `jobs` | un courtier : personne pour l'exploiter | plus de 50 000 messages par jour |

### Risques et dette (11)

| # | Quoi | Nature | Effet | Décision | Qui, quand |
|---|---|---|---|---|---|
| D1 | un seul prestataire de SMS | risque | pas de rappels, plus d'absents | accepté ; on mesure les absences | la cheffe de service, juin |
| D2 | l'annuaire de la mairie n'a pas de délai connu | risque | les agents ne se connectent plus | délai de 2 s, session de 8 h | développeur 1, avant l'ouverture |
| D3 | les jours fériés sont écrits dans le code | dette **voulue** | une livraison par an | une table, avant décembre | développeur 2, novembre |
| D4 | aucune page n'est testée avec un lecteur d'écran | dette découverte | des habitants exclus | audit, puis corrections | développeur 1, mars |

### Glossaire (12)

- **Créneau** : 15 minutes, **un** agent, **un** guichet.
- **Rendez-vous** : un créneau pris par un habitant.
- **Absence** : rendez-vous non annulé, et personne 10 minutes après l'heure.

**Et c'est tout.** Trois pages. Chaque nombre a une décision, chaque décision
une raison de changer.

---

## 3. Relire : la revue d'architecture

**Ce que c'est.** Confronter l'architecture aux qualités demandées, **avant**
que le code ne la fige. Le SEI a formalisé l'exercice dans l'ATAM
(*Architecture Tradeoff Analysis Method*), pour évaluer une architecture « relative
to quality attribute goals ». En version courte, deux heures et cinq
personnes :

| Durée | Activité |
|---|---|
| 10 min | le métier rappelle les trois qualités les plus importantes |
| 20 min | l'architecture, au tableau, sans diapositives |
| 60 min | des **scénarios**, joués un par un sur le dessin |
| 20 min | les risques trouvés, chacun avec un nom et une date |
| 10 min | ce qu'on ne sait pas, et l'essai qui le dira |

**Un scénario est concret** : « le 1er du mois à 8 h, l'annuaire ne répond plus
et 3 000 personnes arrivent. Que voit un habitant ? un agent ? » On suit la
demande **du doigt** sur le diagramme. La discussion s'arrête là où personne ne
sait : c'est un risque.

**Le compromis.** Un endroit où améliorer une qualité en abîme une autre. Q3
(pages légères) et l'envie d'un bel agenda interactif s'opposent. La revue ne
le supprime pas ; elle le rend **choisi**.

**La règle de politesse.** On examine l'architecture, pas son auteur. « Que se
passe-t-il si… » plutôt que « pourquoi n'as-tu pas… ».

## 4. Suivre la dette

Martin Fowler range la dette selon deux questions : est-elle **prudente** ou
**imprudente** ? **délibérée** ou **involontaire** ?

| | Délibérée | Involontaire |
|---|---|---|
| **Prudente** | « on livre, et l'on corrige en novembre » (D3) | « maintenant, on sait comment il fallait faire » |
| **Imprudente** | « pas le temps de concevoir » | « c'est quoi, une couche ? » |

La case en haut à droite est **normale** : on comprend un problème en le
résolvant. C'est l'argument pour garder du temps, pas pour chercher un
coupable.

**Ce qui fait payer.** La dette coûte quand on **touche** au code concerné. Un
module laid que personne ne modifie ne coûte rien. On commence donc par ce qui
est **laid et modifié souvent** ; l'historique Git le dit :

```bash
git log --since="6 months ago" --name-only --pretty=format: -- '*.go' |
    grep . | sort | uniq -c | sort -rn | head
```

**Comment la présenter au métier.** Pas « il faut refactoriser », mais « chaque
nouveau tarif prend quatre jours ; après six jours de travail, il en prendra un
demi ». C'est un calcul que tout le monde sait faire.

## 5. Où les onze niveaux se retrouvent

| Niveau | Ce qu'il apporte au dossier |
|---|---|
| 1 — Fondations | des blocs qui font une chose, des dépendances visibles |
| 2 — POO et SOLID | le sens des dépendances à l'intérieur d'un bloc |
| 3 — Patterns | des solutions nommées, pour les endroits qui varient |
| 4 — Analyse | les sections 1, 2, 3, 10 et 12 : tout ce qui **précède** le dessin |
| 5 — Données | les règles que la base garantit (ADR 1) |
| 6 — API | les contrats aux frontières du diagramme de contexte |
| 7 — DDD et architectures | les blocs, et les mots du glossaire |
| 8 — Messages | ce qui peut attendre, et comment ne pas le perdre (ADR 4) |
| 9 — Systèmes distribués | les délais, la charge, l'observation, les menaces |
| 10 — SaaS | l'isolement des clients, leurs droits, leurs données |
| 11 — Architecture avancée | les nombres, l'évolution, le sinistre, la défense des choix |

**L'ordre de travail** n'est pas celui des niveaux. Pour un vrai projet :

```text
comprendre (4) ──► chiffrer (4, 11.1) ──► découper (7) ──► modéliser les données (5)
      │                                                          │
      │                                                          ▼
      │                            frontières et menaces (6, 9) ◄┘
      │                                      │
      ▼                                      ▼
écrire les décisions (4.5, 11.6) ◄── coder le cas le plus risqué d'abord (1, 2, 3)
      │
      ▼
mesurer, relire, recommencer ; ajouter 8, 9, 10, 11 quand un nombre le demande
```

La dernière ligne résume le cours : les niveaux élevés sont des **réponses**.
On les sort quand la question est posée.

## Les erreurs qui reviennent

- **Décrire le code.** « `BookingService` appelle `BookingRepository` » sera
  faux jeudi, et se lit mieux dans le code.
- **Des qualités sans nombre.** « Performant et sécurisé » ne permet ni de
  décider, ni de vérifier.
- **Cacher les risques** parce que le document est lu par la direction. Elle
  les découvrira autrement.
- **Un dossier écrit après.** Il justifie au lieu d'aider à choisir.
- **Une seule personne qui sait l'écrire.** La revue est aussi faite pour
  cela.

## Sources

- [arc42 — Overview](https://arc42.org/overview) et
  [documentation des sections](https://docs.arc42.org/home/).
- SEI, [Architecture Tradeoff Analysis Method](https://www.sei.cmu.edu/library/architecture-tradeoff-analysis-method-collection/), citation.
- Martin Fowler, [TechnicalDebtQuadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).
- Simon Brown, [The C4 model](https://c4model.com/).
- Michael Nygard, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
