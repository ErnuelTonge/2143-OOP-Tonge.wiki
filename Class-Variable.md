In computer science, a class variable (also known as a static variable) is a variable that is shared by all instances of a class. In other words, a class variable is a property of the class itself, rather than a property of individual objects created from the class.

Class variables are useful for storing data that is shared by all instances of a class. For example, if we have a class that represents a bank account, we might use a class variable to keep track of the interest rate for all accounts.

Here's an example of how a class variable can be defined in Python:

```
class BankAccount:
    interest_rate = 0.05

    def __init__(self, balance):
        self.balance = balance

    def add_interest(self):
        self.balance += self.balance * BankAccount.interest_rate
```

In this example, we define a class called `BankAccount` that has a class variable called `interest_rate`. We also define an `__init__` method that initializes the `balance` attribute of a new object, and a `add_interest` method that adds interest to the account balance.

The `add_interest` method uses the `BankAccount.interest_rate` class variable to calculate the interest to be added.

We can create new `BankAccount` objects using the class, and access the `interest_rate` class variable using dot notation:

```
acct1 = BankAccount(1000)
acct2 = BankAccount(5000)

print(acct1.balance)           # Output: 1000
print(acct2.balance)           # Output: 5000

print(BankAccount.interest_rate) # Output: 0.05

acct1.add_interest()
print(acct1.balance)           # Output: 1050.0
```

In this example, both `acct1` and `acct2` share the same `interest_rate` class variable, which is set to `0.05`. When we call the `add_interest` method on `acct1`, it uses the `BankAccount.interest_rate` class variable to calculate the interest to be added.

This is just a simple example, but it demonstrates how a class variable can be defined and used to store data that is shared by all instances of a class.