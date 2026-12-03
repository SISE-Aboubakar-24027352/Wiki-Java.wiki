# Singleton — Structure

[← Problème et solution](Singleton-Probleme-Solution) | [Accueil](Singleton-Home) | [Suivant: Pseudo-code →](Singleton-Pseudo-code)

## Diagramme de classes

```mermaid
classDiagram
    class Singleton {
        -static Singleton instance
        -Singleton()
        +static getInstance() Singleton
        +uneMethodeMetier()
    }
    class Client
    Client ..> Singleton : getInstance()
```

## Rôle des éléments

### Singleton

La classe Singleton contient les éléments nécessaires pour contrôler sa propre instanciation :

- **`instance`** : attribut `static` et `private` qui stocke l'unique objet.
- **`Singleton()`** : constructeur privé, inaccessible depuis le code client.
- **`getInstance()`** : méthode statique publique qui crée l'objet au premier appel ou renvoie celui qui existe déjà.
- **Méthodes métier** : opérations réalisées par l'instance, par exemple `query()` pour une classe de connexion à une base de données.

### Client

Le client ne construit pas directement le Singleton. Il appelle `Singleton.getInstance()` pour obtenir l'objet partagé.

## À retenir

Le constructeur privé empêche la création directe d'instances depuis l'extérieur. La méthode statique `getInstance()` constitue le seul point d'accès prévu pour obtenir l'objet.

---

[← Problème et solution](Singleton-Probleme-Solution) | [Suivant: Pseudo-code →](Singleton-Pseudo-code)