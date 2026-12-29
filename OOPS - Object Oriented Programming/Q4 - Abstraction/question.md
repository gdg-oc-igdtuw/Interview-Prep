
# 4. Abstraction – Vehicle Rental System

## Problem Statement

You are developing a Vehicle Rental Application. Customers can rent different types of vehicles, such as Cars and Bikes.

Every vehicle must provide certain functionalities, such as calculating rental cost and displaying vehicle details. However, the way these functionalities work differs for each vehicle.

The application should expose only the necessary operations while hiding their internal implementation.

## Your Task

Design a Vehicle Rental System using Abstraction.

## Requirements

1. Create an abstract class `Vehicle`.
2. Define common attributes:
   - Vehicle ID
   - Brand
   - Rental Price Per Day

3. Define abstract methods:
   - `calculateRentalCost(days)`
   - `displayDetails()`

4. Create the following subclasses:
   - `Car`
   - `Bike`

5. Implement the abstract methods differently for each subclass:
   - Car: Rental Cost = Price Per Day × Number of Days + Rs. 500 service charge.
   - Bike: Rental Cost = Price Per Day × Number of Days + Rs. 100 service charge.

6. Ensure that objects of the abstract `Vehicle` class cannot be created directly.

## Expected Behaviour

```text
----- Car Details -----
Vehicle ID: C101
Brand: Hyundai
Price Per Day: Rs. 2000

Rental Duration: 3 days
Total Rental Cost: Rs. 6500

----------------------------

----- Bike Details -----
Vehicle ID: B101
Brand: Royal Enfield
Price Per Day: Rs. 800

Rental Duration: 2 days
Total Rental Cost: Rs. 1700
```

## Bonus Challenges

- Add a `Truck` class with its own rental calculation.
- Introduce a common method to calculate discounts.
- Add an abstract method `startEngine()` implemented differently by each vehicle.
- Add validation for rental duration.
