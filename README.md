# XTI107 – Projet BD : plateforme de CTF

> Partie 1 : Modèle Conceptuel de Données (méthode MERISE)
> Sujet choisi : **Sujet n°1 – CTF (Capture The Flag)**

## Sommaire
1. [Présentation du sujet](#1-présentation-du-sujet)
2. [Dictionnaire des données](#2-dictionnaire-des-données)
3. [Le MCD](#3-le-mcd)
4. [Choix de modélisation](#4-choix-de-modélisation)
5. [Contraintes non représentables dans le MCD](#5-contraintes-non-représentables-dans-le-mcd)
6. [Justification de la 3FN](#6-justification-de-la-3fn)
7. [Améliorations proposées (bonus)](#7-améliorations-proposées-bonus)

---

## 1. Présentation du sujet

Une association étudiante veut sa propre plateforme pour organiser des CTF toute l'année.
Des **participants** (joueurs ou organisateurs) s'inscrivent. Les joueurs forment des **équipes** qui
s'inscrivent à des **événements**. Chaque événement contient des **épreuves** classées par **domaine**.
Les joueurs **soumettent des flags**, les équipes peuvent **débloquer des indices**, et un **classement**
est calculé pour chaque événement.

---

## 2. Dictionnaire des données

| Code | Signification | Type | Contrainte |
|---|---|---|---|
| id_participant | Identifiant du participant | Entier (auto) | Identifiant |
| pseudo | Pseudo du participant | VARCHAR(30) | Unique, obligatoire |
| email | Adresse e-mail | VARCHAR(100) | Unique, obligatoire |
| hash_mdp | Empreinte du mot de passe (SHA-256 hex) | CHAR(64) | Obligatoire, taille fixe |
| date_inscription_participant | Date d'inscription sur la plateforme | DATE | Obligatoire |
| code_pays | Code ISO 3166-1 du pays | CHAR(2) | Identifiant |
| nom_pays | Nom du pays | VARCHAR(60) | Unique |
| id_equipe | Identifiant de l'équipe | Entier (auto) | Identifiant |
| nom_equipe | Nom de l'équipe | VARCHAR(50) | Unique, obligatoire |
| date_creation_equipe | Date de création de l'équipe | DATE | Obligatoire |
| date_adhesion | Date à laquelle le joueur a rejoint son équipe | DATE | Obligatoire |
| id_evenement | Identifiant de l'événement | Entier (auto) | Identifiant |
| nom_evenement | Nom de l'événement | VARCHAR(100) | Obligatoire |
| description_evenement | Description de l'événement | TEXT | |
| date_heure_debut | Début de l'événement | DATETIME | Obligatoire |
| date_heure_fin | Fin de l'événement | DATETIME | Obligatoire, > début |
| date_inscription_evenement | Date d'inscription d'une équipe à un événement | DATETIME | Obligatoire |
| date_disqualification | Date de la disqualification | DATETIME | Obligatoire |
| motif_disqualification | Motif de la disqualification | VARCHAR(255) | Obligatoire |
| id_epreuve | Identifiant de l'épreuve | Entier (auto) | Identifiant |
| titre_epreuve | Titre de l'épreuve | VARCHAR(100) | Obligatoire |
| enonce | Énoncé de l'épreuve | TEXT | Obligatoire |
| difficulte | Niveau de difficulté | VARCHAR(10) | ∈ {facile, moyen, difficile} |
| nb_points | Points rapportés par l'épreuve | Entier | > 0 |
| hash_flag | Empreinte du flag attendu | CHAR(64) | Obligatoire |
| nom_domaine | Nom du domaine (Web, Crypto…) | VARCHAR(50) | Identifiant |
| id_indice | Identifiant de l'indice | Entier (auto) | Identifiant |
| texte_indice | Texte de l'indice | TEXT | Obligatoire |
| cout_points | Coût en points de l'indice | Entier | ≥ 0 |
| date_deblocage | Date de déblocage d'un indice par une équipe | DATETIME | Obligatoire |
| id_soumission | Identifiant de la soumission | Entier (auto) | Identifiant |
| date_heure_soumission | Date et heure de la tentative | DATETIME | Obligatoire |
| flag_propose | Flag soumis par le joueur | VARCHAR(255) | Obligatoire |
| est_valide | Résultat de la tentative | BOOLEAN | Obligatoire |
| id_fichier | Identifiant d'un fichier joint (bonus) | Entier (auto) | Identifiant |
| nom_fichier | Nom du fichier joint | VARCHAR(255) | Obligatoire |
| url_fichier | Emplacement du fichier | VARCHAR(255) | Obligatoire |
| sha256_fichier | Empreinte SHA-256 du fichier | CHAR(64) | Obligatoire |

---

## 3. Le MCD

![MCD](mcd.png)

*(capture du MCD réalisé avec Looping, fichier source : `mcd.loo`)*

### Entités

| Entité | Identifiant | Attributs |
|---|---|---|
| PARTICIPANT | id_participant | pseudo, email, hash_mdp, date_inscription_participant |
| JOUEUR | *(hérité)* | spécialisation de PARTICIPANT |
| ORGANISATEUR | *(hérité)* | spécialisation de PARTICIPANT |
| PAYS | code_pays | nom_pays |
| EQUIPE | id_equipe | nom_equipe, date_creation_equipe |
| EVENEMENT | id_evenement | nom_evenement, description_evenement, date_heure_debut, date_heure_fin |
| INSCRIPTION | *relatif* (EQUIPE + EVENEMENT) | date_inscription_evenement |
| DISQUALIFICATION | *relatif* (INSCRIPTION) | date_disqualification, motif_disqualification |
| EPREUVE | id_epreuve | titre_epreuve, enonce, difficulte, nb_points, hash_flag |
| DOMAINE | nom_domaine | — |
| INDICE | id_indice | texte_indice, cout_points |
| SOUMISSION | id_soumission | date_heure_soumission, flag_propose, est_valide |
| FICHIER | id_fichier | nom_fichier, url_fichier, sha256_fichier |

**Héritage** : PARTICIPANT → JOUEUR / ORGANISATEUR, contrainte **XT (partition)** :
un participant est forcément l'un des deux, et jamais les deux.

### Associations

| Association | Entité A (card.) | Entité B (card.) | Attributs |
|---|---|---|---|
| RÉSIDER | PARTICIPANT (0,1) | PAYS (0,n) | |
| APPARTENIR | JOUEUR (0,1) | EQUIPE (1,5) | date_adhesion |
| DIRIGER *(capitaine)* | JOUEUR (0,1) | EQUIPE (1,1) | |
| ORGANISER | ORGANISATEUR (0,n) | EVENEMENT (1,1) | |
| CONCERNER_EQUIPE | EQUIPE (0,n) | INSCRIPTION (1,1) **R** | |
| CONCERNER_EVENEMENT | EVENEMENT (0,n) | INSCRIPTION (1,1) **R** | |
| SANCTIONNER | INSCRIPTION (0,1) | DISQUALIFICATION (1,1) **R** | |
| PRONONCER | ORGANISATEUR (0,n) | DISQUALIFICATION (1,1) | |
| PROPOSER | EVENEMENT (1,n) | EPREUVE (1,1) | |
| CONCEVOIR | ORGANISATEUR (0,n) | EPREUVE (1,1) | |
| RELEVER_DE | EPREUVE (1,1) | DOMAINE (0,n) | |
| AIDER | EPREUVE (0,n) | INDICE (1,1) | |
| DÉBLOQUER | EQUIPE (0,n) | INDICE (0,n) | date_deblocage |
| SOUMETTRE | JOUEUR (0,n) | SOUMISSION (1,1) | |
| CIBLER | EPREUVE (0,n) | SOUMISSION (1,1) | |
| COMPTER_POUR | EQUIPE (0,n) | SOUMISSION (1,1) | |
| JOINDRE | EPREUVE (0,n) | FICHIER (1,1) | |

**R** = identification relative : l'entité est identifiée par l'identifiant de l'entité dont elle dépend.

---

## 4. Choix de modélisation

### 4.1 Joueur / organisateur : un héritage plutôt qu'un attribut `role`
Un attribut `role` aurait suffi à stocker l'information, mais il n'empêche pas un organisateur
d'être capitaine d'une équipe, ni un joueur de créer un événement. **L'héritage permet de relier
chaque association au bon sous-type** : seul un JOUEUR peut APPARTENIR à une équipe ou SOUMETTRE
un flag, et seul un ORGANISATEUR peut ORGANISER, CONCEVOIR ou PRONONCER une disqualification.
La contrainte XT garantit qu'un participant a exactement un rôle.

### 4.2 Le capitaine : une association distincte de l'appartenance
Le capitaine est un membre particulier. On aurait pu ajouter un booléen `est_capitaine` sur
APPARTENIR, mais rien n'empêcherait alors une équipe d'avoir 0 ou 3 capitaines. **Une association
DIRIGER de cardinalité (1,1) côté EQUIPE garantit structurellement un seul capitaine par équipe.**
Le fait que le capitaine soit membre de son équipe reste une contrainte à vérifier (voir §5).

### 4.3 L'inscription : une entité plutôt qu'une association porteuse
L'inscription aurait pu être une association EQUIPE (0,n) — EVENEMENT (0,n) portant la date.
Mais la disqualification ne concerne **qu'une équipe inscrite** à un événement donné, et elle a
ses propres données (date, motif, organisateur). En faire une association ternaire
ORGANISATEUR–EQUIPE–EVENEMENT poserait problème : sa clé inclurait l'organisateur, ce qui
autoriserait deux disqualifications pour le même couple (équipe, événement).
**Transformer l'inscription en entité permet de lui rattacher directement la disqualification**,
avec une cardinalité (0,1) qui garantit au plus une disqualification par inscription, et rend
structurellement impossible la disqualification d'une équipe non inscrite.
Grâce à l'identification relative, la clé d'INSCRIPTION reste le couple (id_equipe, id_evenement) :
une équipe ne peut pas s'inscrire deux fois au même événement.

### 4.4 La disqualification : une entité plutôt que des attributs facultatifs
On aurait pu ajouter `date_disqualification` et `motif` à INSCRIPTION, mais ils seraient vides
pour la grande majorité des équipes (valeurs NULL) et il faudrait aussi y mettre l'organisateur.
**Une entité séparée évite les attributs facultatifs** et regroupe toutes les informations de la
sanction, y compris l'organisateur qui la prononce.

### 4.5 La soumission est reliée à l'équipe, pas seulement au joueur
L'équipe d'un joueur peut se déduire de APPARTENIR, mais **cette association ne donne que l'équipe
actuelle**. Si un joueur change d'équipe après un événement, ses anciennes soumissions seraient
attribuées à sa nouvelle équipe et fausseraient l'historique des classements. **Relier la
soumission à l'équipe pour laquelle elle compte fige cette information au moment de la
tentative.** Ce n'est donc pas une redondance : la donnée ne peut pas être retrouvée autrement.

### 4.6 Le score et le classement ne sont pas stockés
Le score d'une équipe se calcule entièrement à partir des données présentes : épreuves
validées (soumissions `est_valide = vrai`, chaque épreuve comptée **une seule fois** par équipe)
moins le coût des indices débloqués. Le classement se déduit du score et, en cas d'égalité,
de la date à laquelle le score final a été atteint. **Stocker le score créerait une donnée
calculée**, qui risquerait de devenir incohérente avec les soumissions et violerait la 3FN.
Il sera obtenu par une requête (ou une vue) en partie 2.

### 4.7 Domaine : une entité plutôt qu'un attribut texte
Les domaines sont identifiés par un nom unique et partagés entre de nombreuses épreuves.
**Une entité DOMAINE évite les variantes d'écriture** (« Crypto », « Cryptographie », « crypto »)
et permet de lister les domaines même quand aucune épreuve n'y est encore rattachée.

### 4.8 Difficulté : un attribut contrôlé plutôt qu'une entité
À l'inverse, la difficulté n'a que trois valeurs fixes, sans autre information associée.
**Un attribut avec un domaine de valeurs (CHECK en SQL) suffit** et évite une jointure inutile.

### 4.9 Le déblocage d'indice est rattaché à l'équipe
C'est l'équipe, et non le joueur, qui débloque un indice et perd des points. L'événement n'a pas
besoin d'être stocké : il se retrouve via INDICE → EPREUVE → EVENEMENT. Le stocker serait une
dépendance transitive.

### 4.10 Mots de passe et flags hachés
`hash_mdp` et `hash_flag` sont des CHAR(64), soit la taille fixe d'une empreinte SHA-256 en
hexadécimal, comme demandé par le sujet. Le flag proposé est conservé tel que soumis pour
garder une trace des tentatives (analyse de triche, statistiques).

---

## 5. Contraintes non représentables dans le MCD

Ces règles métier ne peuvent pas être exprimées par des cardinalités. Elles seront mises en place
en partie 2 (contraintes CHECK, UNIQUE, déclencheurs ou requêtes).

| # | Contrainte |
|---|---|
| C1 | Le capitaine d'une équipe (DIRIGER) doit être membre de cette équipe (APPARTENIR). |
| C2 | Une équipe compte au maximum 5 membres (le (1,5) n'est pas traduisible directement en SQL). |
| C3 | `date_heure_fin` > `date_heure_debut` pour un événement. |
| C4 | Une soumission doit avoir lieu entre le début et la fin de l'événement de l'épreuve. |
| C5 | L'équipe de la soumission (COMPTER_POUR) doit être l'équipe du joueur au moment de la soumission, et doit être inscrite à l'événement de l'épreuve. |
| C6 | Une équipe ne peut débloquer un indice que pour une épreuve d'un événement auquel elle est inscrite. |
| C7 | Une épreuve n'est comptée qu'une fois dans le score d'une équipe (calcul avec `DISTINCT`). |
| C8 | Une équipe disqualifiée n'apparaît pas dans le classement de l'événement concerné. |
| C9 | `nb_points` > 0, `cout_points` ≥ 0, `difficulte` ∈ {facile, moyen, difficile}. |
| C10 | La disqualification doit être prononcée par un organisateur (garanti par l'héritage). |

---

## 6. Justification de la 3FN

- **1FN** : tous les attributs sont atomiques (pas de liste de membres, de domaines ou d'indices
  dans un attribut) et chaque entité possède un identifiant.
- **2FN** : les entités avec un identifiant composé (INSCRIPTION, DISQUALIFICATION, ainsi que
  l'association DÉBLOQUER) n'ont que des attributs qui dépendent de **la totalité** de la clé :
  `date_inscription_evenement` dépend du couple (équipe, événement), pas de l'équipe seule ;
  `date_deblocage` dépend du couple (équipe, indice).
- **3FN** : aucun attribut non clé ne dépend d'un autre attribut non clé.
  - le nom du pays est isolé dans PAYS (sinon `nom_pays` dépendrait de `code_pays` dans PARTICIPANT) ;
  - l'événement d'un indice ou d'une soumission n'est pas répété : il se retrouve par l'épreuve ;
  - aucune donnée calculée n'est stockée (score, classement, nombre de membres, nombre de
    tentatives).

---

## 7. Améliorations proposées (bonus)

| Amélioration | Intérêt |
|---|---|
| Entité **PAYS** (code ISO + nom) | Évite les fautes de saisie, permet des statistiques par pays. |
| **date_creation_equipe** | Historique des équipes. |
| Entité **FICHIER** liée à EPREUVE | Les épreuves de CTF fournissent souvent des fichiers (binaire, capture réseau, image). L'empreinte SHA-256 permet aux joueurs de vérifier leur intégrité. |
| Soumission rattachée à l'équipe | Conserve un historique fiable des classements même si un joueur change d'équipe (voir §4.5). |
| Disqualification en entité | Trace l'organisateur à l'origine de la sanction (audit). |
