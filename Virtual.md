In computer science, `virtual` is a keyword used in object-oriented programming languages, such as C++, to enable dynamic polymorphism. When a function is declared as virtual, it means that the function can be overridden in derived classes.

When an object calls a virtual function, the function that is called is determined at runtime, based on the actual type of the object. This allows for different behavior in derived classes, while still using the same function name and interface as the base class.

Here's an example in C++:

```
class Shape {
public:
    virtual void draw() {
        cout << "Drawing a shape." << endl;
    }
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a circle." << endl;
    }
};

int main() {
    Shape* shapePtr = new Circle;
    shapePtr->draw(); // Output: "Drawing a circle."
    delete shapePtr;
    return 0;
}
```

In this example, the `Shape` class has a virtual `draw()` function, which is then overridden in the `Circle` class. In the `main()` function, a `Circle` object is created and assigned to a `Shape` pointer. When `draw()` is called on the `shapePtr`, the `Circle` class implementation of the function is executed, resulting in the output "Drawing a circle." If the `draw()` function was not virtual, the `Shape` class implementation would have been called instead, resulting in the output "Drawing a shape."

![image](https://user-images.githubusercontent.com/123034903/235359331-048b5a13-fcd1-4a05-89fd-ce9c0f346409.png)
