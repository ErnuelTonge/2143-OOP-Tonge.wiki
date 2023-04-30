In computer science, encapsulation is the concept of hiding the internal details of an object from the outside world and exposing a public interface through which other objects can interact with it. Encapsulation is a key principle of object-oriented programming and is often achieved through the use of access modifiers such as public, private, and protected.

The public interface of an object consists of its methods and properties that are intended to be used by other objects. These methods and properties can be accessed from outside the object, but the internal details of how they work are hidden from view.

Encapsulation provides several benefits, including:

- Increased security: By hiding the internal details of an object, we can prevent unauthorized access and manipulation of its data.

- Improved maintainability: Encapsulation allows us to make changes to the internal implementation of an object without affecting the way other objects interact with it.

- Reduced complexity: By exposing only a public interface, we can simplify the way other objects interact with an object and reduce the complexity of the system as a whole.

Here's an example of encapsulation in Java:

```
public class BankAccount {
    private double balance;

    public BankAccount(double initialBalance) {
        balance = initialBalance;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) {
            throw new IllegalArgumentException("Insufficient funds");
        }
        balance -= amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

In this example, we have a `BankAccount` class that encapsulates a bank account with a balance. The `balance` variable is declared as private, which means that it can only be accessed from within the class itself.

The class provides a public interface through the `deposit`, `withdraw`, and `getBalance` methods. These methods allow other objects to interact with the `BankAccount` object by depositing and withdrawing funds and retrieving the current balance.

By encapsulating the `balance` variable and providing a public interface, we can ensure that the internal details of the `BankAccount` object are hidden from the outside world while still allowing other objects to interact with it in a controlled and secure way.