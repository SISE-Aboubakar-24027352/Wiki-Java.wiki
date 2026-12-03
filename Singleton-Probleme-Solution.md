# Singleton — Problème et solution

[← Intention](Singleton-Intention) | [Accueil](Singleton-Home) | [Suivant: Structure →](Singleton-Structure)

## 1. Le problème

Le Singleton répond à deux problèmes liés :

### Garantir une seule instance

Un constructeur classique crée un nouvel objet à chaque appel. Il ne permet donc pas, à lui seul, de garantir qu'un seul objet existe.

Ce contrôle est utile lorsqu'une ressource doit être partagée, par exemple une connexion à une base de données ou un fichier.

### Fournir un point d'accès global

Une variable globale permettrait d'accéder facilement à un objet, mais n'importe quelle partie du programme pourrait remplacer sa valeur. Le Singleton fournit un accès global tout en protégeant l'instance stockée.

Ces deux responsabilités réunies peuvent enfreindre le principe de responsabilité unique (*Single Responsibility Principle*).

## 2. La solution

Les implémentations du Singleton reposent sur deux éléments :

1. Le constructeur de la classe est déclaré `private`. Le code extérieur ne peut donc pas créer directement un objet avec `new`.
2. Une méthode statique, généralement nommée `getInstance()`, contrôle la création et l'accès à l'objet.

La méthode `getInstance()` vérifie si l'instance existe déjà :
- si elle n'existe pas, elle la crée et la stocke dans un attribut statique ;
- si elle existe, elle renvoie l'objet déjà stocké.

Cette technique est une **initialisation paresseuse** (*lazy initialization*) : l'objet est créé uniquement lors du premier appel.

## 3. Déroulement

```mermaid
sequenceDiagram
    participant A as Classe A
    participant B as Classe B
    participant S as Singleton
    A->>S: getInstance()
    Note over S: instance == null
    S->>S: new Singleton()
    S-->>A: instance
    B->>S: getInstance()
    Note over S: instance != null
    S-->>B: instance existante
```

---

[← Intention](Singleton-Intention) | [Suivant: Structure →](Singleton-Structure)