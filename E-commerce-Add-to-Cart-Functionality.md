**Overview:**

The add-to-cart button is a feature of ecommerce stores that allows customers to choose items to purchase without actually completing the payment. For online stores, it lives on individual product pages, functioning as the digital equivalent of a shopping cart in a brick and mortar store. As opposed to a buy button or a buy now button, the add-to-cart button allows customers to save items to their cart so they can continue shopping, then complete the checkout process later on in the process, resulting in a more seamless customer experience. It also allows shoppers to purchase multiple items at one time.

**Test Strategy:**

QA Entry Criteria:
- QA will be sharing a Code Drop Template with dev to share details of the feature/web lab etc link.
- Unit test report should be shared by DEV with greater than 90% pass percentage.
- Sign-off on test cases by stake holders.

QA Exit Criteria:
- Functional Blockers are resolved and regressed.
- All defects opened should be fixed and closed.
- No bugs should remain marked QA BLOCKER or LAUNCH BLOCKER.
- All E2E test cases are executed by QA team and signed off.
- All stake holders signed off the E2E test scenarios.

**Test Cases – Functional Testing:**

1.	Verify the add to cart button is enabled or not.


2.	Verify that user can add the products to cart.

3.	Verify that user can remove the products from cart.

4.	Verify if the product quantity can be increased.

5.	Verify if the product quantity can be decreased.

6.	Verify if the same product with variations (colors or size) can be added to cart.

7.	Verify if the products from different categories can be added to cart.

8.	Verify if the items in the cart are displayed with correct names.

9.	Verify if the items in the cart are displayed with images.

10.	Verify if the items in the cart are displayed with correct prices.

11.	Verify if the items in the cart are clickable, and the links lead to corresponding product pages.

12.	Verify if the order price updates when a user adds an item to the cart.

13.	Verify if the order price updates when a user removes an item from the cart.

14.	Verify if user can save items for later purchase. 

15.	Verify the cart page by adding the discounts coupons.

16.	Verify the cart page by removing the discounts coupons.

17.	Verify by adding the multiple products and check the calculations total and subtotal are being displayed correctly.

18.	Verify if price alterations like vouchers, discounts, special offers, etc. are automatically updates into the total price.

19.	Verify the check box of gift wrapping the product is clickable or not for applicable items.

20.	Verify by refreshing the cart page.

21.	Verify by clicking on the checkout button whether it takes to order/payment page.

22.	Verify if user closes a tab with a shopping cart, the items should remain in the cart.

23.	Verify if an item is out of stock and user cannot add it to the cart.

24.	Verify the cart for the out of stock scenarios by increasing products until it reaches out of stock.

25.	Verify if user removes all items from the cart, nothing is displayed and the total price equated to zero. 

26.	Verify if the user closes the payment portal or on unsuccessful payment the user has to be redirected to cart and the selected items should remain in the cart.

27.	Verify if the cart is empty after the order is placed/purchased.



