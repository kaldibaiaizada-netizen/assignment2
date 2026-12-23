# Assignment 2 — Vehicle Management System

## Project Overview
A Java object-oriented programming project modeling a vehicle hierarchy and driver association using abstraction, inheritance, encapsulation, and polymorphism.

## Project Structure
- `src/Vehicle.java`
- `src/Car.java`
- `src/Motorcycle.java`
- `src/Truck.java`
- `src/Driver.java`
- `src/Main.java`
- `docs/screenshots/output.png`
- `.gitignore`
- `README.md`

## Class Hierarchy
- **`Vehicle` (abstract)** — Base class defining shared attributes and abstract/common behavior for all vehicles.
- **`Car`**, **`Motorcycle`**, **`Truck`** — Subclasses extending `Vehicle` with type-specific attributes and overridden methods.
- **`Driver`** — Associated class representing a driver assigned to a vehicle.
- **`Main`** — Entry point instantiating vehicles and drivers, storing vehicles in an array/collection, and demonstrating polymorphic behavior.

## How to Compile & Run
From the project root directory:

javac src/*.java
java -cp src Main

Or open the project in **IntelliJ IDEA** and run `src/Main.java`.

## Screenshots
Program execution output:

![Program Output](docs/screenshots/run-output.png)

## Reflection
In this assignment, I practiced organizing a multi-class Java project into a clean hierarchy with an abstract base class (`Vehicle`)
and specialized subclasses (`Car`, `Motorcycle`, `Truck`), combined with a `Driver` association. Managing the codebase with GitHub branches
(`feature/vehicle`, `feature/docs`) and pull requests also helped keep changes structured and easy to track on `main`.
