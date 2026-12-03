# Strategy — Pseudo-code

[← Précédent](Strategy-Structure) | [Accueil du wiki](Home) | [Suivant : Implementation Java →](Strategy-Implementation-Java)

Dans cet exemple, le contexte utilise plusieurs stratégies pour lancer différentes opérations arithmétiques.

## Interface Strategy

L'interface déclare les traitements communs à toutes les versions de l'algorithme. Le contexte l'utilise pour appeler l'algorithme défini par les stratégies concrètes.

```text
interface Strategy is
    method execute(a, b)
```

## Stratégies concrètes

Les stratégies concrètes implémentent l'interface `Strategy` et contiennent chacune leur algorithme.

```text
class ConcreteStrategyAdd implements Strategy is
    method execute(a, b) is
        return a + b

class ConcreteStrategySubtract implements Strategy is
    method execute(a, b) is
        return a - b

class ConcreteStrategyMultiply implements Strategy is
    method execute(a, b) is
        return a * b
```

## Contexte

Le contexte maintient une référence vers un objet stratégie. Il manipule les différentes stratégies à travers l'interface `Strategy`.

```text
class Context is
    private strategy: Strategy

    method setStrategy(Strategy strategy) is
        this.strategy = strategy

    method executeStrategy(int a, int b) is
        return strategy.execute(a, b)
```

Le contexte délègue le traitement à l'objet stratégie plutôt que d'implémenter plusieurs versions de l'algorithme.

## Client

Le client choisit une stratégie concrète et la transmet au contexte. Il doit connaître les différences entre les stratégies pour effectuer le bon choix.

```text
class ExampleApplication is
    method main() is
        Create context object.

        Read first number.
        Read last number.
        Read the desired action from user input.

        if (action == addition) then
            context.setStrategy(new ConcreteStrategyAdd())

        if (action == subtraction) then
            context.setStrategy(new ConcreteStrategySubtract())

        if (action == multiplication) then
            context.setStrategy(new ConcreteStrategyMultiply())

        result = context.executeStrategy(First number, Second number)

        Print result.
```

## Déroulement résumé

1. Le client crée le contexte.
2. Il récupère les deux nombres et l'opération souhaitée.
3. Il sélectionne la stratégie correspondante.
4. Le contexte exécute la stratégie sélectionnée.
5. Le résultat est affiché.

---

[← Précédent](Strategy-Structure) | [Accueil du wiki](Home) | [Suivant : Implementation Java →](Strategy-Implementation-Java)