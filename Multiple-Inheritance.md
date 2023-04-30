In computer science, multiple inheritance is a feature of object-oriented programming languages that allows a class to inherit from more than one base class. With multiple inheritance, a class can have access to the features and behavior of multiple parent classes.

Multiple inheritance is useful when a class needs to inherit features from multiple sources, such as when a class needs to inherit both the characteristics of a mammal and the characteristics of a carnivore. Multiple inheritance allows a class to be more flexible and efficient by reusing existing code from different sources.

However, multiple inheritance can also create some complexities and potential conflicts in the design of a program. For example, if two parent classes have a method with the same name, the derived class may have ambiguity about which method to call. This issue can be resolved through various techniques, such as renaming the method or using virtual inheritance.

Here's an example in C++:

```c++
class Mammal {
public:
    void eat() {
        cout << "Eating like a mammal" << endl;
    }
};

class Carnivore {
public:
    void eat() {
        cout << "Eating like a carnivore" << endl;
    }
};

class Lion : public Mammal, public Carnivore {
public:
    void eat() {
        Mammal::eat(); // call Mammal's eat() method
        Carnivore::eat(); // call Carnivore's eat() method
    }
};

int main() {
    Lion lion;
    lion.eat(); // call Lion's eat() method, which calls Mammal and Carnivore's eat() methods
    return 0;
}
```

In this example, we have two base classes `Mammal` and `Carnivore`, and a derived class `Lion` that inherits from both base classes using multiple inheritance. The `Lion` class has its own implementation of the `eat` method, which calls the `eat` methods of both the `Mammal` and `Carnivore` classes using scope resolution operator `::`. This allows the `Lion` class to exhibit both mammalian and carnivorous eating behavior.