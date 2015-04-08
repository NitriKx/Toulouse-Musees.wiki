# User Stories

***

## Recherche de musée 

### Description

En tant qu’utilisateur,
Je peux effectuer une recherche de Musées, En vue d’effectuer une demande de visites.

### Tests d’acceptations

Étant donné :
* l’URL d’accès à l’application

Quand :
* J’accède à la page d’accueil de l’application depuis mon navigateur

Alors :
* Je dispose de l’interface du moteur de recherche de Musée ;
* Les critères de recherche disponibles dans l’interface sont les suivants :
  * Chaîne de caractères contenue dans le nom du musée
  * Code postal (liste déroulante)
  * Chaîne de caractères contenue dans le nom de la rue du musée
* Aucun musée n’apparaît sur la page

Quand :
* J’effectue une recherche de musée selon les critères disponibles dans l’interface
de recherche
￼￼
Alors :
* La liste de résultats affiche pour chaque musée correspondant à la recherche :
  * son nom
  * son numéro de téléphone
  * son adresse
  * ses accès métro et bus
  * les horaires
  * son gestionnaire
* Les résultats s’affichent avec un maximum de 5 musées par page.

***

## Sélection d’un musée pour ajout à la liste de « mes musées préférés»

### Description

En tant qu’utilisateur navigant sur les pages affichant les résultats d’une recherche, Je peux ajouter un musée à la liste des musées qui m’intéressent
En vue de spécifier une demande de visite pour ces musées.

### Tests d’acceptations

Étant donné :
* la page d’accueil de l’application affichant une liste de musées contenant au
moins 3 musées

Alors :
* chaque ligne de résultat correspondant à un musée fait apparaître un bouton
« ajouter à ma liste de musées » .

Quand :
* je clique sur le bouton « ajouter à ma liste de musées » correspondant à un
musée

Alors :
* la liste intitulée « mes musées préférés » apparaît dans un encart à droite de
l’écran,
* la liste affiche le nom du musée que je viens de sélectionner,
* je ne peux plus cliquer sur le bouton me permettant d’ajouter ce même musée à
la liste

Quand :
* je clique sur le bouton « ajouter à ma liste de musées » correspondant à un autre
musée

Alors :
* la liste de mes musées préférés est mise à jour et affiche donc les noms des deux
musées sélectionnés triés par ordre croissant sur les noms.

***

## Suppression d’un musée de la liste « mes musées préférés »

## Description
En tant qu’utilisateur,
Je peux supprimer un musée de la liste des musées qui m’intéressent

## Tests d’acceptations

Étant donné :
* la page d’accueil de l’application affichant dans la liste « mes musées préférés »
au moins 2 musées

Alors :
* chaque ligne correspondant à un musée dans la liste « mes musées préférés » fait
apparaître un bouton « supprimer de ma liste de musées » .

Quand :
* je clique sur le bouton « supprimer de ma liste de musées » correspondant à un
musée

Alors :
* le musée correspondant est supprimer effectivement de la liste « mes musées
préférés »

Quand :
* j’effectue une recherche qui fait apparaître le musée que je viens de supprimer de
ma liste de musées préférés

Alors :
* le bouton «ajouter à ma liste de musées » est de nouveau actif pour ce musée.

***

## Demande de visite

### Description
En tant qu’utilisateur ayant sélectionné des musées dans ma liste de musées préférés, Je peux effectuer une demande de visite pour ces musées pour un maximum de 6 personnes,
En vue de visiter ces musées en famille.

### Tests d’acceptations

Étant donné :
* la page d’accueil de l’application affichant dans la liste « mes musées préférés »
au moins 1 musée

Alors :
* je dispose d’un bouton dans l’encart « mes musées préférés » intitulé « Effectuer
une demande de visite ».

Quand :
* je clique sur le bouton « Effectuer une demande de visite »

Alors :
* je suis envoyé sur une nouvelle page pour la saisie de demande de visites,
* la page affiche la liste de mes musées préférés
* la page affiche le formulaire de saisie contenant les champs suivants
  * la date de début et de fin de la période pendant laquelle je souhaite réaliser la visite,
  * le nombre de personnes présentes à la visite avec une indication que le nombre de personnes ne peut excéder 6.

Quand :
* je saisie dans les champs de formulaire des informations non valides ET
* je soumets le formulaire

Alors :
* un message d’erreur s’affiche sur la page
* je peux de nouveau saisir les informations dans les champs de formulaire.

Quand :
* je saisie les informations demandées valides ET
* je soumets le formulaire

Alors :
* l’application me communique mon code de demande accompagné d’un message
indiquant que la demande sera traitée prochainement.


***

## Accès à mes demandes de visite (Optionnel)

### Description
En tant qu’utilisateur,
Je dispose d’un accès à mes demandes,
de telle sorte que je puisse contrôler l’état d’avancement du traitement de mes demandes.

### Tests d’acceptations

Étant donné :
* un utilisateur accédant à la page d’accueil de l’application

Alors :
* je dispose d’un lien dans une barre de menu horizontale en haut de la page me
permettant d’accéder à la liste de mes demandes

Étant donné :
* un utilisateur ayant au moins une demande en cours accédant à la page d’accueil
de l’application

Quand :
* je clique sur le lien d’accès à mes demandes

Alors :
* je suis envoyé sur une nouvelle page,
* un formulaire me permet de saisir le code de la demande.

Quand :
* je saisis un code erroné et
* je soumets le formulaire

Alors :
* un message d’erreur s’affiche au dessus du formulaire de saisie du numéro de
demande,
* je peux saisir un nouveau code.

Quand :
* je saisis un code correspondant à une de mes demandes

Alors :
* la demande s’affiche en récapitulant toutes les informations de la demande ainsi
que son statut (En cours de traitement, Confirmée, Refusée)
  * si la demande est refusée, le message d’explication suivant doit accompagner
le statut : « Aucun guide disponible sur cette période »,
  * si la demande est acceptée, la date de début de la visite et sa date de fin
doivent être indiquées.