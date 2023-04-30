In computer science, a constructor is a special method that is used to initialize an object of a class. It is called when an object is created and is responsible for setting the initial values of the object's data members and performing any other necessary setup operations.

In most object-oriented programming languages, a constructor is defined with the same name as the class and is usually declared as public. It can take parameters to allow for customization of the initialization process.

Here's an example of a constructor in Python:

```
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

person1 = Person("Alice", 25)
```

In this example, we have a `Person` class that has a constructor defined with the `__init__` method. The constructor takes two parameters, `name` and `age`, and assigns them to the object's `name` and `age` attributes.

When we create a new `Person` object and pass in the values "Alice" and 25, the constructor is called automatically and initializes the object's `name` and `age` attributes with those values.

Here's an example of a constructor in C++:

```
#include <iostream>
using namespace std;

class Person {
public:
    Person(string name, int age) {
        this->name = name;
        this->age = age;
    }

    void print() {
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
    }

private:
    string name;
    int age;
};

int main() {
    Person person1("Alice", 25);
    person1.print();

    return 0;
}
```

In this example, we have a `Person` class that has a constructor defined with the same name as the class. The constructor takes two parameters, `name` and `age`, and assigns them to the object's `name` and `age` data members using the `this` pointer.

When we create a new `Person` object and pass in the values "Alice" and 25, the constructor is called automatically and initializes the object's `name` and `age` data members with those values. We then call the `print` method to output the values to the console.

Constructors are a fundamental concept in object-oriented programming and are used extensively to initialize objects with default or custom values.