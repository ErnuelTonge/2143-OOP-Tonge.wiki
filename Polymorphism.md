In computer science, polymorphism is a feature of programming languages that allows objects of different types to be treated as if they are the same type, based on their behavior or attributes. Polymorphism allows for flexibility and reusability in code, as it enables the use of generic code that can work with different data types and objects, without needing to know their specific type.

There are two main types of polymorphism: compile-time polymorphism (also known as static polymorphism) and runtime polymorphism (also known as dynamic polymorphism).

## Compile-time polymorphism
Compile-time polymorphism is achieved through function overloading or operator overloading, where the compiler determines the appropriate function or operator to use based on the types and number of arguments passed.

## Runtime polymorphism
Runtime polymorphism is achieved through inheritance and virtual functions. In this case, objects of different derived classes are treated as objects of their common base class, and virtual functions are used to determine which version of the function to call based on the actual object type.

### Here's an example of runtime polymorphism using inheritance and virtual functions in C++:

```c++
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Bark" << endl;
    }
};

class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Meow" << endl;
    }
};

int main() {
    Animal* animal1 = new Dog;
    Animal* animal2 = new Cat;

    animal1->makeSound();   // calls Dog's makeSound() function
    animal2->makeSound();   // calls Cat's makeSound() function

    delete animal1;
    delete animal2;
    return 0;
}
```

In this example, we have a base class `Animal` with a virtual function `makeSound()`. We then define two derived classes `Dog` and `Cat` that override the `makeSound()` function to produce different sounds. In the `main()` function, we create two pointers of type `Animal` that point to objects of `Dog` and `Cat`. When we call the `makeSound()` function through the pointers, the appropriate version of the function is called based on the actual object type. This is an example of runtime polymorphism, where objects of different types (derived classes) are treated as objects of their common base class.

### Here's an example of function overloading in C++:

```c++
#include <iostream>
using namespace std;

int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int main() {
    int x = add(2, 3);
    double y = add(2.5, 3.7);

    cout << "x = " << x << endl;
    cout << "y = " << y << endl;

    return 0;
}
```

In this example, we have two functions named `add()` that have the same name but different parameters. One takes two integers and returns an integer, while the other takes two doubles and returns a double. When we call `add()` with different parameter types, the compiler determines which version of the function to call based on the types of the arguments passed. This is an example of compile-time polymorphism, as the appropriate function is selected by the compiler at compile time.