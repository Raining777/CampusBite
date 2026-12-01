# CampusBite Tester Guide

Use this guide to open the assigned test site, complete the campus ordering workflow, and report your results. Start with the student, vendor, and administrator checks in order. Run additional cases according to the scope assigned by your Test Leader.

## 1. Open the test site

1. Open the HTTPS test URL your developer shared with the group. For your own local installation, use the address in the [setup instructions](../README.md#run-with-docker-compose).
2. On **Enter the test site**, enter the **Test access password** from the private handover and select **Continue to CampusBite**. If this browser already has test-site access, or you are using a private local installation, **Menu** may open directly.
3. On the CampusBite page, select **Sign in**. Enter the username and password for your CampusBite role, then select **Sign in** again. Student testers can select **Create account** to make their own account.
4. Confirm that you reached the expected page. Students start on **Menu**, vendors on **Orders**, and administrators on **Students**. Use **Sign out** to change roles, or use separate browser profiles when testing multiple roles in parallel.

If the access page rejects your password, check the test-site password with the developer. If the page is unreachable, confirm the current URL and testing window. Record the time and browser error and mark affected cases **Blocked** while the access issue is investigated.

### Demo accounts

The accounts below use the initial password `CampusDemo!2026` on a newly seeded test database. If the developer assigned a different password or account, use the one in the private handover.

| Role | CampusBite username | Starting data or responsibility |
| --- | --- | --- |
| Student | `student1` | Owns North Hall pickup order `CB-00001` |
| Student | `student2` | Owns Commons delivery order `CB-00002` |
| Vendor | `northhall` | Manages North Hall Kitchen |
| Vendor | `commons` | Manages The Commons Cafe |
| Administrator | `campusadmin` | Manages students, kitchens, and vendor accounts |

Use fictional data. Give accounts, kitchens, categories, and items a unique run suffix, such as `qa_amy_01`. Use a fresh student account for order creation and the seeded accounts for ownership checks. Coordinate changes to shared data with the Test Leader.

## 2. Student workflow

### F01 · Register, sign in, and sign out

1. Select **Create account**. Enter a unique username such as `qa_amy_01` and a test email such as `qa_amy_01@example.test`. The username must be 3–30 characters. Start with a letter or number and use letters, numbers, periods, underscores, or hyphens.
2. Enter a password of at least eight characters with a digit and a special character. Enter the same value in **Confirm password**, then select **Create account**.
3. Sign in with your new username or email. Open **My orders**, select **Sign out**, then try to reopen that page.

Registration should succeed and login should open **Menu**. Opening **My orders** after signing out should take you to sign-in. Also try a duplicate username, a duplicate email, an invalid email, a weak password, a mismatched confirmation, and an incorrect sign-in password. Each attempt should be rejected with feedback.

### F02 · Browse and filter the menu

1. Open **Menu**. Enter `tofu` in **Search dishes**, select **North Hall Kitchen**, and select **Search**. Then apply the **Bowls** category.
2. Compare the result count with the displayed cards. Search for a term such as `qa-no-match-001`, then select **Clear filters**.

The combined filters should show matching items and the correct count. A search with no matches should show **No dishes found**. Clearing the filters should restore the available menu.

### F03 · Manage the shopping cart

1. Add one **Korean Chicken Bowl** and one **Pan-fried Gyoza** from North Hall Kitchen. Open **Cart** and use **+** next to the chicken bowl. You can also edit the quantity field and leave it to save the change.
2. Check the item quantities and subtotal. At the original demo prices, two bowls and one order of gyoza cost `RM 37.70`. Use **Remove** on one item, sign out, and sign in again to check persistence.
3. With a North Hall item still in your cart, add a **Chicken Caesar Wrap** from The Commons Cafe. Choose **Keep my cart**. Repeat the switch and choose **Clear cart and add item**.

The cart should save changes, update the displayed subtotal, and remain associated with the same student account. Cancelling the switch should preserve the first kitchen's items. Confirming it should start a cart containing the item from the second kitchen.

### F04 · Place pickup and delivery orders

1. Add a North Hall item, accepting the kitchen switch if prompted. Open **Cart**, select **Continue to checkout**, choose **Self-pickup**, and select **Place order**. Record the order number and pickup location.
2. Add an item from The Commons Cafe and return to checkout. Select **Campus delivery**, try submitting with the location blank, then enter `Library, Level 1 entrance` and select **Place order**. Record the second order number.
3. Refresh the confirmation page and check **My orders**. Send each order number to the vendor tester for the corresponding kitchen.

Each successful submission should create one order in **Pending** status. Pickup should display the kitchen's pickup point. Delivery should require a location and display the supplied meeting point. Refreshing the order page should leave the order count unchanged.

### F05 · Track orders and confirm ownership

1. In **My orders**, open one of your new orders. Verify the quantities, prices, total, and fulfilment details. After each vendor update, select **Refresh status** and inspect **Order history**.
2. In separate browser profiles, sign in as `student1` and `student2`. Compare **My orders**. Open the second demo student's order-detail URL while signed in as the first student.

Updates should appear after refresh with a corresponding history entry. Each account should have access to its own orders. The other student's order-detail page should return a page-not-found message.

## 3. Vendor workflow

### F06 · Create, edit, publish, and remove menu items

1. Sign in as `northhall` or `commons`. Open **Categories**, select **Add category**, and create a uniquely named test category. Use **Edit** to rename it and select **Save category**.
2. Open **Menu items**, select **Add menu item**, and enter a unique name, description, category, and price. Select **Show this item on the student menu**, then select **Save item**. Ask a student tester to find the item and place an order for it.
3. In **Menu items**, select **Edit**, change the price, and save. Verify the revised menu price with the student. Then select **Hide**, verify the item is unavailable to students, and select **Publish** to verify it reappears.
4. Try removing the category while it contains the test item. Then **Remove** the test item, confirm the dialog, and remove its now-empty category.

The student menu should reflect availability and price changes. The previous order should keep the original price and item details. Attempting to remove a category with an item still assigned should return a message asking you to move or remove the item first.

### F07 · Process orders for the correct kitchen

1. Sign in as `northhall` for the North Hall pickup order, or `commons` for the Commons delivery order. Open **Orders**, filter by **Pending**, and select the order number supplied by the student.
2. Use the **Mark** button in **Order progress** to advance through the statuses below. After each update, ask the student to refresh the order detail and compare the status and history.
3. In a separate profile, sign in as the other vendor and verify that the first kitchen's order is unavailable in its list or order-detail view.

| Fulfilment | Expected status sequence |
| --- | --- |
| Self-pickup | Pending → Preparing → Ready for Pickup → Completed |
| Campus delivery | Pending → Preparing → Out for Delivery → Completed |

The vendor order list should contain only the vendor's kitchen orders, and the action button should offer the next valid step. Completed orders should remain viewable with a final **Completed** status.

## 4. Administrator workflow

### F08-A · Find, disable, and restore a student account

1. Sign in as `campusadmin`. Open **Students** and search by the new student's username or email. The student tester should stay signed in in a separate profile.
2. Select **Disable** for the account created for this run. Ask the student to refresh **My orders** and attempt to sign in again.
3. Find the disabled account and select **Enable**. Ask the student to sign in again and open an order placed before the account was disabled.

The search should find the correct account. Once disabled, the student should lose access to restricted pages and sign-in should be rejected. After re-enabling, the student should be able to sign in and view their order history.

### F08-B · Create and maintain a kitchen and its vendor account

1. Open **Kitchens**, select **Add kitchen**, and fill in **Kitchen name** and **Pickup location**. Leave **Enable ordering and vendor access** selected and choose **Save kitchen**.
2. Open **Vendor accounts**, select **Add vendor account**, and enter a unique username, test email, and password. Assign the account to your test kitchen and select **Save account**.
3. Use **Edit** to update the kitchen's pickup point and the vendor account's email. In a separate profile, sign in with the new vendor account. Check the kitchen name on **Orders**, **Menu items**, and **Categories**. Create and publish a test item, then verify that a student can find it.
4. As administrator, disable the vendor account and check that vendor access stops. Re-enable the account, then disable the kitchen by clearing **Enable ordering and vendor access**. Check the vendor's access and search for the item from a student account. Restore the kitchen when finished.

The vendor should have access to its assigned kitchen. Disabling the vendor should stop that account's access. Disabling the kitchen should hide its listings from the student menu and block its vendor access. Re-enabling should restore access and visibility.

## 5. Record and report results

Mark each case **Pass**, **Fail**, or **Blocked**. Include the build or commit, environment, browser and device, role, input, relevant order number, and evidence. Use a separate row if you run a case more than once in different browsers.

| Test case | Role and data | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| F04 pickup | Student, kitchen and order number | One Pending order with the pickup point | | | |

Send failed cases to the Test Leader in the agreed tracker using this template.

```text
Defect ID and title:
Test case, build, and test environment:
Date, browser, and device:
Tester, role, and test data or order number:
Steps to reproduce:
Expected result:
Actual result:
Impact and suggested priority:
Screenshot or recording:
```

Keep access passwords and other credentials out of screenshots and public issues. After a fix, repeat the original steps on the updated build and link the new evidence to the defect. Restore settings and remove temporary menu data that your test created.

## 6. Automated and performance testing

- **Selenium** testers can automate the browser workflows above with Page Objects and explicit waits. Start with the access page, sign-in, filtering, cart quantity, checkout, and vendor status updates. Supply the access password through your private test configuration. Use unique test data, check visible outcomes, and attach screenshots and execution logs for failures.
- **AI-assisted testers** can use the feature descriptions and expected results to generate candidate tests. Review each case against the assigned test scope and current screens, then run selected cases and document the prompt, adjustments, and evidence.
- **JMeter** testers should use a dedicated environment with an isolated database and a web server that handles concurrent traffic. Coordinate the load profile with the developer. Cover registration and at least one additional feature, such as menu search, and record response times, throughput, and errors. The request details are in the [performance testing notes](SA3_HANDOVER.md#performance-testing-support).
