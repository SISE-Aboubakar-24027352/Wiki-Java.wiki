# Strategy — Structure

[← Précédent](Strategy-Probleme-Solution) | [Accueil du wiki] (Home) | [Suivant : Pseudo-code →](Strategy-Pseudo-code)

## Diagramme de structure

![Structure du patron Strategy](https://refactoring.guru/images/patterns/diagrams/strategy/structure-1.5x.png?id=5b1c6376b06374719dcae95455b068d8)

## Rôle des composants

1. **Contexte** : garde une référence vers une stratégie concrète et communique avec elle uniquement à travers l'interface stratégie.
2. **Interface Stratégie** : commune à toutes les stratégies concrètes. Elle déclare une méthode que le contexte utilise pour exécuter une stratégie.
3. **Stratégies concrètes** : implémentent différentes variantes d'algorithmes utilisées par le contexte.
4. **Exécution** : lorsque le contexte doit lancer un algorithme, il appelle la méthode de l'objet stratégie associé. Il ne connaît pas les détails de son fonctionnement.
5. **Client** : crée une stratégie concrète et la transmet au contexte. Le contexte expose un setter qui permet de remplacer la stratégie pendant l'exécution.

## Relations

- Les stratégies concrètes partagent une même interface.
- Le contexte possède une référence vers une stratégie.
- Le contexte délègue l'exécution à cette stratégie.
- Le client choisit la stratégie et peut la remplacer à l'exécution.

---

[← Précédent](Strategy-Probleme-Solution) | [Accueil du wiki](Home) | [Suivant →](Strategy-Pseudo-code)