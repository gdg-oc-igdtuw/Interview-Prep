
# 2. Inheritance – Employee Management System

## Problem Statement

A company has different types of employees, such as Developers, Managers, and Interns. All employees share common information, but each category has its own responsibilities and salary structure.

Instead of writing the same code repeatedly, the company wants to create a reusable Employee Management System using Inheritance.

## Your Task

Create a parent class `Employee` and derive specialized employee classes from it.

## Requirements

1. Create a base class `Employee` with:
   - Employee ID
   - Name
   - Basic Salary

2. Implement common methods:
   - `displayDetails()`
   - `calculateSalary()`

3. Create the following child classes:
   - `Developer`
   - `Manager`
   - `Intern`

4. Each child class should have additional attributes:
   - Developer: Programming Language
   - Manager: Team Size
   - Intern: Duration of Internship

5. Implement salary calculation for each employee type:
   - Developer: Basic Salary + 20% bonus.
   - Manager: Basic Salary + 30% bonus.
   - Intern: Fixed stipend of Rs. 15,000.

## Expected Behaviour

```text
----- Developer Details -----
Name: Rahul
Employee ID: 101
Programming Language: Java
Final Salary: 60000

----- Manager Details -----
Name: Priya
Employee ID: 102
Team Size: 8
Final Salary: 130000

----- Intern Details -----
Name: Aman
Employee ID: 103
Internship Duration: 3 months
Final Salary: 15000
```

Assume Rahul's basic salary is Rs. 50,000 and Priya's basic salary is Rs. 1,00,000.

## Bonus Challenges

- Add a `TeamLead` class that inherits from `Developer`.
- Add a method to calculate annual salary.
- Introduce different employee roles using multilevel inheritance.
