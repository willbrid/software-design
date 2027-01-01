# Guide — Analyser un projet nouveau, étape par étape

## L'essentiel en deux minutes

**Le problème, en une phrase.** Les leçons 4.1 à 4.6 présentent chacune
un outil. Le jour où un client t'écrit « on voudrait une appli pour… »,
la vraie question est : **par quoi je commence, et dans quel ordre ?**

**Une image.** Le médecin devant un nouveau patient ne commence pas par
la radio. Il écoute (la plainte), il pose des questions (l'interrogatoire),
il examine, **puis** il demande les analyses qui répondent à ce qu'il
soupçonne. L'analyse d'un projet suit le même ordre : écouter, cadrer,
observer, questionner, modéliser, chiffrer, décider, vérifier.

**Les dix étapes.**

| # | Étape | La question | L'outil | Ce qu'on produit |
|---|---|---|---|---|
| 0 | Lire et reformuler | qu'ai-je compris ? | — | 5 lignes, une liste de mots inconnus |
| 1 | Cadrer | pourquoi, pour qui, jusqu'où, quel risque ? | parties prenantes, contexte C4, grille de 4.6 | une fiche de cadrage d'une page |
| 2 | Observer l'existant | comment font-ils aujourd'hui ? | visite, cahiers, fichiers | des exemples réels, un inventaire des données |
| 3 | Raconter les objectifs | que veulent-ils faire avec le système ? | cas d'utilisation et extensions (4.1) | 3 à 5 cas, des dizaines de questions |
| 4 | Faire trancher | qui décide quoi ? | réunion, compte rendu numéroté (4.1) | R1…Rn, les questions ouvertes |
| 5 | Fixer les mots et les choses | de quoi parle-t-on ? | glossaire, modèle conceptuel (4.3) | un glossaire, un modèle d'une page, un contrôle des données |
| 6 | Dessiner les comportements | par où passent les choses ? | états, activité, séquence (4.4) | 2 ou 3 esquisses, de nouvelles questions |
| 7 | Chiffrer les qualités | à quel point bien ? | scénarios, arbre d'utilité (4.2) | 3 à 6 scénarios chiffrés et classés |
| 8 | Découper et chiffrer | que livre-t-on d'abord, et quand est-ce fini ? | récits, critères d'acceptation (4.1) | des récits INVEST, des exemples chiffrés |
| 9 | Décider et rendre vérifiable | qu'est-ce qui est difficile à changer ? | C4, ADR (4.5), tests | les premiers ADR, les critères devenus tests |

**Les règles à retenir.**

1. **On cherche des questions avant de chercher des solutions.** Les
   étapes 0 à 6 produisent surtout des questions ; c'est normal.
2. **Chaque étape a un livrable court**, qu'on montre au métier. Une
   étape sans livrable n'a pas eu lieu.
3. **L'ordre n'est pas une cascade** : l'étape 5 fait revenir à l'étape
   4 (nouvelles questions), l'étape 8 à l'étape 3 (un cas oublié). On
   boucle jusqu'à ce qu'une boucle ne trouve plus rien d'important.
4. **La profondeur suit le risque** (leçon 4.6) : l'étape 1 dit quels
   outils appliquer, et lesquels sauter.
5. **Une analyse qui compte finit en tests** : critères, scénarios,
   multiplicités et décisions deviennent du code qui vérifie.

La suite déroule les dix étapes sur un projet neuf, de bout en bout.

---

## Le projet : la mutuelle de santé

La leçon 4.6 citait « la mutuelle de santé du quartier » dans sa grille,
avec un risque « moyen à élevé : remboursements, données de santé ». Ce
guide la prend comme projet neuf. La mutuelle, ses membres et sa
coordinatrice sont fictifs ; les étapes et les outils sont ceux du
niveau.

Le message reçu :

```text
Bonjour, je suis la coordinatrice de la mutuelle de santé Entraide. On a
environ 400 familles. Chacun paie 2 000 par mois et par personne couverte.
Quand quelqu'un est malade, on rembourse 70 % des soins. Aujourd'hui tout
est sur des cahiers et un fichier Excel, et on perd du temps. On voudrait
une application, et que les gens puissent payer par Mobile Money. Il faut
que ce soit sécurisé, ce sont des données de santé.
```

Six phrases. Comme la présidente de la tontine (leçon 4.1), la
coordinatrice sait parfaitement ce qu'elle veut, et ne sait pas quelles
décisions un programme devra prendre.

---

## Étape 0 — Lire, reformuler, noter ce qu'on ne sait pas

**Le but.** Vérifier qu'on a compris **avant** de poser des questions, et
repérer les mots dont on ne connaît pas le sens exact.

**Comment faire.**

1. Reformule la demande en cinq lignes, **avec tes mots**, sans rien
   ajouter.
2. Souligne chaque mot du métier, et classe-le : « je sais exactement ce
   qu'il veut dire » ou « je crois savoir ».
3. Note chaque chiffre de la demande, et ce qu'il ne dit pas.

**Sur la mutuelle.**

```text
Reformulation
  La mutuelle Entraide (≈ 400 familles) encaisse une cotisation mensuelle par
  personne couverte et rembourse une partie des frais de soins. Elle veut
  remplacer ses cahiers et son Excel par une application, avec le paiement des
  cotisations par Mobile Money. Les données de santé doivent être protégées.

Mots à préciser : famille, personne couverte, soins, rembourser, sécurisé.

Chiffres et ce qu'ils ne disent pas
  2 000 par mois et par personne : payé quand ? et si on ne paie pas ?
  70 % des soins : quels soins ? où ? avec ou sans limite ? arrondi comment ?
  400 familles : combien de personnes ? combien de remboursements par mois ?
```

**C'est fini quand** tu peux lire ta reformulation à la coordinatrice et
qu'elle répond « oui, c'est ça ». Si elle corrige, tant mieux : c'est la
première question trouvée.

---

## Étape 1 — Cadrer : pourquoi, pour qui, jusqu'où, quel risque

**Le but.** Savoir **pourquoi** le projet existe (le problème actuel),
**qui** est concerné, **ce qui est dedans et dehors**, et **combien
d'analyse** le projet mérite.

**Les questions à poser, dans l'ordre.**

1. **Pourquoi maintenant ?** Qu'est-ce qui ne va pas aujourd'hui ? (On
   « perd du temps » : où exactement ? Combien ?)
2. **Qui utilise, qui est concerné ?** Les acteurs (ceux qui agissent) et
   les parties prenantes (ceux qui gagnent ou perdent), leçon 4.1.
3. **Avec quels systèmes extérieurs ?** Ceux dont on dépendra sans les
   contrôler.
4. **Qu'est-ce qui n'est pas dans le projet ?** Écrire le « dehors » évite
   la moitié des malentendus.
5. **Qui perd quoi si c'est faux ?** La question de la leçon 4.6, qui
   décide de la profondeur.

**Sur la mutuelle : la fiche de cadrage.**

```text
Fiche de cadrage — Mutuelle Entraide                       version du 5 janvier

Pourquoi
  Aujourd'hui : 2 jours par mois pour pointer les cotisations à la main ;
  des remboursements faits à des personnes dont la famille ne cotisait plus ;
  aucune vue du plafond consommé par personne.

Acteurs                           Parties prenantes (intérêt)
  l'adhérent (paie, dépose)         la personne soignée : être remboursée vite et juste
  l'agent de la mutuelle            les autres adhérents : que l'argent commun ne soit
  la coordinatrice                    pas versé à tort
  le centre de santé partenaire     la coordinatrice : rendre des comptes à l'assemblée
                                    le centre de santé : être payé (tiers payant ?)

Systèmes extérieurs : Mobile Money (encaisser, rembourser), SMS.

Dedans : adhésions, cotisations, remboursements, relevés pour l'assemblée.
Dehors : le dossier médical (on ne garde que ce qu'il faut pour rembourser),
         la comptabilité générale, la gestion du centre de santé.

Risque (grille de la leçon 4.6)
  argent d'autres personnes : oui      données personnelles : oui, de santé
  durée de vie : des années            équipes : une, petite
  règles : décidées par l'assemblée, elles changent chaque année
  systèmes extérieurs : Mobile Money
  → profondeur : minimum + modèle (données à reprendre) + scénarios de
    sécurité et de confidentialité + quelques ADR.
```

Et le **diagramme de contexte**, esquissé en cinq minutes (leçon 4.5) :

```mermaid
flowchart LR
    adherent(["Adhérent<br/>cotise, dépose ses factures"])
    agent(["Agent de la mutuelle<br/>vérifie, rembourse"])
    coord(["Coordinatrice<br/>suit, rend compte"])
    app["Application de la mutuelle"]
    mm["Opérateur Mobile Money"]
    sms["Passerelle SMS"]
    centre["Centre de santé partenaire"]
    adherent --> app
    agent --> app
    coord --> app
    app -->|"encaisse, rembourse"| mm
    app -->|"prévient"| sms
    centre -.->|"factures, sur papier pour l'instant"| agent
```

**C'est fini quand** la coordinatrice a relu la fiche et le dessin, et
qu'elle a corrigé ce qui était faux. Ici, elle a ajouté le centre de
santé, qu'on avait oublié : un système extérieur de plus, et une question
(« tiers payant ? »).

**Le piège.** Sauter le « dehors ». Sans lui, chaque réunion ajoute une
fonctionnalité (« et on pourrait aussi gérer les rendez-vous… »).

---

## Étape 2 — Observer l'existant

**Le but.** Voir le travail **réel**, pas celui qu'on raconte. Les
cahiers, les fichiers, les formulaires et les habitudes contiennent des
règles que personne ne pense à dire.

**Comment faire.**

1. Demande à **assister** à une demi-journée de travail (une journée de
   remboursements, un jour de collecte des cotisations).
2. Récupère des **exemples réels** : des pages de cahier, le fichier
   Excel, des factures (anonymisées si ce sont des données de santé).
3. Note chaque **exception** que tu vois traiter à la main : c'est une
   règle cachée.
4. Fais l'**inventaire des données** à reprendre : combien de lignes, dans
   quel état, qui les tient.

**Sur la mutuelle, ce qu'une matinée a montré.**

- L'agent refuse une facture : « les soins sont du 2 mai, elle a adhéré
  en mars, elle n'est pas encore couverte ». **Une règle de carence**,
  absente du message.
- L'agent rembourse 3 000 au lieu de 7 000 : « elle a presque atteint son
  plafond de l'année ». **Un plafond annuel**, absent du message.
- Dans l'Excel, une même famille apparaît sous deux numéros ; certains
  enfants sont inscrits sous le nom de leur grand-mère. **Des données à
  nettoyer**, et une question : qui fait partie d'une famille ?
- Un adhérent rapporte la même facture une deuxième fois, « je n'étais pas
  sûr qu'elle était passée ». **Le doublon**, comme l'extension 2c de la
  tontine.

**C'est fini quand** tu as des exemples réels sous la main, et une liste
d'exceptions observées. Elles alimentent directement les extensions de
l'étape 3.

---

## Étape 3 — Raconter les objectifs : les cas d'utilisation

**Le but.** Trouver **toutes les questions** que le message ne pose pas,
en racontant chaque objectif, puis tout ce qui peut mal tourner (leçon
4.1).

**Comment faire.**

1. Liste les **objectifs** des acteurs, au niveau « mer » (atteints en une
   séance) : adhérer, payer une cotisation, se faire rembourser, préparer
   le relevé de l'assemblée.
2. Choisis les **3 à 5 plus importants** (ceux qui touchent l'argent ou
   les données sensibles).
3. Pour chacun : scénario nominal (3 à 9 étapes), **puis** pour chaque
   étape, « et si… ? ».
4. Ajoute les exceptions observées à l'étape 2 : chacune est une
   extension.

**Sur la mutuelle : le cas le plus risqué.**

```text
Cas : Se faire rembourser des soins
Acteur principal : l'agent de la mutuelle, pour un adhérent
Niveau : objectif utilisateur (mer)
Parties prenantes et intérêts :
  - la personne soignée : être remboursée vite, du bon montant ;
  - les autres adhérents : que l'argent commun n'aille qu'aux personnes couvertes ;
  - la coordinatrice : pouvoir justifier chaque remboursement devant l'assemblée.
Préconditions : la personne soignée est inscrite à la mutuelle.
Garantie en cas de succès : le montant est envoyé par Mobile Money, et compté
  dans le plafond annuel de la personne.

Scénario nominal :
  1. L'adhérent dépose la facture du centre de santé.
  2. L'agent retrouve la personne soignée.
  3. Le système vérifie qu'elle était couverte le jour des soins.
  4. Le système calcule le remboursement.
  5. L'agent valide.
  6. Le système envoie le montant par Mobile Money et prévient l'adhérent.

Extensions :
  1a. La facture a déjà été remboursée.
  1b. La facture date de plus de deux mois.
  1c. La facture vient d'un centre qui n'est pas partenaire.
  2a. La personne soignée n'est pas inscrite (un enfant non déclaré).
  3a. Les soins ont eu lieu pendant le délai de carence.
  3b. La famille a des cotisations impayées.
  4a. Le plafond annuel est presque atteint, ou atteint.
  4b. 70 % ne tombe pas sur un franc rond.
  4c. Une partie des soins n'est pas remboursable (un médicament hors liste).
  6a. Mobile Money ne répond pas, ou répond plus tard.
  6b. Le numéro de l'adhérent a changé.
  *a. L'adhérent conteste le montant.
```

Douze extensions, donc douze questions, pour un seul cas. Fais de même
pour « adhérer » (qui fait partie d'une famille ? quand commence la
couverture ?) et « payer une cotisation » (avant quelle date ? en
avance ? pour plusieurs mois ?).

**C'est fini quand** chaque étape de chaque cas a été passée au « et
si… ? ». Pas quand les réponses sont trouvées : c'est l'étape suivante.

---

## Étape 4 — Faire trancher, et l'écrire

**Le but.** Transformer chaque extension en **question**, la faire
trancher par **ceux à qui elle appartient**, et écrire les réponses.

**Comment faire.**

1. Rassemble les questions par thème (couverture, montants, paiements,
   données), en une liste numérotée. Une question par ligne, avec un
   exemple chiffré quand c'est possible : « Une facture de 3 335 :
   remboursez-vous 2 334 ou 2 335 ? ».
2. Demande **qui décide** de chaque thème : ici, l'assemblée générale
   vote les règles de remboursement ; la coordinatrice décide de
   l'organisation.
3. En réunion, ne propose pas de réponse : laisse le métier répondre. Si
   personne ne sait, la question reste **ouverte**.
4. Envoie le compte rendu le jour même, numéroté, à tous les
   participants.

**Sur la mutuelle : le compte rendu.**

```text
Réunion du 12 janvier, bureau de la mutuelle Entraide

R1. Cotisation : 2 000 FCFA par mois et par personne couverte, à payer avant le
    10 du mois. On peut payer plusieurs mois d'avance.
R2. Délai de carence : le mois de l'adhésion et les trois mois suivants ne sont
    pas couverts. Adhésion le 15 mars : couvert à partir du 1er juillet.
R3. Remboursement : 70 % des frais, pour des soins faits dans un centre partenaire.
R4. Plafond : 150 000 FCFA remboursés par personne et par année civile. La
    facture qui franchit le plafond est remboursée jusqu'au plafond, pas au-delà.
R5. Arrondi : au franc inférieur (3 335 → 2 334).
R6. Plus de deux mois de cotisations impayées : la famille est suspendue. Les
    soins faits pendant la suspension ne sont jamais remboursés, même après
    régularisation.
R7. Une facture n'est remboursée qu'une fois ; elle doit être déposée dans les
    60 jours qui suivent les soins.
R8. Les soins hors centre partenaire (pharmacie de rue, hôpital d'une autre
    ville) : pas d'accord. À voter à l'assemblée de mars.
```

R8 est **ouverte**. Le logiciel ne doit pas inventer de réponse : il
refuse ces factures, ou les laisse à la décision de la coordinatrice, et
la question reste sur la liste (leçon 4.1, section 5).

**C'est fini quand** chaque question a une réponse écrite ou est
marquée ouverte, et que le compte rendu a été envoyé sans être contesté.

**Le piège.** Accepter « on verra au cas par cas » pour une règle qui
touche l'argent. Au cas par cas, c'est le développeur qui décide, dans le
code.

---

## Étape 5 — Fixer les mots et les choses : glossaire et modèle

**Le but.** S'accorder sur le **sens des mots** (glossaire) et sur les
**choses à suivre** et leurs liens (modèle conceptuel), puis vérifier le
modèle sur les **données réelles** (leçon 4.3).

**Comment faire.**

1. Souligne les noms dans les cas d'utilisation et le compte rendu :
   concepts candidats.
2. Trie : concept, attribut, rôle, synonyme (« ai-je besoin de me souvenir
   de chacun, séparément ? »).
3. Écris le glossaire **avec** le métier : une définition, les synonymes
   à éviter, le nom dans le code.
4. Dessine le modèle : concepts, associations, **multiplicités**. Une
   page, pas plus.
5. Transforme chaque multiplicité en règle, et passe les données réelles
   (l'Excel de l'étape 2) dans un petit programme de contrôle.

**Sur la mutuelle : le glossaire.**

| Terme | Définition | Synonymes à éviter | Dans le code |
|---|---|---|---|
| adhésion | le contrat d'une famille avec la mutuelle, avec sa date de début | contrat, famille | `Enrolment` |
| adhérent | la personne qui signe l'adhésion et paie les cotisations | titulaire, membre | `Holder` |
| **bénéficiaire** | une personne couverte par une adhésion (l'adhérent, son conjoint, ses enfants…) | ayant droit, assuré, membre | `Beneficiary` |
| cotisation | un paiement de 2 000 FCFA pour un bénéficiaire et un mois | versement | `Contribution` |
| carence | la période après l'adhésion où les soins ne sont pas couverts | stage | `WaitingMonths` |
| facture | le document du centre de santé, avec un numéro, une date de soins et un coût | reçu, ordonnance | `Claim.Invoice` |
| remboursement | ce que la mutuelle paie pour une facture : 70 %, au franc inférieur, dans la limite du plafond | prise en charge, paiement | `Reimburse` |
| plafond | 150 000 FCFA remboursés au plus, par bénéficiaire et par année civile | limite, quota | `Ceiling` |
| compte annuel | ce qui a été remboursé à un bénéficiaire pendant une année | consommation | `account.Annual` |

Deux décisions du glossaire, qui n'allaient pas de soi :

- **« Membre » est banni.** Dans la conversation, il désignait tantôt
  l'adhérent, tantôt n'importe quel bénéficiaire. Or le plafond est
  **par bénéficiaire**, et les cotisations **par adhésion**.
- **« Bénéficiaire » a deux sens dans le projet.** Pour la mutuelle,
  c'est une personne couverte ; pour Mobile Money, c'est le destinataire
  d'un virement (souvent l'adhérent, qui reçoit l'argent pour son enfant
  soigné). Deux sens, deux contextes : la leçon 4.6 dit que c'est le
  signe d'un DDD stratégique, et le guide du niveau 7 en tire les
  modules.

**Sur la mutuelle : le modèle conceptuel.**

```mermaid
classDiagram
    direction LR
    class Adhesion {
        date de début
    }
    class Adherent {
        nom
        téléphone
    }
    class Beneficiaire {
        nom
        date de naissance
    }
    class Cotisation {
        mois
        montant
    }
    class Facture {
        numéro
        date des soins
        coût
    }
    class Remboursement {
        montant
        date
    }
    class CentrePartenaire
    Adhesion "1" --> "1" Adherent : est signée par
    Adhesion "1" --> "1..*" Beneficiaire : couvre
    Cotisation "*" --> "1" Beneficiaire : est payée pour
    Facture "*" --> "1" Beneficiaire : concerne
    Facture "*" --> "1" CentrePartenaire : est émise par
    Remboursement "0..1" --> "1" Facture : règle
```

Les multiplicités, en français, et ce que le contrôle a trouvé dans
l'Excel :

| Multiplicité | La règle | Ce qu'on cherche dans les données |
|---|---|---|
| Adhésion `1..*` Bénéficiaire | une adhésion couvre au moins une personne | des familles sans personne couverte |
| Bénéficiaire dans **une seule** adhésion | une personne n'est couverte qu'une fois | l'enfant inscrit chez ses parents **et** chez sa grand-mère |
| Remboursement `0..1` Facture | une facture est remboursée au plus une fois | deux remboursements pour le même numéro de facture |

La deuxième ligne n'était pas dans le modèle au départ : c'est l'Excel
qui l'a fait apparaître (l'enfant compté deux fois), et la coordinatrice
a tranché : une personne, une adhésion. Une multiplicité de plus, et une
question de plus au compte rendu (R9).

**C'est fini quand** le métier a relu le glossaire et le modèle, et que
le contrôle des données réelles ne trouve plus que des erreurs connues, à
corriger.

---

## Étape 6 — Dessiner les comportements

**Le but.** Esquisser, **avec le métier**, ce qui a une vie (états), ce
qui est un processus (activité), et ce qui traverse des systèmes
extérieurs (séquence), pour faire apparaître les questions qui restent
(leçon 4.4).

**Comment faire.**

1. Cherche la chose qui a **la vie la plus riche** : ici, une demande de
   remboursement. Dessine ses états au tableau.
2. Croise chaque état avec chaque événement : « depuis cet état, si cet
   événement arrive ? ». Chaque case vide est une question.
3. Pour un processus avec des décisions (la clôture du mois des
   cotisations), dessine l'activité, et compte les chemins.
4. Pour un échange avec un système extérieur (le remboursement par
   Mobile Money), dessine la séquence, en pensant à la réponse qui ne
   vient pas.
5. Garde les esquisses le temps de décider ; les réponses vont dans le
   compte rendu et les critères.

**Sur la mutuelle : la vie d'une demande de remboursement.**

```mermaid
stateDiagram-v2
    [*] --> Deposee : l'adhérent dépose la facture
    Deposee --> Refusee : non couvert, doublon, hors délai
    Deposee --> Acceptee : couvert, montant calculé
    Acceptee --> Envoyee : l'agent valide
    Envoyee --> Payee : Mobile Money confirme
    Envoyee --> AVerifier : pas de confirmation dans l'heure
    AVerifier --> Payee : le rapprochement la trouve
    Payee --> [*]
    Refusee --> [*]
```

Questions sorties du croisement, ajoutées au compte rendu :

- « Une demande `Refusee` parce que la famille était suspendue peut-elle
  revenir quand la famille paie ? » (Non : R6.)
- « Une demande `Acceptee` mais pas encore `Envoyee` compte-t-elle déjà
  dans le plafond ? » (Oui, sinon deux factures déposées le même jour
  pourraient dépasser le plafond ensemble.) Cette réponse deviendra un
  invariant du code.
- « Que voit l'adhérent pendant `AVerifier` ? » (« En cours de
  paiement », jamais « échoué » : une absence de réponse n'est pas un
  échec, leçon 3.5.)

**C'est fini quand** les esquisses ne font plus apparaître de question
nouvelle importante.

---

## Étape 7 — Chiffrer les qualités

**Le but.** Transformer chaque adjectif (« sécurisé », « rapide »,
« fiable ») en **scénario chiffré**, trouver ce que chaque solution
coûtera, et classer les scénarios (leçon 4.2).

**Comment faire.**

1. Reprends les adjectifs de la demande, et passe la liste ISO 25010 avec
   le métier pour trouver ceux qui n'ont pas été dits.
2. Écris chaque scénario en six parties : source, stimulus, artefact,
   environnement, réponse, mesure.
3. Pour la sécurité, écris le **modèle d'attaquant** : qui, ce qu'il sait,
   ses moyens.
4. Note chacun (importance, difficulté) dans un arbre d'utilité ; les (H,
   H) d'abord.

**Sur la mutuelle.** Le mot « sécurisé » cachait **deux** attaquants très
différents :

| Partie | Confidentialité (l'attaquant de l'intérieur) |
|---|---|
| source | un agent de la mutuelle, curieux, qui a un compte légitime |
| stimulus | il consulte les factures de ses voisins |
| artefact | la consultation des demandes de remboursement |
| environnement | heures normales, depuis le poste de la mutuelle |
| réponse | il ne voit que les demandes qui lui sont attribuées ; chaque consultation est journalisée avec son nom |
| mesure | 100 % des consultations journalisées ; le relevé mensuel des accès lu par la coordinatrice |

| Partie | Authentification (l'attaquant de l'extérieur) |
|---|---|
| source | quelqu'un qui connaît le numéro d'un adhérent et les codes les plus courants |
| stimulus | il essaie des codes pour se faire rembourser à sa place |
| réponse | verrouillage, puis blocage ; codes courants refusés à la création (leçon 4.2) |
| mesure | moins de 0,5 % des comptes ouverts en 24 heures |

L'arbre d'utilité qui en sort :

```text
Qualité de la mutuelle
├── Confidentialité
│   └── (H, M) un agent ne voit que ses demandes ; toute consultation est journalisée
├── Sécurité
│   └── (H, M) moins de 0,5 % des comptes ouverts en 24 h par un attaquant averti
├── Exactitude
│   └── (H, B) aucun remboursement au-delà du plafond, même pour deux factures déposées ensemble
├── Disponibilité
│   └── (M, M) le guichet fonctionne 99,5 % des heures d'ouverture ; sans Mobile Money,
│              la demande est enregistrée et envoyée plus tard
└── Performance
    └── (B, B) le 10 du mois, 400 cotisations en une journée : rien de difficile
```

Remarque la dernière ligne : la mutuelle **n'a pas** de problème de
performance. L'écrire évite d'en inventer un. Et la disponibilité a un
compromis visible : « enregistrée et envoyée plus tard » est un choix que
la coordinatrice a validé.

**C'est fini quand** chaque adjectif de la demande a son scénario chiffré,
et que le métier a validé les compromis.

---

## Étape 8 — Découper en récits, et chiffrer les critères

**Le but.** Découper le travail en **morceaux livrables** (récits
utilisateur), décider **quoi livrer d'abord**, et écrire pour chaque
récit des **exemples chiffrés** qui diront quand il est fini (leçon 4.1).

**Comment faire.**

1. Pour chaque cas d'utilisation, découpe par **résultat visible**, pas
   par couche technique.
2. Vérifie chaque récit avec INVEST ; si l'un n'est pas testable, il
   cache une question.
3. Ordonne : d'abord ce qui fait gagner le plus au métier, ou ce qui
   réduit le plus le risque. Le premier lot doit traverser tout le
   système (de la facture au virement), même avec peu de règles.
4. Pour chaque récit, écris les critères **avec** le métier, aux **bords**
   de chaque règle.

**Sur la mutuelle : le premier lot.**

| Récit | Testable ? |
|---|---|
| En tant qu'agent, j'enregistre une facture et je vois le montant remboursé, afin de répondre tout de suite à l'adhérent. | oui : le montant |
| En tant qu'adhérent, je reçois mon remboursement sur mon numéro Mobile Money, afin de ne pas revenir au guichet. | oui : le virement envoyé |
| En tant que coordinatrice, je vois le plafond consommé par bénéficiaire, afin de prévenir les familles. | oui : le chiffre affiché |
| ~~En tant qu'adhérent, je me fais rembourser une pharmacie de rue.~~ | non : R8 est ouverte |

**Les critères d'acceptation du premier récit**, écrits avec la
coordinatrice. Tous partent de la même situation : Ama (bénéficiaire
`B-0042` dans les tests) est inscrite depuis le 15 janvier 2027, donc
couverte à partir du 1er mai (R2).

| # | Étant donné | Quand | Alors |
|---|---|---|---|
| AC1 | Ama est couverte | elle dépose une facture de 10 000 | 7 000 remboursés, envoyés à son numéro |
| AC2 | idem | facture de 3 335 | 2 334 remboursés (au franc inférieur) |
| AC3 | 147 000 déjà remboursés cette année | facture de 10 000 | 3 000 remboursés (le reste du plafond) |
| AC4 | le plafond est atteint | facture de 10 000 | refusée, rien d'envoyé |
| AC5 | inscrite le 15 janvier | soins le 30 avril / le 1er mai | refusé / 7 000 |
| AC6 | facture F-1 remboursée | elle la redépose | même réponse, un seul virement |
| AC7 | facture F-1 remboursée pour 10 000 | F-1 redéposée pour 12 000 | refusée |
| AC8 | plafond atteint en 2027 | soins le 2 janvier 2028 | 7 000 remboursés |

Regarde où sont les exemples : de chaque côté de la carence (30 avril, 1er
mai), au bord du plafond (3 000 restants, puis 0), au changement d'année,
sur l'arrondi. Ce sont les **bords** des règles R2 à R5, et du « une seule
fois » de R7.

Trois choses **manquent**, et il faut l'écrire : la cotisation (R1), la
suspension (R6) et le délai de 60 jours (R7) n'ont aucun critère dans ce
premier lot. Le [guide des spécifications](guide-specifications-et-tracabilite.md)
montre comment un petit programme trouve ce genre d'oubli.

**C'est fini quand** chaque récit du premier lot a ses critères chiffrés,
validés par le métier.

---

## Étape 9 — Décider ce qui est difficile à changer, et rendre vérifiable

**Le but.** Écrire les **premières décisions d'architecture** (celles qui
coûteraient cher à changer), et transformer ce qui a été décidé en
**vérifications automatiques** (leçons 4.2 à 4.5).

**Comment faire.**

1. Dessine les **conteneurs** (C4, niveau 2) : quels programmes, quels
   stockages.
2. Pour chaque décision difficile à changer, écris un **ADR** : contexte
   (les forces), décision, conséquences (y compris ce qu'elle coûte).
3. Transforme :
   - chaque critère d'acceptation en **test d'acceptation**, à travers un
     pilote ;
   - chaque scénario (H, H) en ***fitness function*** ;
   - chaque multiplicité en **contrôle des données** et en contrainte ;
   - chaque décision importante en **test d'architecture**.

**Sur la mutuelle : les premiers ADR.**

| ADR | Titre | Pourquoi maintenant |
|---|---|---|
| 0001 | Noter les décisions d'architecture | l'équipe changera ; l'assemblée demandera des comptes |
| 0002 | Un module par contexte, et aucun module n'importe un autre | « bénéficiaire » a deux sens ; Mobile Money changera |
| 0003 | Les données de santé restent dans le module des remboursements, et chaque consultation est journalisée | le scénario de confidentialité (H, M) |
| 0004 | Un remboursement est enregistré avant d'être envoyé, et l'envoi se rejoue avec le numéro de facture comme clé | le scénario de disponibilité : Mobile Money peut ne pas répondre |

**Sur la mutuelle : le premier critère devenu test.** AC3, dans la forme
de la leçon 4.1 :

```go
// AC3. 147 000 already paid this year, an invoice of 10 000: the mutual pays
// the 3 000 left under the ceiling.
func TestAC3UpToTheCeiling(t *testing.T) {
    d := given(t)
    d.Claim("F-1", "B-0042", day(2027, 6, 2), 210_000)
    if got, err := d.Claim("F-2", "B-0042", day(2027, 6, 9), 10_000); err != nil || got != 3_000 {
        t.Fatalf("got %d, %v; want 3000", got, err)
    }
}
```

Le guide du niveau 7 part de ces huit critères et les fait passer : ils
sont verts sur le squelette qu'il construit, et une campagne de mutations
sur ce squelette les vérifie.

**C'est fini quand** chaque décision difficile à changer a son ADR, et
que chaque critère du premier lot existe comme test, rouge pour
l'instant. Le développement peut commencer.

---

## Le dossier d'analyse

Tout ce que les étapes ont produit tient dans le dépôt, à côté du code,
et se relit en revue comme lui :

```text
docs/
├── analyse/
│   ├── 00-cadrage.md               étapes 0 et 1 : reformulation, fiche, contexte
│   ├── 01-existant.md              étape 2 : observations, inventaire des données
│   ├── 02-cas-d-utilisation.md     étape 3 : les cas, avec leurs extensions
│   ├── 03-comptes-rendus.md        étape 4 : R1…Rn, questions ouvertes en tête
│   ├── 04-glossaire.md             étape 5
│   ├── 05-modele.md                étape 5 : le modèle, et les règles des multiplicités
│   ├── 06-comportements.md         étape 6 : les esquisses utiles (photos ou Mermaid)
│   └── 07-qualites.md              étape 7 : scénarios et arbre d'utilité
├── adr/
│   ├── 0001-noter-les-decisions.md
│   └── 0002-un-module-par-contexte.md
└── recits.md                       étape 8 : récits et critères, avec le nom de leur test
```

Les **questions ouvertes** sont en tête du fichier des comptes rendus,
pour qu'on les voie à chaque réunion.

## Le calendrier, pour un projet de cette taille

| Semaine | Étapes | Rencontres avec le métier |
|---|---|---|
| 1 | 0, 1, 2 | une réunion de cadrage, une demi-journée d'observation |
| 1 à 2 | 3, 4 | une réunion de questions (2 h), un compte rendu |
| 2 | 5, 6 | une relecture du glossaire et du modèle, une séance au tableau |
| 2 à 3 | 7, 8 | une réunion sur les qualités, une sur les critères |
| 3 | 9 | une relecture des ADR par l'équipe |

Environ trois semaines, et six rencontres, pour un système qui déplace
l'argent de 400 familles et garde des données de santé. Pour un script
interne, l'étape 1 dirait « risque faible », et l'on irait presque
directement aux critères (étapes 4 et 8).

## Ce qu'on adapte selon le projet

| Projet | Étapes indispensables | Étapes allégées ou sautées |
|---|---|---|
| script jetable, pour soi | 0, et un contrôle des données (5) | tout le reste |
| outil interne, une équipe | 0, 1, 4, 5 (glossaire), 8 | 6 et 7 en quelques lignes ; un ADR ou deux |
| application qui touche l'argent ou des données personnelles (la mutuelle) | toutes | — |
| système critique, plusieurs équipes, réglementation | toutes, plus des contextes délimités (4.6) et des diagrammes générés et vérifiés (4.4) | — |

## Les erreurs qui reviennent

### « On commence par le modèle de données »

Les tables viennent **après** les questions. Une table dessinée à
l'étape 0 fige des réponses que personne n'a données : celle de la v1 de
la tontine avait un `Members []string`, et pas de part.

### « La réunion de questions, c'est du temps perdu, on a le message »

Le message de la mutuelle ne disait rien de la carence, du plafond, de
l'arrondi, des doublons, des suspensions. Une matinée d'observation et
deux heures de questions les ont trouvés. Trouvés en production, chacun
aurait été un remboursement à récupérer auprès d'une famille.

### « On fera la sécurité à la fin »

Le scénario de confidentialité a produit l'ADR-0003 : les données de
santé restent dans un seul module, et chaque consultation est journalisée.
Ajoutée à la fin, cette décision touche chaque écran et chaque requête.

### « Tout le monde est d'accord, pas besoin de compte rendu »

Tout le monde était d'accord, sur **sa** version. C'est le compte rendu
envoyé le jour même qui montre les désaccords, pendant qu'ils coûtent une
phrase.

## Le réflexe à installer

Devant tout nouveau projet :

1. Reformule en cinq lignes, et fais valider.
2. Remplis la fiche de cadrage, et réponds à « qui perd quoi si c'est
   faux ? ».
3. Va voir le travail réel, et ramène des exemples.
4. Pour chaque objectif important : scénario nominal, puis « et si… ? » à
   chaque étape.
5. Fais trancher, écris, envoie. Garde les questions ouvertes en vue.
6. Glossaire et modèle avec le métier ; contrôle sur les données réelles.
7. Un scénario chiffré pour chaque adjectif ; un attaquant pour chaque
   « sécurisé ».
8. Des récits livrables, des critères aux bords des règles.
9. Un ADR par décision difficile à changer, et tout ce qui compte devenu
   test.

## Sources

Ce guide n'introduit pas d'outil nouveau : il ordonne ceux des leçons 4.1
à 4.6, dont les sources s'appliquent. Les plus utiles pour la démarche
d'ensemble :

- Alistair Cockburn, *Writing Effective Use Cases*, Addison-Wesley, 2001 —
  les parties prenantes, les niveaux, les extensions (étape 3).
- Len Bass, Paul Clements, Rick Kazman, [*Software Architecture in
  Practice*](https://www.sei.cmu.edu/library/software-architecture-in-practice-fourth-edition/),
  4ᵉ édition, 2021 — les scénarios de qualité, l'arbre d'utilité
  (étape 7).
- Simon Brown, [The C4 model](https://c4model.com/) — le diagramme de
  contexte (étape 1) et des conteneurs (étape 9).
- Michael Nygard, [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions),
  2011 — les ADR (étape 9).
- Martin Fowler, [DesignStaminaHypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html)
  — pourquoi la profondeur suit le risque (étape 1).

---

📎 Pour aller plus loin dans ce niveau :
[spécifications fonctionnelles et traçabilité](guide-specifications-et-tracabilite.md),
et [analyser un système existant](guide-analyser-l-existant.md).

➡️ Suite : le [guide du niveau 7](../../07-ddd-architectures/cours/guide-demarrer-un-projet.md)
prend ce dossier d'analyse et démarre le code.
