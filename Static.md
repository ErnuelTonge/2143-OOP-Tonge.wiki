In computer science, `static` is a keyword used in programming languages to define a variable, function, or method that belongs to the class itself rather than an instance of the class. This means that the variable, function, or method can be accessed without creating an object of the class.

In C++, a static variable declared in a class is shared by all objects of that class, rather than having separate copies for each object. A static member function is one that operates on static data members and does not have access to non-static data members.

Here is an example of a static variable and a static member function in C++:

```
class MyClass {
public:
  static int staticVar;
  static void staticFunc() {
    cout << "Static function called" << endl;
  }
};

int MyClass::staticVar = 0;

int main() {
  MyClass obj1, obj2;
  
  obj1.staticVar = 5;
  obj2.staticVar = 10;
  
  cout << obj1.staticVar << endl;  // Outputs 10
  cout << obj2.staticVar << endl;  // Outputs 10
  
  MyClass::staticFunc();  // Outputs "Static function called"
  
  return 0;
}
```

In this example, `staticVar` is a static variable that belongs to the `MyClass` class. It is initialized to 0 outside of the class definition. The `staticFunc` method is a static member function that can be called without creating an object of the class. When the `staticVar` variable is accessed through the `obj1` and `obj2` objects, the value is shared among all instances of the class. Finally, the `staticFunc` method is called using the class name `MyClass::` rather than an object name.