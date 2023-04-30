In computer science, a method is a function that is associated with an object or a class in object-oriented programming. A method is similar to a function in procedural programming, but it is defined inside a class and operates on the data members of that class.

A method is called on an object or an instance of a class, and it can access and modify the object's data members. Methods are used to define the behavior of objects and to perform operations on the object's data.

In object-oriented programming, a method is typically declared within the class definition and is accessed using the dot notation, which is used to access the object's data members. The method can take arguments and return a value, just like a function.

Here's an example in C++:

```c++
class Car {
public:
    void startEngine() {
        // code to start the engine
    }

    void stopEngine() {
        // code to stop the engine
    }

    void drive(int speed) {
        // code to drive the car at a given speed
    }
};

int main() {
    Car myCar;
    myCar.startEngine();
    myCar.drive(60);
    myCar.stopEngine();
    return 0;
}
```

In this example, we have a class `Car` with three methods: `startEngine`, `stopEngine`, and `drive`. The `startEngine` method is used to start the car's engine, `stopEngine` method is used to stop the car's engine, and the `drive` method is used to drive the car at a given speed.

We create an object of the `Car` class named `myCar` and call its methods using the dot notation. The `startEngine` method is called to start the car's engine, the `drive` method is called to drive the car at a speed of 60 miles per hour, and the `stopEngine` method is called to stop the car's engine.