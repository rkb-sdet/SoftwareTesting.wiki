# 19. Session 19 - Complete Test Cases of Live Project (Part 12)

* [Complete Test Cases](https://drive.google.com/file/d/1O1HeZaG7Ec5hrqMi8h01keFFg-tJCTB_/view)
* [Complete Test Scenario](https://drive.google.com/file/d/1zif0rX2-Lq7bye4tlllbyhYrgBlynXkr/view)

---

## Test Scenario

Here is a table format summary of test cases extracted from the provided document, grouped by their respective test scenarios:

| Test Scenario ID | Test Scenario Description | Priority | Number of Test Cases | Sample Test Case ID | Sample Test Case Title |
| :-- | :-- | :-- | :-- | :-- | :-- |
| TS_001 | Register Functionality | P0 | 27 | TC_RF_001 | Verify Registering an Account by providing only the Mandatory fields |
| TS_002 | Login Functionality | P0 | 23 | TC_LF_001 | Verify logging into the Application using valid credentials |
| TS_003 | Logout Functionality | P0 | 11 | TC_LG_001 | Verify Logging out by selecting Logout option from 'My Account' dropmenu |
| TS_004 | Forgot Password | P2 | 25 | TC_FP_001 | Verify User is able to reset the password |
| TS_005 | Search Functionality | P1 | 22 | TC_SF_001 | Verify searching with an existing Product Name |
| TS_006 | Product Compare | P4 | 24 | TC_PC_001 | Verify adding the product for comparison from Product Display Page |
| TS_007 | Product Display Page | P1 | 37 | TC_PDP_001 | Verify the Thumbnails of the Product displayed in the Product Display Page |
| TS_008 | Add to Cart | P1 | 9 | TC_ATC_001 | Verify adding the product to Cart from 'Product Display' Page |
| TS_009 | Wish List | P4 | 21 | TC_WL_002 | Verify adding a product to 'Wish List' page from the Product displayed in the 'Related Products' section |
| TS_010 | Shopping Cart | P1 | 33 | TC_SC_001 | Verify navigating to 'Shopping Cart' page from the Success message |
| TS_011 | Home Page | P2 | 10 | TC_HP_001 | Verify navigating to Home Page from 'Shopping Cart' page |
| TS_012 | Checkout | P1 | 20 | TC_CO_001 | Verify navigating to Checkout page when there are no products added to the Shopping Cart |
| TS_013 | My Account | P2 | 9 | TC_MA_001 | Verify navigating to 'My Account' page from the 'Order Success' page |
| TS_014 | My Account Information | P3 | 13 | TC_MAI_001 | Verify navigating to 'My Account Information' page from 'My Account' page |
| TS_015 | Change Password | P3 | 13 | TC_CP_001 | Verify navigating to 'Change Password' page from 'My Account' page |
| TS_016 | Address Book | P3 | 21 | TC_AB_001 | Verify navigating to 'Address Book Entries' page from 'My Account' dropmenu |
| TS_017 | Order History | P3 | 12 | TC_OH_001 | Verify navigating to 'Order History' page from 'My Account' page |
| TS_018 | Order Information | P3 | 8 | TC_OI_001 | Verify all the required details of the Order are displayed in the 'Order Information' page |
| TS_019 | Product Returns | P3 | 11 | TC_PR_001 | Verify navigating to 'Product Returns' page |
| TS_020 | Downloads | P3 | 13 | TC_DL_001 | Verify navigating to 'Account Downloads' page from 'My Account' page |
| TS_021 | Reward Points | P3 | 10 | TC_RP_001 | Verify navigating to 'Your Reward Points' page from 'My Account' page |
| TS_022 | Returns Page | P3 | 17 | TC_RS_001 | Verify navigating to 'Product Returns' page from 'My Account' page |
| TS_023 | Transactions | P3 | 11 | TC_TS_001 | Verify navigating to 'Your Transactions' page from 'My Account' page |
| TS_024 | Recurring Payments | P3 | 9 | TC_RCP_001 | Verify navigating to 'Recurring Payments' page from 'My Account' page |
| TS_025 | Affiliate | P4 | 29 | TC_AFL_001 | Verify registering for an affiliate account as a signed-in user by providing only the mandatory details |
| TS_026 | Newsletter | P4 | 13 | TC_NLT_001 | Verify navigating to 'Newsletter Subscription' page from 'My Account' page |
| TS_027 | Contact Us | P4 | 13 | TC_CU_001 | Verify navigating to 'Contact Us' page from Header options |
| TS_028 | Gift Certificate | P4 | 11 | TC_GC_001 | Verify navigating to 'Purchase a Gift Certificate' page |
| TS_029 | Special Offers | P4 | 16 | TC_SPO_001 | Verify navigating to 'Special Offers' page using 'Specials' footer link |
| TS_030 | Header Menu Footer Options | P4 | 22 | TC_HMF_001 | Verify correct Phone number is displayed for the 'Contact Us' Header option |
| TS_031 | Currencies | P2 | 3 | TC_CR_001 | Verify the complete functionality of the Application by selecting 'Euro' currency |

---

## TS_001 - Register Functionality 

| Test Case ID | Title | Priority | Description |
| :-- | :-- | :-- | :-- |
| TC_RF_001 | Register Account with Mandatory Fields | P0 | Verify registering with only mandatory fields, expected successful account creation and confirmation email. |
| TC_RF_002 | Verify 'Thank You' Email Sent after Registration | P0 | Confirm that registration confirmation email is sent with correct details and login link works. |
| TC_RF_003 | Register Account with All Fields | P0 | Verify registration with all fields, expected successful account creation and confirmation. |
| TC_RF_004 | Verify Notification Messages for Missing Mandatory Fields | P0 | Check appropriate warnings for leaving mandatory fields empty during registration. |
| TC_RF_005 | Register Account with Newsletter Opt-In (Yes selected) | P0 | Verify registration with 'Yes' for Newsletter option and correct display on Newsletter page. |
| TC_RF_006 | Register Account with Newsletter Opt-In (No selected) | P0 | Verify registration with 'No' for Newsletter option and correct display on Newsletter page. |
| TC_RF_007 | Verify Various Navigation Ways to Register Page | P0 | Ensure all navigation links to the Register page work correctly. |
| TC_RF_008 | Register Account with Password Mismatch | P0 | Verify error message when Password and Confirm Password do not match. |
| TC_RF_009 | Register Account with Existing Email | P0 | Confirm error message shown when using an already registered email address. |
| TC_RF_010 | Register Account with Invalid Email Format | P0 | Verify validation errors for multiple invalid email formats during registration. |
| TC_RF_011 | Register Account with Invalid Phone Number | P0 | Verify validation errors for invalid phone numbers during registration. |
| TC_RF_012 | Register Account Using Keyboard Only | P0 | Check registration flow using keyboard keys (Tab, Space, Enter) only. |
| TC_RF_013 | Verify Placeholders in Registration Fields | P0 | Ensure each field in the registration form has appropriate placeholder text. |
| TC_RF_014 | Verify Mandatory Fields Marked with Asterisk | P0 | Confirm mandatory fields are visibly marked with a red asterisk. |
| TC_RF_015 | Verify Registered Data Stored in Database | P0 | Ensure account details entered are stored in database after registration. |
| TC_RF_016 | Verify Mandatory Fields Do Not Accept Only Spaces | P0 | Check that entering only spaces in mandatory fields triggers validation errors. |
| TC_RF_017 | Verify Password Complexity Standards Applied | P0 | Validate password meets complexity requirements and errors shown if not. |
| TC_RF_018 | Verify Field Length and Limits per Client Requirements | P0 | Ensure field input limits (char count, sizes) comply with client specs. |
| TC_RF_019 | Verify Leading and Trailing Spaces are Trimmed | P0 | Confirm leading/trailing spaces are removed from registration input fields. |
| TC_RF_020 | Verify Privacy Policy Checkbox is Not Selected by Default | P0 | Ensure privacy policy checkbox is unchecked initially on registration page. |
| TC_RF_021 | Register Without Selecting Privacy Policy Checkbox | P0 | Verify error message when privacy policy is not agreed to during registration. |
| TC_RF_022 | Verify Password Visibility Toggle on Registration Page | P0 | Confirm password fields hide input text using mask characters (e.g., *). |
| TC_RF_023 | Verify Navigation Links on Registration Page | P0 | Ensure links like login, privacy policy, header/footer work properly on registration page. |
| TC_RF_024 | Register With Password Filled but Confirm Password Empty | P0 | Verify error message when Confirm Password field is left empty. |
| TC_RF_025 | Verify Breadcrumb, Page Heading, URL, Title on Registration Page | P0 | Ensure correct UI elements shown on registration page. |
| TC_RF_026 | Verify UI of Register Page | P0 | Confirm registration page UI satisfies UI guidelines. |
| TC_RF_027 | Verify Register Page Works Across Supported Browsers and Devices | P0 | Ensure registration functionality works on all required environments. |

---

## TS_002 - Login Functionality  

| Test Case ID | Test Scenario | Test Case Title | Priority | Steps Summary | Expected Result |
| :-- | :-- | :-- | :-- | :-- | :-- |
| TC_LF_001 | (TS_002) Login Functionality | Verify logging into the Application using valid credentials |  | Open URL > Click My Account > Login > Enter valid email and password > Click Login | User logged in and taken to Account page |
| TC_LF_002 | (TS_002) Login Functionality | Verify logging in with invalid credentials |  | Login with invalid email and password | Warning "No match for E-Mail Address and/or Password" |
| TC_LF_003 | (TS_002) Login Functionality | Verify login with invalid email but valid password |  | Enter invalid email and valid password during login | Warning "No match for E-Mail Address and/or Password" |
| TC_LF_004 | (TS_002) Login Functionality | Verify login with valid email but invalid password |  | Enter valid email and invalid password | Warning "No match for E-Mail Address and/or Password" |
| TC_LF_005 | (TS_002) Login Functionality | Verify login without entering any credentials |  | Click login button without entering email or password | Warning "No match for E-Mail Address and/or Password" |
| TC_LF_006 | (TS_002) Login Functionality | Verify presence of Forgotten Password link |  | Check display and functionality of Forgotten Password link | Link available; navigates to Forgot Password page |
| TC_LF_007 | (TS_002) Login Functionality | Verify login using keyboard keys (Tab, Enter) |  | Use Tab to navigate and Enter to submit login | Login successful |
| TC_LF_008 | (TS_002) Login Functionality | Verify placeholder text of Email and Password fields |  | Check placeholder texts on login form | Placeholders present |
| TC_LF_009 | (TS_002) Login Functionality | Verify navigating back in browser after login |  | Login > Click back browser button | Session maintained; user stays logged in |
| TC_LF_010 | (TS_002) Login Functionality | Verify logout and back navigation behavior |  | Login > Logout > Click back browser button | User remains logged out |
| TC_LF_011 | (TS_002) Login Functionality | Verify login with inactive user credentials |  | Enter inactive user email and password | Login denied |
| TC_LF_012 | (TS_002) Login Functionality | Verify max unsuccessful login attempts |  | Enter invalid email/password 5 times | Warning: account locked for 1 hour |
| TC_LF_013 | (TS_002) Login Functionality | Verify password field hides input |  | Check password input masking | Password characters hidden |
| TC_LF_014 | (TS_002) Login Functionality | Verify copy operation disabled on password field |  | Try to copy password text | Copy disabled; password not copied |
| TC_LF_015 | (TS_002) Login Functionality | Verify password is not visible in page source |  | Inspect element of password field | Password not visible in HTML source |
| TC_LF_016 | (TS_002) Login Functionality | Verify login after changing password |  | Change password > Logout > Login with old and new password | Old password rejected; new password accepted |
| TC_LF_017 | (TS_002) Login Functionality | Verify session maintained after browser close |  | Login > Close Browser > Reopen > Verify session | User remains logged in |
| TC_LF_018 | (TS_002) Login Functionality | Verify session timeout after inactivity |  | Login > Wait 30 minutes idle > Try action | Automatic logout with timeout message |
| TC_LF_019 | (TS_002) Login Functionality | Verify navigation to various pages from login page |  | Use various links/options from login page | Expected navigations occur without issue |
| TC_LF_020 | (TS_002) Login Functionality | Verify multiple ways to reach login page |  | Use My Account dropdown, Right column, and others | Login page displayed as expected |
| TC_LF_021 | (TS_002) Login Functionality | Verify breadcrumbs, page title and URL on login page |  | Check elements on login page | Breadcrumbs and page info correctly displayed |
| TC_LF_022 | (TS_002) Login Functionality | Verify UI of login page |  | Inspect UI | UI adheres to checklist |
| TC_LF_023 | (TS_002) Login Functionality | Verify login functionality on all supported environments |  | Run login tests across browsers/devices | Works correctly |

--- 

## TS_003 - Logout

| Test Case ID | Test Scenario | Test Case Title | Pre-requisites | Test Steps Summary | Expected Result | Priority |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| TC_LG_001 | (TS_003) Logout | Verify logout via 'Logout' from My Account menu | User logged in | Click 'My Account' > Logout | User taken to logout page, 'Login' appears instead of 'Logout', user redirected to Home page |  |
| TC_LG_002 | (TS_003) Logout | Verify logout via Right Column 'Logout' | User logged in on Account page | Click Right Column's 'Logout' | User taken to logout page, 'Login' replaces 'Logout', redirected to Home page |  |
| TC_LG_003 | (TS_003) Logout | Verify session persistence after closing browser without logout | User logged in | Close browser without logout, reopen and visit | User session persists, not logged out |  |
| TC_LG_004 | (TS_003) Logout | Verify logout and browser back button | User logged in | Logout via menu, then press Browser Back | User should not get logged in automatically |  |
| TC_LG_005 | (TS_003) Logout | Verify Logout option absent before login |  | Open site, check 'My Account' drop-down | Logout option not displayed before user login |  |
| TC_LG_006 | (TS_003) Logout | Verify Logout option absent before login on Right Column |  | Open site, check Right Column | Logout option not displayed before user login |  |
| TC_LG_007 | (TS_003) Logout | Verify logout from one device logs out all sessions | Logged in same user on two devices | Logout on first device, try using second device | Logging out on one device logs out all active sessions |  |
| TC_LG_008 | (TS_003) Logout | Verify login immediately after logout | User logged in | Logout, then login again | User can log in immediately after logout |  |
| TC_LG_009 | (TS_003) Logout | Verify Logout page heading, URL | User logged in | Logout | Logout page has correct heading, URL, and breadcrumb |  |
| TC_LG_010 | (TS_003) Logout | Verify Logout UI | User logged in | Logout | Logout UI conforms to checklist on menu and logout page |  |
| TC_LG_011 | (TS_003) Logout | Verify logout functionality on all environments | User logged in | Logout | Logout works correctly across supported environments |  |

---

## TS_004 - Forgot Password Functionality

| Test Case ID | Title | Description | Expected Result | Priority |
| :-- | :-- | :-- | :-- | :-- |
| TC_FP_001 | Verify User is able to reset password | Test the reset password process for existing users | User should be able to reset password and login with new password | P0 |
| TC_FP_002 | Verify email sent with resetting details | Verify the email content and sending after reset password request | Email with reset instructions sent with correct subject/body/from address | P0 |
| TC_FP_003 | Verify login with old password after reset | Ensure old password is invalid after password reset | User unable to login with old password | P1 |
| TC_FP_004 | Verify login with old password if reset not completed | User tries login with old password while reset is pending | User able to login using old password | P1 |
| TC_FP_005 | Reset password for non-registered email | Attempt reset for email not registered | Success message displayed (even if no account exists) | P2 |
| TC_FP_006 | Number of times reset link usable | Verify reset link can be used only once | Reset link usable only once | P1 |
| TC_FP_007 | Mismatched new password and confirmation | Provide different passwords in reset password and confirm fields | Warning message: "Password and password confirmation do not match" | P1 |
| TC_FP_008 | Placeholder text verification | Check placeholders in reset password fields | Placeholders are correctly shown | P2 |
| TC_FP_009 | Submit reset form without new password | Submit reset password form with empty password | Warning: "Password must be between 4 and 20 characters" | P1 |
| TC_FP_010 | Back button navigation | Verify back button navigates user back to previous page | User navigates back to login page | P2 |
| TC_FP_011 | Right column options visibility | Check presence of right column options on reset password page | Right column options are displayed | P2 |
| TC_FP_012 | Breadcrumb check | Verify breadcrumb works properly on reset password page | Breadcrumb is correctly displayed and functional | P2 |
| TC_FP_013 | Confirm page title, URL, and heading | Verify title, URL, and heading of reset password page | Correct title, URL, and heading displayed | P2 |
| TC_FP_014 | UI check | Verify UI design and adherence to checklist in reset password page | UI adheres to the checklist | P2 |
| TC_FP_015 | Submit reset request without entering email | Submit with no email entered | Warning: "E-Mail must be between 4 and 20 characters" | P1 |
| TC_FP_016 | Placeholder of email field | Verify placeholder in email field | Email field placeholder properly displayed | P2 |
| TC_FP_017 | Email field mandatory check | Verify email field is marked mandatory | 'Email' shown as mandatory | P1 |
| TC_FP_018 | Invalid email formats check | Provide invalid email formats | Warning for invalid email format | P1 |

---

## TS_005 - Working of Search Functionality



| Test Case ID | Description | Pre-requisites | Test Steps | Test Data | Expected Result |
| :-- | :-- | :-- | :-- | :-- | :-- |
| TC_SF_001 | Verify searching with a valid product name | None | Enter an existing product name in search box, click search button | Product Name: iMac | Product(s) matching the search keyword are displayed |
| TC_SF_002 | Verify searching with a non-existing product | None | Enter a non-existing product name in search box, click search | Product Name: Fitbit | Message 'There is no product that matches the search criteria' is displayed |
| TC_SF_003 | Verify searching without any keyword | None | Click search button without entering any keyword | None | Message 'There is no product that matches the search criteria' is displayed |
| TC_SF_004 | Verify search after login | User logged in | Enter an existing product name, click search | Product Name: iMac | Product(s) matching the search keyword are displayed |
| TC_SF_005 | Verify search with multiple results | None | Enter a general product keyword that returns multiple products, click search | Product Name: Mac | Multiple products matching the search keyword are displayed |
| TC_SF_006 | Verify placeholders in search text and criteria boxes | None | Check placeholder texts in search input fields | None | Proper placeholder texts are displayed in search input fields |
| TC_SF_007 | Verify search using the Search Criteria field | None | Enter keyword in 'Search Criteria' box, click search | Product Name: iMac | Product(s) matching search criteria are displayed |
| TC_SF_008 | Verify search within product description | None | Enter keyword present in product description, select 'search in product descriptions' and click search | Keyword in iMac description: 'iLife' | Product(s) whose description contains the keyword are displayed |
| TC_SF_009 | Verify search with correct and incorrect category | None | Enter product name; select correct category and search; then select wrong category and search | Product Name: iMac; Correct: Mac; Wrong: PC | Correct category search shows product; wrong category search shows 'no products match' message |
| TC_SF_010 | Verify search with parent category and subcategory option | None | Enter product name; select parent category with and without 'search in subcategories' option and search | Product Name: iMac; Parent Category: Desktops | Search respects 'search in subcategories' checkbox selection |
| TC_SF_011 | Verify list and grid view for single product | None | Perform search returning single product; switch to list and grid views; click product image/name | Product Name: iMac | Product displayed correctly in both views; navigation to product page works |
| TC_SF_012 | Verify list and grid views for multiple products | None | Perform search returning multiple products; switch views and verify | Product Name: Mac | Multiple products displayed correctly and navigation works |
| TC_SF_013 | Verify navigation to product compare page from search results | None | Search and add product(s) for comparison; navigate to compare page | Product Name: iMac | User taken to product compare page showing selected products |
| TC_SF_014 | Verify sorting options in search results | None | Perform search; apply various sorting options | Product Name: Mac | Search results sorted according to selected option |
| TC_SF_015 | Verify number of products shown in search results | None | Perform search; change number of results per page from 'Show' dropdown | Product Name: Mac | Correct number of results shown per page as selected |
| TC_SF_016 | Verify search box and search button present on all pages | None | Browse through various pages; verify search box and button visibility | None | Search box and search button visible on all pages |
| TC_SF_017 | Verify navigation to search page from site map | None | Click 'Site Map' link in footer; then click 'Search' | None | User navigated to search page |
| TC_SF_018 | Verify breadcrumb on search page | None | Perform a search and check breadcrumb | Product Name: iMac | Search page shows working breadcrumb |
| TC_SF_019 | Verify search operations via keyboard | None | Use keyboard keys (tab, enter) for search and selecting options | None | Search operation and option selection works correctly with keyboard |
| TC_SF_020 | Verify page heading, URL, and title on search page | None | Perform search; check page heading, URL, and title | Product Name: iMac | Correct heading, URL, and title displayed |
| TC_SF_021 | Verify UI components and options of search page | None | Perform search and verify UI elements | Product Name: iMac | UI elements appear as per design and function properly |
| TC_SF_022 | Verify search functionality works across environments | None | Test search functionality on multiple supported browsers | Product Name: iMac | Search works correctly on all supported environments |

---

## Product Compare



