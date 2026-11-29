# Login Test Cases

## TC001 - Verify successful login with valid credentials

**Preconditions**
- User account exists.
- User is on the login page.

**Test Data**
- Email: testuser@example.com
- Password: Password123

**Test Steps**
1. Open the login page.
2. Enter a valid email address.
3. Enter a valid password.
4. Click the Login button.

**Expected Result**
- User is successfully authenticated.
- User is redirected to the dashboard.
- User profile or account information is displayed.

---

## TC002 - Verify login fails with an invalid password

**Preconditions**
- User account exists.
- User is on the login page.

**Test Data**
- Email: testuser@example.com
- Password: WrongPassword123

**Test Steps**
1. Open the login page.
2. Enter a valid email address.
3. Enter an incorrect password.
4. Click the Login button.

**Expected Result**
- Login is unsuccessful.
- An appropriate error message is displayed.
- User remains unauthenticated.

---

## TC003 - Verify validation for empty email and password fields

**Preconditions**
- User is on the login page.

**Test Steps**
1. Leave the email field empty.
2. Leave the password field empty.
3. Click the Login button.

**Expected Result**
- Required field validation messages are displayed.
- Login is not attempted.
- User remains on the login page.

## TC004 - Verify login fails with an unregistered email address

**Preconditions**
- User is on the login page.
- The email address is not registered.

**Test Data**
- Email: unknownuser@example.com
- Password: Password123

**Test Steps**
- Open the login page.
- Enter an unregistered email address.
- Enter a password.
- Click the Login button.

**Expected Result**
- Login is unsuccessful.
- An appropriate error message is displayed.
- User remains unauthenticated.

## TC005 - Verify validation when email field is empty

**Preconditions**
- User is on the login page.

**Test Data**
- Email: Empty
- Password: Password123

## Test Steps**
- Leave the email field empty.
- Enter a valid password.
- Click the Login button.

**Expected Result**
- An email-required validation message is displayed.
- Login is not attempted.

## TC006 - Verify validation when password field is empty

**Preconditions**
- User is on the login page.

**Test Data**
- Email: testuser@example.com
- Password: Empty

**Test Steps**
- Enter a valid email address.
- Leave the password field empty.
- Click the Login button.

**Expected Result**
- A password-required validation message is displayed.
- Login is not attempted.

 ## TC007 - Verify validation for an invalid email format

**Preconditions**
- User is on the login page.

**Test Data**
- Email: testuser@
- Password: Password123

**Test Steps**
- Open the login page.
- Enter an invalid email format.
- Enter a password.
- Click the Login button.

**Expected Result**
- Appropriate email-format validation is displayed.
- Login is not completed.

## TC008 - Verify password masking on the login page

**Preconditions**
- User is on the login page.

**Test Data**
- Password: Password123

**Test Steps**
- Enter a password in the password field.
- Observe how the password is displayed.

**Expected Result**
- Password characters are masked by default.

## TC009 - Verify password visibility toggle

**Preconditions**
- User is on the login page.

**Test Data**
- Password: Password123

**Test Steps**
- Enter a password in the password field.
- Click the password visibility icon.
- Observe the password field.
- Click the visibility icon again.

**Expected Result**
- Password becomes visible when the visibility icon is activated.
- Password becomes masked again when visibility is deactivated.

## TC010 - Verify successful logout

**Preconditions**
- User has successfully logged in.
- User is on the dashboard.

**Test Steps**
- Locate the Logout option.
- Click Logout.
- Observe the application response.

**Expected Result**
- User is successfully logged out.
- User is redirected to the login page.
- Protected account pages are no longer accessible without logging in again
