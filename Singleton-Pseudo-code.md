# Singleton — Pseudo-code

[← Structure](Singleton-Structure) | [Accueil](Singleton-Home) | [Suivant: Implémentation Java →](Singleton-Implementation)

L'exemple ci-dessous reprend le cas d'une classe `Database` qui représente une connexion à une base de données.

```text
class Database

    private static instance : Database

    private constructor Database()
        // Initialisation de la connexion

    public static getInstance() : Database
        if instance == null
            instance = new Database()

        return instance

    public query(sql)
        // Exécuter une requête
```

## Utilisation par le client

```text
class Application

    main()
        foo = Database.getInstance()
        foo.query("SELECT ...")

        bar = Database.getInstance()
        bar.query("SELECT ...")

        // bar et foo désignent le même objet
```

## Lecture du pseudo-code

1. L'attribut `instance` est statique : il appartient à la classe et non à un objet particulier.
2. Le constructeur est privé : le client ne peut pas appeler directement `new Database()`.
3. `getInstance()` effectue une initialisation paresseuse.
4. Les appels suivants renvoient la référence déjà stockée.

Cette version simple convient à un programme qui n'utilise pas plusieurs threads simultanément. Elle n'est pas thread-safe : deux threads pourraient entrer simultanément dans le test `instance == null` et créer chacun un objet.

---

[← Structure](Singleton-Structure) | [Suivant: Implémentation Java →](Singleton-Implementation)
