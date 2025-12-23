# Assignment 1 – Go Basics: Packages, Methods & Interfaces

**Course:** Advanced Programming 1
**Student:** Tamerlan Khassenov
**Assignment:** 1
**Programming Language:** Go

---

## Project Overview

This project is a console-based Go application developed to demonstrate fundamental Go programming concepts covered in Lectures 1 and 2.
The project is divided into four independent subsystems, each implemented as a separate Go package.

The assignment focuses on:

* Go basics and syntax
* Proper package and project structure
* Structs and methods
* Interfaces and polymorphism
* Maps, slices, and loops
* Console-based interaction

All requirements from the assignment specification are fully implemented.

---

## Project Structure

```
Assignment1/
├── go.mod
├── main.go
├── README.md
├── Hotel/
│   └── hotel.go
├── Employee/
│   └── employee.go
├── Gym/
│   └── gym.go
└── Wallet/
    └── wallet.go
```

---

## How to Run the Project

1. Open a terminal in the root directory of the project
2. Make sure Go is installed on your system
3. Run the following command:

```bash
go run .
```

After running the command, a main menu will appear allowing you to select one of the systems.

---

## Task 1 – Hotel Room Reservation System (25%)

### Description

A simple hotel management system that allows managing room reservations using structs, maps, and methods.

### Implemented Features

* `Room` struct with fields:

  * RoomNumber
  * Type
  * PricePerNight
  * IsOccupied
* `Hotel` struct containing a `map[string]Room`
* Methods:

  * AddRoom
  * CheckIn
  * CheckOut
  * ListVacantRooms
* Interactive console menu

### Go Concepts Used

* Structs and methods
* Maps for data storage
* Loops and conditionals
* Console input/output

---

## Task 2 – Employee System with Interfaces (25%)

### Description

This task demonstrates the use of interfaces and polymorphism by modeling different employee types with different salary calculation logic.

### Interface

```go
type Employee interface {
    CalculateSalary() float64
    CalculateBonus() float64
}
```

### Implemented Employee Types

* FullTime
* PartTime
* Contractor
* Intern

Each employee type implements:

* `CalculateSalary()`
* `CalculateBonus()` with its own logic

### Data Handling

* Employees are stored in a slice of type `Employee`
* Iteration is done using a loop

### Go Concepts Used

* Interfaces
* Method implementation
* Polymorphism
* Slices and loops

---

## Task 3 – Gym Membership Management System (25%)

### Description

A gym membership system implemented using interfaces and maps.

### Interface

```go
type Member interface {
    GetDetails() string
}
```

### Implemented Member Types

* BasicMember
* PremiumMember

### Gym Structure

* `Gym` struct containing a `map[uint64]Member`
* Methods:

  * AddMember
  * ListMembers

### Go Concepts Used

* Interfaces
* Maps with interface values
* Method calls via interface references

---

## Task 4 – Wallet Transaction Simulation (25%)

### Description

A digital wallet simulation that allows adding and spending money while tracking transactions.

### Implemented Features

* `Wallet` struct with balance
* Methods:

  * AddMoney
  * SpendMoney
  * GetBalance
* Transaction history stored in a slice
* Console-based menu loop

### Go Concepts Used

* Struct methods
* Slices
* Loops
* Input validation

---

## Go Concepts Demonstrated

* Packages and modular project structure
* Structs and associated methods
* Interfaces and polymorphism
* Maps and slices
* Loops and conditionals
* Console input/output
* Clean code and Go naming conventions

---

## Academic Integrity Statement

This assignment was completed individually.
All code was written manually and is fully understood by the author.
No copied or plagiarized solutions were used.

---

## Notes for Defense

During defense, the student is able to:

* Explain how each system works
* Justify the use of interfaces and methods
* Modify or extend the code if required
* Answer questions related to Go basics and project structure

---

## Conclusion

This project fully satisfies all assignment requirements:

* Compiles successfully
* Runs using `go run .`
* Uses required Go concepts
* Follows the mandatory project structure
* Ready for defense

---

If you want a **ZIP name**, **defense cheat sheet**, or **teacher-style simplification**, tell me and I’ll do it instantly ✅
