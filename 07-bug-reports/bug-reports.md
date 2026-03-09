# BUG-01 Weak password accepted during registration

Severity: High  
Priority: High  
Environment: Localhost (http://localhost:3000), Google Chrome, Windows  

## Description
The system allows user registration with a weak password that does not meet typical password strength requirements.

## Steps to Reproduce
1. Open http://localhost:3000  
2. Click "Account"  
3. Click "Login"  
4. Click "Not yet a customer?"  
5. Enter a valid email address  
6. Enter password 123456  
7. Repeat password 123456  
8. Choose a security question  
9. Enter an answer for the security question  
10. Click "Register"

## Expected Result
The system should reject weak passwords and display a password strength validation message.

## Actual Result
Registration succeeds and the user account is created with a weak password.

## Impact
Weak password policies reduce account security and increase the risk of account compromise.

---

# BUG-02 Google login does not create user session

Severity: Medium  
Priority: Medium  
Environment: Localhost (http://localhost:3000), Google Chrome, Windows  

## Description
The "Log in with Google" functionality does not result in a successful login session after the authorization flow.

## Steps to Reproduce
1. Open http://localhost:3000  
2. Click "Account" 
3. Click "Login"  
4. Click "Log in with Google"  
5. Select a valid Google account  
6. Confirm authorization

## Expected Result
User should be authenticated and redirected to the application as a logged-in user.

## Actual Result
Authorization process starts, but the user session is not created and login is not completed.

## Impact
Users cannot authenticate using the Google login option.

---

# BUG-03 Missing validation message for empty password confirmation

Severity: Low  
Priority: Low  
Environment: Localhost (http://localhost:3000), Google Chrome, Windows  

## Description
When the password confirmation field is left empty during registration, the system disables the register button but does not display any validation message.

## Steps to Reproduce
1. Open http://localhost:3000  
2. Click "Account"  
3. Click "Login"  
4. Click "Not yet a customer?"  
5. Enter a valid email  
6. Enter a valid password  
7. Leave the password confirmation field empty  
8. Choose a security question  
9. Enter an answer  
10. Attempt to click "Register"

## Expected Result
A validation message should appear indicating that password confirmation is required.

## Actual Result
No validation message is displayed. The register button remains disabled.

## Impact
Users may not understand why registration cannot proceed.