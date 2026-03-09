# Test Execution Report

Application: OWASP Juice Shop  
Environment: Localhost (http://localhost:3000)  
Browser: Google Chrome 45.0.7632.160 
OS: Windows 11 

---

## Test Results Summary

Total test cases: 13  
Passed: 10  
Failed: 3  
Blocked / Not executed: 0  

---

## Test Execution Details

| Test Case | Result | Notes |
|-----------|--------|------|
| TC-01 Register new user | PASS | User successfully created |
| TC-02 Register with invalid email | PASS | Validation prevents registration |
| TC-03 Register without password confirmation | FAIL | No validation message appears, register button disabled |
| TC-04 Register with weak password | FAIL | System allows weak password (123456) |
| TC-05 Register with short password | PASS | Validation message appears |
| TC-06 Register with existing email | PASS | System blocks duplicate email |
| TC-07 Login with valid credentials | PASS | User logged in successfully |
| TC-08 Login with Google | FAIL | Authorization flow starts but user account is not created |
| TC-09 Login with wrong password | PASS | Error message displayed |
| TC-10 Login with empty fields | PASS | Login button disabled |
| TC-11 Login without email | PASS | Login button disabled |
| TC-12 Remember Me session | PASS | Session persists after reopening site |
| TC-13 Logout | PASS | User successfully logged out |

---

# Defects Found

Total defects: 3

---

## BUG-01 Missing validation message when password confirmation is empty

Severity: Medium

Steps to reproduce:

1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter valid email
6. Enter password
7. Leave password confirmation empty
8. Choose security question
9. Enter answer
10. Click "Register"

Expected result:

Validation message should appear indicating that password confirmation is required.

Actual result:

No validation message appears.  
Register button remains disabled.

---

## BUG-02 Weak password accepted during registration

Severity: High

Steps to reproduce:

1. Open registration page
2. Enter valid email
3. Enter weak password "123456"
4. Confirm password
5. Fill security question
6. Click "Register"

Expected result:

System should reject weak passwords and display password strength validation.

Actual result:

Registration succeeds and user account is created with weak password.

---

## BUG-03 Google login does not create user session

Severity: Medium

Steps to reproduce:

1. Open login page
2. Click "Log in with Google"
3. Select Google account
4. Confirm authorization

Expected result:

User should be authenticated and redirected to the application as logged-in user.

Actual result:

Authorization flow proceeds but user account is not created and login is not completed.

---

# Conclusion

The authentication module generally works correctly for basic scenarios.  
However, several validation issues and external authentication problems were identified:

- Missing validation feedback
- Weak password policy
- Incorrect Google authentication flow

These issues affect user experience and security and should be addressed.