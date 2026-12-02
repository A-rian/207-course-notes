# Chapter 3: UML to Java

The solid inheritance arrows correspond to `extends`.
The dashed interface-realization arrow corresponds to `implements`.

The declarations below show the required structure. Method bodies are
placeholders because this question asks for declarations, not implementation.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        // Implementation omitted.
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

    @Override
    public boolean withdraw(double amount) {
        throw new UnsupportedOperationException("Declaration sketch only");
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        throw new UnsupportedOperationException("Declaration sketch only");
    }

    @Override
    public void addInterest() {
        // Implementation omitted.
    }
}
```

Both subclasses call `super(balance)` because Account has no no-argument
constructor. SavingsAccount inherits from Account and implements the
InterestBearing interface.
