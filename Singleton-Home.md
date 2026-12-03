# Singleton — Accueil

**Singleton** est un patron de conception de création qui garantit qu'une classe ne possède qu'une seule instance et fournit un point d'accès global à celle-ci.

## Contenu

1. [[Intention|Singleton-Intention]]
2. [[Problème et solution|Singleton-Probleme-Solution]]
3. [[Structure|Singleton-Structure]]
4. [[Pseudo-code|Singleton-Pseudo-code]]
5. [[Implémentation Java|Singleton-Implementation]]
6. [[Avantages, limites et cas d'utilisation|Singleton-Avantages-Limites]]

## Analogie avec le monde réel

Le gouvernement d'un pays illustre le Singleton : un pays ne possède qu'un seul gouvernement officiel. Le titre « gouvernement de X » sert de point d'accès global à ce groupe.

## Schéma de séquence

```mermaid
sequenceDiagram
    participant A as Classe A
    participant B as Classe B
    participant S as Singleton
    A->>S: getInstance()
    Note over S: instance == null : création
    S-->>A: instance créée
    B->>S: getInstance()
    Note over S: instance déjà créée
    S-->>B: même instance
```

---

[Accueil du wiki](Home)