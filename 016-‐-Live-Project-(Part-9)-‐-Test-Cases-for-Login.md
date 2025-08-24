# 16. Session 16 - Live Project (Part 9) - Test Cases for Login

## 1. Overview

- The testing covers the **Login Functionality** of the TutorialsNinja demo web application.
- The test cases are designed to verify login behavior, error handling, security aspects, UI/UX elements, and navigation related to login.
- Total of 23 detailed test cases ([TC_LF_001 to TC_LF_023]) created to cover both positive and negative scenarios.
- Testing is executed across all supported environments and browsers to ensure consistency.


## 2. Functional Test Cases Highlights

### Positive Login Scenarios

- **TC_LF_001:** Login with valid credentials leads to successful navigation to the account page.
- **TC_LF_007:** Login using keyboard navigation (Tab + Enter) works correctly.
- **TC_LF_016:** Changing password invalidates old password and allows login only with the new password.
- **TC_LF_017:** Login session remains active even after closing and reopening browser without logging out.


### Negative Test \& Validation Scenarios

- **Invalid Credentials:**
    - TC_LF_002: Invalid email \& invalid password rejects login with appropriate warning.
    - TC_LF_003: Invalid email \& valid password rejected with warning.
    - TC_LF_004: Valid email \& invalid password rejected with warning.
- **No Credentials:**
    - TC_LF_005: Login attempt without entering any credentials yields a warning.
- **Inactive Credentials:**
    - TC_LF_011: Login attempt with inactive credentials (pending data) should reject login.
- **Brute Force Protection:**
    - TC_LF_012: System limits consecutive unsuccessful login attempts and gives a specific warning after 5 attempts.


### UI and Usability Tests

- **TC_LF_006:** "Forgotten Password" link exists and redirects properly.
- **TC_LF_008:** Email and Password fields display appropriate placeholder text.
- **TC_LF_013:** Password text field masks user input with symbols for security.
- **TC_LF_014:** Copying password text via right-click or Ctrl+C is disabled.
- **TC_LF_015:** Password is not visible in the page source or developer tools.
- **TC_LF_021:** Breadcrumb, page heading, title, and URL are confirmed correct on the Login page.
- **TC_LF_022:** UI adheres to standard UI checklist requirements.


### Navigation \& Session Management

- **TC_LF_009:** After login, using browser back button does not log the user out.
- **TC_LF_010:** After logout, using browser back button does not log user in again.
- **TC_LF_018:** Session timeout enforced; user is logged out after inactivity of 30+ minutes.
- **TC_LF_019:** User can navigate from login to other pages including registration and homepage.
- **TC_LF_020:** Multiple ways to access the login page verified (menu, register page link, right column option).
- **TC_LF_023:** Login functionality works correctly in all supported browsers and environments.


## 3. Security Related Testing

- Password masking and disabling copy prevents shoulder surfing and password theft.
- Limiting login attempts prevents brute force attacks.
- Ensuring logout invalidates session and browser back button usage can't reinstate it.
- Observe that password should not be visible anywhere, including page source, after login attempts.


## 4. Data Used in Testing

- Valid user email: amotoori3@gmail.com with password 12345 (also other accounts like amotoori5@gmail.com used for password change tests).
- Invalid emails: xyzabc123@gmail.com and variations.
- Invalid passwords: xyzabc123, and others for testing rejection.
- Note: Data on inactive accounts currently pending.


## 5. Observations from Video Explanation (paste-2.txt)

- The test cases were crafted incrementally while keeping different scenarios (valid, invalid, boundary) separate for easier management.
- Emphasis placed on creating test cases that cover realistic user interactions including keyboard-only login and navigation behaviors.
- Detailed explorations into edge cases such as multiple failed login attempts and session persistence.
- Security implications explicitly considered during the creation of test cases.
- Navigation to and from login page and session behavior using browser controls highlighted.
- Planned creation of in-depth checklist for UI validation was mentioned as a follow-up task.
- Explanation emphasized the importance of differentiated test case IDs for distinct scenarios.
- Overall, happy with the coverage of 23 test cases for login functionality as sufficient for core validation.
- Further sessions to address additional functionalities planned.

***

## TutorialsNinja Login Functionality – Test Case Table

| Test Case ID | Test Scenario/Goal | Steps (Summary) | Test Data (Examples) | Expected Result |
| :-- | :-- | :-- | :-- | :-- |
| TC_LF_001 | Verify login with valid credentials | - Open app<br>- My Account → Login<br>- Enter valid email \& password<br>- Click Login | Email: amotoori3@gmail.com<br>Password: 12345 | User navigated to Login page<br>User successfully logs in and taken to ‘Account’ page |
| TC_LF_002 | Verify login with invalid credentials (invalid email \& invalid password) | - Open app<br>- My Account → Login<br>- Enter invalid email \& password<br>- Click Login | Email: xyzabc123@gmail.com<br>Password: xyzabc123 | Warning: 'No match for E-Mail Address and/or Password.' displayed |
| TC_LF_003 | Verify login with invalid email \& valid password | - Open app<br>- My Account → Login<br>- Enter invalid email \& valid password<br>- Click Login | Email: xyzabc123@gmail.com<br>Password: 12345 | Warning: 'No match for E-Mail Address and/or Password.' displayed |
| TC_LF_004 | Verify login with valid email \& invalid password | - Open app<br>- My Account → Login<br>- Enter valid email \& invalid password<br>- Click Login | Email: amotoori3@gmail.com<br>Password: xyzabc123 | Warning: 'No match for E-Mail Address and/or Password.' displayed |
| TC_LF_005 | Verify login without providing any credentials | - Open app<br>- My Account → Login<br>- Do not enter anything<br>- Click Login | Not required | Warning: 'No match for E-Mail Address and/or Password.' displayed |
| TC_LF_006 | Verify ‘Forgotten Password’ link is available and working | - Open app<br>- My Account → Login<br>- Click ‘Forgotten Password’ | Not required | Forgotten Password link is visible<br>User navigated to 'Forgotten Password' page |
| TC_LF_007 | Verify login using keyboard keys (Tab, Enter) | - Open app<br>- My Account → Login<br>- Use Tab to focus fields, Enter to submit<br> (no mouse) | Valid credentials | User able to login using just keyboard |
| TC_LF_008 | Verify E-Mail Address \& Password fields have placeholders | - Open app<br>- My Account → Login<br>- Check placeholder text in fields | Not required | Proper placeholder text shown inside E-Mail and Password fields |
| TC_LF_009 | Verify browsing back after login does not log out user | - Login successfully<br>- Click browser 'Back' button | Valid credentials | User remains logged in |
| TC_LF_010 | Verify logging out and using browser ‘Back’ does not relogin | - Login<br>- Logout<br>- Browser ‘Back’ | Valid credentials | User does not get logged in again |
| TC_LF_011 | Verify login with inactive credentials | - Open app<br>- My Account → Login<br>- Enter inactive email \& password<br>- Click Login | (Need inactive credentials - pending) | User should not be able to login |
| TC_LF_012 | Verify unsuccessful login attempt limit (brute force prevention) | - Open app<br>- My Account → Login<br>- Enter invalid credentials (repeat 5 times) | Email: xyzabc123@gmail.com<br>Password: xyzabc123 | On fifth attempt, warning: 'Your account has exceeded allowed number of login attempts. Please try again in 1 hour.' |
| TC_LF_013 | Verify password field hides entered text | - Open app<br>- My Account → Login<br>- Enter password<br>- Observe | Any entry | Password displayed as -  or * instead of actual characters |
| TC_LF_014 | Verify password cannot be copied | - Open app<br>- My Account → Login<br>- Enter password<br>- Try to copy (right click, Ctrl+C) | Any entry | Copy option disabled and text cannot be copied from password field |
| TC_LF_015 | Verify password is not visible in page source | - Open app<br>- My Account → Login<br>- Enter password<br>- Inspect field/HTML<br>- Submit and inspect | Any entry | Password not shown in page source |
| TC_LF_016 | Verify login after password changed (old password invalid, new one valid) | - Login<br>- Change password<br>- Logout<br>- Try to login with old and then new password | Email: amotoori5@gmail.com<br>Old PW: 12345<br>New PW: [set] | Old password fails, new password works |
| TC_LF_017 | Verify session maintained if browser closed/re-opened without logout | - Login<br>- Close browser<br>- Reopen and revisit app | Valid credentials | User remains logged in |
| TC_LF_018 | Verify login session timeout (auto logout after inactivity) | - Login<br>- Wait 30+ min without activity<br>- Try any action | Valid credentials | User is logged out and sees message about session expiration |
| TC_LF_019 | Verify user can navigate to different pages from login page | - Open app<br>- My Account → Login<br>- Click 'Continue' on 'New Customer' section, or other page links | N/A | Successfully navigates to 'Register Account' and other target pages |
| TC_LF_020 | Verify all ways to navigate to login page | - Via menu, via link on register, via right column, etc. | N/A | User is navigated to Login page via all possible paths |
| TC_LF_021 | Verify Breadcrumb, Heading, Title, URL on Login page | - Open app<br>- My Account → Login<br>- Check UI elements | N/A | All elements are correct and as per design |
| TC_LF_022 | Verify Login page UI adheres to UI checklist | - Open app<br>- My Account → Login<br>- Review all UI aspects per checklist | N/A | UI follows checklist; alignment, appearance, fields, etc. OK |
| TC_LF_023 | Verify login works in all supported environments - browsers, OS | - Test login in all listed environments (e.g., Windows, Mac, Chrome, Firefox, Edge) | N/A | Login works in all supported environments |


***