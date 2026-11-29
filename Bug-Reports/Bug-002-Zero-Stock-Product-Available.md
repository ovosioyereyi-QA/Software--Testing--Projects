# Bug Report

## Bug ID
BUG-002

## Title
Products With Zero Stock Are Still Displayed as Available for Purchase.

## Module
Product Management / Product Listing / Shopping Cart

## Severity
High

## Priority
High

## Environment
- Application: Web Application
- Testing Environments: Development and Staging
- Browser: Google Chrome
- Operating System: Windows 11
- Application Version: Not available

## Preconditions
- A product exists in the application.
- The product's stock quantity is set to 0.
- The customer can access the product listing page.

## Steps to Reproduce
1. Open the application.
2. Navigate to the product listing page.
3. Locate a product with a stock quantity of 0.
4. Click on the product or view its details.
5. Check whether the product is displayed as available.
6. Attempt to add the product to the cart.

## Expected Result
Products with zero stock should be clearly marked as Out of Stock. Customers should not be able to add them to the cart or proceed with purchasing them.

## Actual Result
Products with zero stock remain displayed as available for purchase, allowing customers to attempt to purchase unavailable products.

## Impact
Customers may attempt to purchase unavailable products, leading to failed orders and a poor user experience.
Customers may attempt to purchase products that are unavailable, resulting in failed orders, customer dissatisfaction, and potential loss of trust in the platform.

## Status
Open

## Reported By
Ovosi Oyereyi
