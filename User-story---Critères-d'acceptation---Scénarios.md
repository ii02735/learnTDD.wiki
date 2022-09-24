## User story

**User story** : simple instruction qui décrit ce qu'un système apporte comme fonctionnalité à un utilisateur (ou ce que le système va lui apporter)

Il s'agit ainsi d'un cas d'utilisation que le système devra réaliser.

**Règles à respecter :**

- Une User Story est écrit avec le **langage naturel** (il n'y a pas de vocabulaire avancé ou technique)

- Une User Story se concentre sur le QUI (en tant que qui réalise l'action), et pas COMMENT (comment l'action est réalisée)

--------------

## Format d'une US

- **En tant que** <acteur>, **je souhaite** <action>, **afin que je puisse** <justification> (prouver la valeur / **justifier la réalisation de la fonctionnalité**)

Exemple : en tant que CLIENT, je souhaite AVOIR LA POSSIBILITÉ DE VÉRIFIER LE STATUT DE MA COMMANDE, afin que je puisse SAVOIR QUAND JE VAIS LA RECEVOIR.

--------------

## Épic

Il est possible de découper une ÉPIC (**une "grosse" US en plusieurs User Story**) :

Exemple :

En tant que passager, je souhaite pouvoir m'enregistrer sur mon vol afin de recevoir mon ticket d'embarcation.

On peut découper cela en 3 :

- En tant que passager, je souhaite avoir la possibilité de sélectionner un siège
- En tant que passager, je souhaite avoir la possibilité de surclasser mon siège
- En tant que passager, je souhaite avoir la possibilité de recevoir mon ticket / mon billet, sur mon téléphone mobile...

--------------

## Limitations des US

- **Trop bref**, et trop de haut niveau (se rapproche trop du point de vue de l'utilisateur)
- L’entièreté du système **n'a pas forcément besoin d'impliquer l'utilisateur**, ou n'est pas intéressant l'utilisateur
- N'est pas approprié pour indiquer **ce que le système "NE DOIT PAS FAIRE"**, la rédaction serait trop longue
- N'est pas approprié pour indiquer tout ce qui est **besoin de qualité**, ou **l'implémentation des contraintes**

--------------

## Ajouter des détails = les critères d'acceptation

Les critères d'acceptation sont là pour pouvoir enrichir les US, car ***elles sont trop brèves.***

Elles se composent sous la forme d'une **LISTE** d'éléments qui permettent :

- De **limiter** le périmètre (d'appliquer des frontières) des US
- **Développer des tests** pour confirmer que la US a correctement été implémentée
- Permet de stimuler **la réflexion de la team**
- Ces éléments **peuvent être modifiés, supprimés, ou enrichis** à l'aide de l'implémentation des US

On aboutit à la rédaction de ces critères d'acceptation, souvent à l'aide d'une **discussion avec l'équipe**.

Exemple :

US : en tant que passager, je dois pouvoir avoir surclasser mon siège en première classe.

Critères d'acceptation (exemple) :

- Un passager **doit** payer son surclassement à l'aide de sa carte bancaire
- Un passager **peut à tout moment** surclasser sa réservation durant l'enregistrement
- Un passager **peut surclasser les passagers** qui sont associés à la même réservation (réservation pour plusieurs personnes, comme une famille par exemple)

Le nombre de critères d'acceptation peut être très variable, et indéfini, il existe plusieurs manières de lister des critères d'acceptation.

--------------

## Ajouter des détails aux critères d'acceptation -> les scénarios
	
Étant donné que le nombre de critères d'acceptation **ne peut pas être limité**, on peut passer par des scénarios **pour ajouter davantage d'informations pour chaque critère d'acceptation.**

**Définition d'un scénario :**

- Une simple phrase décrivant une **condition**, une **situation**, ou un **événement** qui peut se produire, quand l'US est exécuté par le système

- Les conditions / les situations **attendues** (nominal), **inattendues** (exceptionnelles), normal ou anormal, initiés par l'utilisateur ou pas.

**Ce sont des cas qu'il faut prévoir.**

**Définition alternative :**

On peut **distinguer un scénario**, par rapport à **un critère d'acceptation**, si on souhaite apporter des **exemples** à la description d'un critère d'acceptation, et notamment si ces exemples se place sous la perspective d'un utilisateur du système.

Un exemple de scénario, avec notre premier critère d'acceptation : 

Le passager souhaite payer son surclassement, mais le système de paiement n'est pas fonctionnel.

D'autres exemples de scénario pour notre US :

- Un passager d'une réservation surclasse sa réservation, alors qu'il n'a pas de siège assigné
- Un passager sur une réservation surclasse son siège, mais paye avec une carte bancaire invalide
- Un passager essaye de surclasser son siège alors que l'enregistrement est terminé

On peut avoir énormément de scénarios, **mais la rédaction des scénarios doit se faire ENSEMBLE**, ou alors il faut au moins avoir une partie qui contrôle la rédaction (testeurs, développeurs, PO...)

### Cas d'usage de scénarios 

- Plus concret et précis dans les interactions
- Permet de se concentrer sur le positif et négatif (ce qui ne devrait pas être fait, ce qui est anormal, atypique, ou on se retrouve avec des données invalides)
- Permet de prioriser les tests

--------------

## Plusieurs processus possibles

En réalité, il existe plusieurs manières d'exprimer son besoin :

- Méthode 1 : rédiger les US, rédiger les critères d'acceptation
- Méthode 2 : rédiger les US, rédiger les critères d'acceptation, et rédiger les scénarios
- Méthode 3 : rédiger les US, rédiger les scénarios