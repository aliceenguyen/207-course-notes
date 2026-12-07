# Chapter 3 — Written Exercises

## Question 1: From UML to Java

Reading the diagram ([uml-accounts.png](../images/uml-accounts.png)):

- `Account` is in italics, so it is an **abstract class**. `withdraw` is also in
  italics, so it is an **abstract method**.
- `#` means `protected`, `-` means `private`, and `+` means `public`.
- `ChequingAccount` and `SavingsAccount` connect to `Account` with **solid**
  lines and hollow triangles. That is generalization, so they `extends Account`.
- `SavingsAccount` connects to `InterestBearing` with a **dashed** line and a
  hollow triangle. That is realization, so it `implements InterestBearing`.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance) {
        super(balance);
    }

    public boolean withdraw(double amount) {
        if (balance - amount < -overdraftLimit) {
            return false;
        }
        balance -= amount;
        return true;
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    public boolean withdraw(double amount) {
        if (amount > balance) {
            return false;
        }
        balance -= amount;
        return true;
    }

    public void addInterest() {
        balance += balance * rate;
    }
}
```

Things the diagram does not show, which you must fill in when writing the code:

- `Account` has no no-argument constructor, so each subclass needs a constructor
  that calls `super(balance)`. Otherwise the code does not compile.
- The subclasses do not redeclare `deposit`; they inherit it from `Account`.
- Each concrete subclass must override `withdraw`, because it is abstract in
  `Account`.
- The method bodies are not part of the diagram. The ones above are one
  reasonable choice: a chequing account may go negative up to its overdraft
  limit, and a savings account may not go negative at all.

## Question 2: From Java to UML

Answer diagram:
[plantuml/exercises/vehicles-uml-starter.puml](../plantuml/exercises/vehicles-uml-starter.puml)

```
interface Chargeable {
  + charge() : void
}

abstract class Vehicle {          (name in italics)
  # make : String
  + Vehicle(make : String)
  + {abstract} maxSpeed() : int   (method in italics)
}

class Car {
  + Car(make : String)
  + maxSpeed() : int
}

class ElectricCar {
  - batteryLevel : int
  + ElectricCar(make : String)
  + maxSpeed() : int
  + charge() : void
}

Vehicle    <|--  Car           (solid line, hollow triangle: generalization)
Car        <|--  ElectricCar   (solid line, hollow triangle: generalization)
Chargeable <|..  ElectricCar   (dashed line, hollow triangle: realization)
```

Why each piece looks the way it does:

- `Vehicle` is declared `abstract`, and so is `maxSpeed`. Both are shown in
  italics (`{abstract}` in PlantUML).
- `make` is `protected`, so it gets `#`. `batteryLevel` is `private`, so it gets
  `-`. Constructors and methods are `public`, so they get `+`.
- `Car extends Vehicle` and `ElectricCar extends Car` give two generalization
  arrows. `ElectricCar` does **not** get a direct arrow to `Vehicle`: it is
  already a `Vehicle` through `Car`.
- `ElectricCar implements Chargeable` gives one realization arrow. `Car` does
  not implement `Chargeable`, so there is no arrow from `Car`.
- `Car` and `ElectricCar` both list `maxSpeed()` because each overrides it.
  `charge()` appears on `ElectricCar` because it implements the interface
  method.
