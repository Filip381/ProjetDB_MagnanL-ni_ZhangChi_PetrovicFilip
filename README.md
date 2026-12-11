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

Toutes les propriétés sont obligatoires, sauf `quittee_le`. Le pays est facultatif grâce à l'association RÉSIDER. Les identifiants techniques sont des entiers. Les longueurs proposées décrivent les domaines de valeurs et pourront être précisées en partie 2.

| Entité ou association | Propriété | Domaine et règle |
|---|---|---|
| PARTICIPANT | `id_participant` | Entier, identifiant |
| PARTICIPANT | `pseudo`, `email` | Textes courts, chacun unique sur la plateforme |
| PARTICIPANT | `empreinte_mdp` | Chaîne fixe de 64 caractères contenant l'empreinte du mot de passe |
| PARTICIPANT | `inscrit_le` | Date et heure de création du compte |
| PAYS | `code_pays`, `nom_pays` | Code ISO à deux lettres (identifiant) et libellé |
| ÉQUIPE | `id_equipe`, `nom_equipe`, `creee_le` | Identifiant, nom unique, date et heure de création |
| ADHÉSION | `id_adhesion`, `rejointe_le`, `quittee_le` | Identifiant, début et fin de l'adhésion. Une fin absente indique une adhésion en cours |
| ÉVÉNEMENT | `id_evenement`, `nom_evenement`, `description` | Identifiant, nom et texte de description |
| ÉVÉNEMENT | `debute_le`, `finit_le` | Dates et heures. La fin suit le début |
| INSCRIPTION | `id_inscription`, `inscrite_le` | Identifiant et date et heure d'inscription à l'événement. Unicité du couple équipe–événement |
| DISQUALIFICATION | `id_disqualification`, `prononcee_le`, `motif` | Identifiant, date et heure de la sanction, motif |
| ÉPREUVE | `id_epreuve`, `titre`, `enonce` | Identifiant, titre et texte de l'énoncé |
| ÉPREUVE | `difficulte`, `points`, `empreinte_flag` | Facile, moyen ou difficile. Nombre entier de points positif. Empreinte du flag attendu sur 64 caractères |
| DOMAINE | `nom_domaine` | Libellé unique du domaine. Identifiant |
| INDICE | `id_indice`, `texte_indice`, `cout_points` | Identifiant, texte et coût entier en points, supérieur ou égal à zéro |
| SOUMISSION | `id_soumission`, `soumise_le`, `flag_propose`, `est_valide` | Identifiant, date et heure de la tentative, valeur soumise, résultat valide ou invalide |
| DÉBLOQUER | `debloque_le` | Date et heure du déblocage pour une inscription et un indice donnés |

## 3. Le MCD

[Modèle éditable dans Looping (`mcd.loo`)](mcd.loo)

![MCD Merise de la plateforme CTF, exporté depuis Looping](mcd.png)

### Entités et identifiants

| Entité | Identifiant |
|---|---|
| PARTICIPANT | `id_participant` |
| JOUEUR, ORGANISATEUR | `id_participant` hérité de PARTICIPANT |
| PAYS | `code_pays` |
| ÉQUIPE | `id_equipe` |
| ADHÉSION | `id_adhesion` |
| ÉVÉNEMENT | `id_evenement` |
| INSCRIPTION | `id_inscription`, avec unicité du couple équipe–événement |
| DISQUALIFICATION | `id_disqualification`, une au plus par inscription |
| ÉPREUVE | `id_epreuve` |
| DOMAINE | `nom_domaine` |
| INDICE | `id_indice` |
| SOUMISSION | `id_soumission` |

La partition **XT** est totale et exclusive. Chaque PARTICIPANT est soit JOUEUR, soit ORGANISATEUR. Les deux spécialisations héritent de l'identifiant du participant.

### Associations et cardinalités

| Association | Première entité | Deuxième entité | Propriété |
|---|---|---|---|
| RÉSIDER | PARTICIPANT (0,1) | PAYS (0,n) | |
| FONDER | JOUEUR (0,n) | ÉQUIPE (1,1) | |
| ADHÉRER | JOUEUR (0,n) | ADHÉSION (1,1) | |
| REJOINDRE | ÉQUIPE (1,n) | ADHÉSION (1,1) | |
| ORGANISER | ORGANISATEUR (0,n) | ÉVÉNEMENT (1,1) | |
| INSCRIRE | ÉQUIPE (0,n) | INSCRIPTION (1,1) | |
| CONCERNER | ÉVÉNEMENT (0,n) | INSCRIPTION (1,1) | |
| SANCTIONNER | INSCRIPTION (0,1) | DISQUALIFICATION (1,1) | |
| PRONONCER | ORGANISATEUR (0,n) | DISQUALIFICATION (1,1) | |
| PROPOSER | ÉVÉNEMENT (1,n) | ÉPREUVE (1,1) | |
| CONCEVOIR | ORGANISATEUR (0,n) | ÉPREUVE (1,1) | |
| RELEVER_DE | ÉPREUVE (1,1) | DOMAINE (0,n) | |
| AIDER | ÉPREUVE (0,n) | INDICE (1,1) | |
| DÉBLOQUER | INSCRIPTION (0,n) | INDICE (0,n) | `debloque_le` |
| EFFECTUER | ADHÉSION (0,n) | SOUMISSION (1,1) | |
| CIBLER | ÉPREUVE (0,n) | SOUMISSION (1,1) | |

## 4. Choix de modélisation

### 4.1 Joueur et organisateur

L'héritage permet de relier chaque association au bon sous-type. Seul un JOUEUR peut fonder une équipe ou y adhérer. Seul un ORGANISATEUR peut créer un événement, concevoir une épreuve ou prononcer une disqualification. La partition XT garantit exactement un rôle par participant.

### 4.2 Équipe, capitaine et historique

FONDER identifie le joueur qui crée l'équipe et devient son capitaine. Le sujet ne décrit pas de transfert du capitanat. Le modèle garde donc le fondateur comme capitaine de l'équipe et impose son adhésion active. Le modèle autorise un joueur à avoir fondé plusieurs équipes au fil du temps. Les règles sur les adhésions actives empêchent qu'il soit membre de deux équipes en même temps.

Une ADHÉSION relie un joueur à une équipe pour une période. Une association avec une seule date aurait perdu l'historique lorsqu'un joueur change d'équipe ou revient dans une ancienne équipe. Les cardinalités de l'ADHÉSION décrivent l'historique. La limite de cinq concerne les adhésions actives à un instant donné.

### 4.3 Inscription et disqualification

Faire de l'inscription une entité permet de lui rattacher la disqualification et les déblocages d'indices. L'unicité équipe–événement préserve la règle d'une seule inscription par couple. La cardinalité (0,1) de SANCTIONNER garantit au plus une disqualification par inscription.

La disqualification a ses propres données, avec une date, un motif et l'organisateur qui la prononce. Une inscription sans sanction reste possible. L'inscription est conservée pour l'historique et l'équipe est exclue du classement concerné.

### 4.4 Soumissions, indices et domaines

La soumission pointe vers l'adhésion effective au moment de la tentative. On retrouve ainsi le joueur et son équipe même après un changement d'équipe. Une épreuve peut recevoir plusieurs tentatives du même joueur, car chaque tentative possède son propre identifiant.

Le déblocage est rattaché à l'inscription de l'équipe. On peut ainsi vérifier que l'indice appartient à l'événement de l'inscription. Le couple inscription–indice identifie un déblocage et empêche de facturer deux fois le même indice.

Une entité DOMAINE permet de partager des libellés uniques entre épreuves. La difficulté possède seulement trois valeurs prévues par le sujet et reste un attribut à valeurs contrôlées. Les flags attendus et les mots de passe sont représentés par leurs empreintes. Le flag proposé est conservé comme le demande le sujet.

### 4.5 Score et classement

Pour une inscription, on additionne les points des épreuves de l'événement ayant au moins une soumission valide de l'équipe. Pour chaque épreuve, seule la première validation rapporte des points. On soustrait ensuite le coût de chaque indice débloqué par cette inscription. Les équipes disqualifiées sont exclues du classement, qui est trié par score décroissant.

Pour départager deux équipes à score égal, on rejoue les gains et les coûts dans l'ordre des dates et heures. La première date à laquelle le cumul atteint le score final sert de départage. Le score initial vaut zéro au début de la participation à l'événement. Des changements au même instant sont additionnés ensemble. Si la date de départage est aussi identique, le sujet ne précise pas de critère supplémentaire. Le score et le rang restent calculés à partir des données du modèle.

## 5. Contraintes non représentables dans le MCD

| Règle | Vérification métier |
|---|---|
| C1. Unicité | Pseudo et courriel sont uniques individuellement. Le nom de l'équipe et le couple équipe–événement sont également uniques. |
| C2. Périodes d'adhésion | Une fin renseignée est postérieure au début. Les périodes d'un même joueur ne se chevauchent pas. Une période inclut son début et exclut sa fin. |
| C3. Taille et capitaine | À partir de sa création, une équipe compte de 1 à 5 membres actifs. Le fondateur fait partie de ces membres et son adhésion commence à la création. |
| C4. Dates d'événement | La fin de l'événement est postérieure à son début. |
| C5. Soumission autorisée | La tentative a lieu pendant l'événement et pendant l'adhésion référencée. L'équipe de cette adhésion est déjà inscrite à l'événement de l'épreuve. |
| C6. Déblocage autorisé | L'épreuve de l'indice relève de l'événement de l'inscription. Le déblocage est compté une seule fois pour le couple inscription–indice. |
| C7. Sanction | La date de disqualification est au moins égale à la date d'inscription. L'équipe sanctionnée est exclue du classement de cet événement. |
| C8. Valeurs | Les points d'une épreuve sont positifs, le coût d'un indice est positif ou nul et la difficulté a une des trois valeurs du sujet. |
| C9. Classement | Une première validation par épreuve rapporte ses points. Chaque déblocage retire son coût. Le départage utilise l'ordre décrit en section 4.5. |

## 6. Justification de la 3FN

- **1FN**. Chaque propriété est atomique. Par exemple, les membres d'une équipe et les indices d'une épreuve sont représentés par des associations.
- **2FN**. Les propriétés dépendent de la totalité d'une clé. Dans DÉBLOQUER, la date dépend du couple inscription–indice. Pour INSCRIPTION, la date dépend de l'inscription, donc de son identifiant ou du couple candidat équipe–événement.
- **3FN**. Aucun attribut non-clé ne détermine un autre attribut non-clé de la même entité. Le nom du pays dépend de son code dans PAYS. Une soumission retrouve le joueur et l'équipe par son ADHÉSION, et l'événement par son ÉPREUVE. Les identifiants correspondants ne sont pas répétés dans SOUMISSION. Le texte et le coût d'un indice dépendent de l'indice. DÉBLOQUER conserve uniquement la date propre à son couple.

## 7. Améliorations proposées (bonus)

- Le référentiel PAYS permet d'utiliser des libellés cohérents et de produire des statistiques par pays quand l'information a été renseignée.
- L'historique des adhésions conserve l'équipe d'origine d'une soumission, y compris si un joueur revient dans une équipe qu'il avait quittée.
- La date de création d'une équipe et l'identité de l'organisateur d'une sanction facilitent le suivi des événements.
