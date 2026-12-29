
# 3. Polymorphism – Online Payment System

## Problem Statement

You are building an online shopping application. Customers can pay using different payment methods, such as UPI, Credit Card, and Net Banking.

Although every payment method performs the same basic operation (making a payment), the actual implementation differs.

Design a system where the same method behaves differently depending on the payment method selected.

## Your Task

Implement an Online Payment System demonstrating Polymorphism.

## Requirements

1. Create a base class or interface `Payment`.
2. Define a method `makePayment(amount)`.
3. Create three payment classes:
   - `UPIPayment`
   - `CreditCardPayment`
   - `NetBankingPayment`
4. Override `makePayment()` in each class.
5. Each payment method should display its own payment confirmation.
6. Create a common function that accepts different payment objects and processes payments without checking their concrete class.

## Expected Behaviour

```text
Select Payment Method:

1. UPI
2. Credit Card
3. Net Banking

Enter Amount: 2500

Processing UPI Payment...
UPI ID: rahul@upi
Payment of Rs. 2500 Successful!

----------------------------

Processing Credit Card Payment...
Card Ending: 4567
Payment of Rs. 2500 Successful!

----------------------------

Processing Net Banking Payment...
Bank: SBI
Payment of Rs. 2500 Successful!
```

## Bonus Challenges

- Add transaction charges for each payment method.
- Implement a refund method with different behaviour for each payment type.
- Add a new payment method without modifying the existing payment-processing function.
- Handle failed transactions.
