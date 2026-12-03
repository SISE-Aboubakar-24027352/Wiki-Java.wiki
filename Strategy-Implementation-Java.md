# Strategy — Implémentation Java

[← Précédent](Strategy-Pseudo-code) | [Accueil](Home)

Cette implémentation reprend directement le pseudo-code : le contexte utilise une stratégie pour effectuer une addition, une soustraction ou une multiplication.

## 1. Interface Strategy

L'interface définit la méthode `execute`, commune à toutes les stratégies.

**Strategy.java**

```java
public interface Strategy {
    int execute(int a, int b);
}
```

## 2. Stratégies concrètes

Chaque classe implémente l'interface et fournit sa propre opération.

**ConcreteStrategyAdd.java**

```java
public class ConcreteStrategyAdd implements Strategy {

    @Override
    public int execute(int a, int b) {
        return a + b;
    }
}
```

**ConcreteStrategySubtract.java**

```java
public class ConcreteStrategySubtract implements Strategy {

    @Override
    public int execute(int a, int b) {
        return a - b;
    }
}
```

**ConcreteStrategyMultiply.java**

```java
public class ConcreteStrategyMultiply implements Strategy {

    @Override
    public int execute(int a, int b) {
        return a * b;
    }
}
```

## 3. Contexte

Le contexte conserve une référence vers une stratégie. Il délègue l'opération à l'objet associé.

**Context.java**

```java
public class Context {

    private Strategy strategy;

    public void setStrategy(Strategy strategy) {
        this.strategy = strategy;
    }

    public int executeStrategy(int a, int b) {
        return strategy.execute(a, b);
    }
}
```

La méthode `setStrategy` permet de remplacer la stratégie utilisée. La méthode `executeStrategy` exécute l'opération sans connaître sa classe concrète.

## 4. Client : Main

Le client crée le contexte, lit deux nombres et choisit la stratégie correspondant à l'opération demandée.

**Main.java**

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        Context context = new Context();

        System.out.print("Premier nombre : ");
        int a = scanner.nextInt();

        System.out.print("Deuxième nombre : ");
        int b = scanner.nextInt();

        System.out.print("Opération (+, -, *) : ");
        String action = scanner.next();

        if (action.equals("+")) {
            context.setStrategy(new ConcreteStrategyAdd());
        } else if (action.equals("-")) {
            context.setStrategy(new ConcreteStrategySubtract());
        } else if (action.equals("*")) {
            context.setStrategy(new ConcreteStrategyMultiply());
        } else {
            System.out.println("Opération inconnue.");
            scanner.close();
            return;
        }

        int result = context.executeStrategy(a, b);
        System.out.println("Résultat : " + result);

        scanner.close();
    }
}
```

## 5. Organisation des fichiers

Placez les classes dans le même dossier :

```text
src/
├── Strategy.java
├── ConcreteStrategyAdd.java
├── ConcreteStrategySubtract.java
├── ConcreteStrategyMultiply.java
├── Context.java
└── Main.java
```

Depuis le dossier `src`, compilez puis exécutez le programme :

```bash
javac *.java
java Main
```

## 6. Exemple d'exécution

```text
Premier nombre : 8
Deuxième nombre : 4
Opération (+, -, *) : *
Résultat : 32
```

## À retenir

- `Strategy` définit une méthode commune.
- Les stratégies concrètes réalisent chacune une opération différente.
- `Context` délègue le calcul à la stratégie qu'il possède.
- `Main`, le client, choisit la stratégie et la transmet au contexte.
- La stratégie peut être remplacée avec `setStrategy`, sans modifier le contexte.

---

[← Précédent](Strategy-Pseudo-code) | [Accueil](Home)
