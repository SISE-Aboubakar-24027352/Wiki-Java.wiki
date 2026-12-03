# Strategy — Problème et solution

[← Précédent](Strategy-Intention) | [Accueil du wiki](Home) | [Suivant : Structure →](Strategy-Structure)

## Problème

Imaginons une application de navigation destinée aux voyageurs. Sa fonctionnalité principale est une carte permettant de s'orienter dans une ville.

La fonctionnalité de planification d'itinéraire permet à l'utilisateur de saisir une adresse et d'obtenir un chemin vers sa destination.

La première version ne trace que des itinéraires routiers. Par la suite, l'application ajoute les trajets à pied, les transports en commun, les itinéraires à vélo et les trajets passant par des attractions touristiques.

![Problème : le code du navigateur grossit](https://refactoring.guru/images/patterns/diagrams/strategy/problem-1.5x.png?id=31d1042ffc28056845e45d5c616da2a9)

> Le code du navigateur grossit à vue d'œil.

Chaque nouvel algorithme augmente la taille de la classe principale `Navigateur`. Les modifications d'un algorithme peuvent également affecter le reste de la classe et augmenter les risques de régression.

Le travail en équipe devient plus difficile : l'ajout d'une fonctionnalité nécessite de modifier une classe importante, ce qui peut provoquer des conflits lors des fusions.

## Solution

Le patron Strategy propose de décomposer les différents algorithmes en classes séparées, appelées **stratégies**.

La classe originale, appelée **contexte**, conserve une référence vers une stratégie. Au lieu d'effectuer elle-même le traitement, elle le délègue à l'objet stratégie associé.

Le contexte ne choisit pas l'algorithme. C'est le client qui lui transmet la stratégie à utiliser. Le contexte communique avec celle-ci à travers une interface générique.

![Solution : stratégies de planification d'itinéraire](https://refactoring.guru/images/patterns/diagrams/strategy/solution-1.5x.png?id=ce3d4e57f4a2a06ebc96f2607b3d6691)

> Stratégies de planification d'itinéraire.

Dans l'application de navigation, chaque algorithme peut être extrait dans sa propre classe. Chaque classe possède une méthode `tracerItinéraire`, qui accepte une origine et une destination et retourne une liste de points de passage.

La classe principale se concentre sur son rôle : afficher les points de passage sur la carte. Elle possède également une méthode permettant de changer la stratégie d'itinéraire active.

## Résultat

Le contexte devient indépendant des stratégies concrètes. Il est donc possible de modifier ou d'ajouter des algorithmes sans modifier le contexte ni les autres stratégies.

---

[← Précédent](Strategy-Intention) | [Accueil du wiki](Home) | [Suivant →](Strategy-Structure)