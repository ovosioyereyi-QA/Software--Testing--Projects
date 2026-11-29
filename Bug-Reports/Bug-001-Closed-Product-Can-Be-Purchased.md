# Bug Report

## Bug ID
BUG-001

## Title
Closed Products Can Be Added to Cart and Successfully Purchased.
## Module
Product Management / Shopping Cart / Checkout.

## Severity
High

## Priority
High

## Environment
- Application: E-commerce Web Application
- Testing Environments: Development and Staging
- Browser: Google Chrome
- Operating System: Windows 11
- Application Version: Not available

## Preconditions
- Clarify that a closed product exists and a customer account is available.
- Customer is logged in or able to shop.

## Steps to Reproduce
1. Open the application.
2. Navigate to a product marked as **Closed**.
3. Click **Add to Cart**.
4. Proceed to Checkout.
5. Complete the payment process.

## Expected Result
The system should prevent customers from adding closed products to the cart or completing checkout. An appropriate message should inform the user that the product is unavailable.

## Actual Result
Customers can add closed products to the cart, proceed through checkout, and successfully complete payment.

## Impact
Customers may successfully pay for products that are marked as closed and unavailable. This could lead to customer dissatisfaction, refund requests, payment disputes, and loss of trust in the platform.
## Status
Open

## Reported By
Ovosi Oyereyi
