# Singleton — Intention

[← Accueil Singleton](Singleton-Home) | [Accueil du wiki](Home) | [Suivant: Problème et solution →](Singleton-Probleme-Solution)

Le **Singleton** est un patron de conception de création. Son objectif est double :

- **Garantir qu'une classe ne possède qu'une seule instance.**
- **Fournir un point d'accès global** à cette instance.

Il est notamment utile lorsqu'un objet contrôle une ressource partagée, comme une base de données ou un fichier.

Le code client peut demander l'objet à plusieurs reprises sans créer de nouvelles instances : chaque appel récupère le même objet.

![Exemple d'un singleton](https://refactoring.guru/images/patterns/content/singleton/singleton-2x.png)

---

[← Accueil Singleton](Singleton-Home) | [Suivant: Problème et solution →](Singleton-Probleme-Solution)