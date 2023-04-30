In computer science, overloading is a feature of programming languages that allows the use of the same function or operator with different argument types or numbers of arguments. This means that multiple functions or operators can have the same name, but behave differently based on the types or number of their arguments.

Function overloading occurs when multiple functions with the same name are defined in a class or namespace, but they differ in their number or types of parameters. Operator overloading is a specific type of function overloading that involves overloading operators such as +, -, *, and /, to work with custom types.

Here's an example of function overloading in C++:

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
    cout << add(2, 3) << endl;         // calls the first add function
    cout << add(2.5, 3.5) << endl;     // calls the second add function
    return 0;
}
```

In this example, we define two functions with the same name `add`, but one takes two integers as parameters and returns an integer, while the other takes two doubles as parameters and returns a double. When we call the `add` function with integers as arguments, the first function is called, and when we call it with doubles as arguments, the second function is called.

Overloading allows for more flexibility and reusability in code, as it enables us to define functions that behave similarly, but can operate on different types of data.