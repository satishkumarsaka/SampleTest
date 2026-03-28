# SauceDemo_POM_Framework
This framework tests valid login, add-to-cart, checkout and invalid login functionality on SauceDemo website.

## Structure
This framework is built using Page Object Model that separates page interactions from test logic into two folders, pages and tests.

## Pages
The pages folder contains six pages files, login_page, inventory_page, cart_page, info_page, overview_page and complete_page. Each page file holds locators and actions for that page.

## Tests
The tests folder contains actual test cases as well as conftest file that handles browser setup and teardown.

**test_checkout**:
This test verifies the complete checkout flow by logging in, adding a product to cart, filling in user details and placing the order.

**test_negative**:
This test enters the invalid credentials and verifies that the error message text matches the expected string.

## How to Run
python3 -m pytest tests/ -v

