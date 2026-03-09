### TC-01 Register new user

Preconditions:
User is on the registration page.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter valid email
6. Enter password (use recomendations)
7. Repeat password
8. Choose security question 
9. Text answer for security question
10. Click "Register"

Expected result:
User account is successfully created.
User is logged in.

---

### TC-02 Register new user with not valid email

Preconditions:
User is on the registration page.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter incorrect email (without @)
6. Enter password (use recomendations)
7. Repeat password
8. Choose security question 
9. Text answer for security question
10. Click "Register"

Expected result:
Validation message appears.
Registration is not performed.
User account is not created.

---

### TC-03 Register new user whitout password confirmation

Preconditions:
User is on the registration page.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter valid email 
6. Enter password (use recomendations)
7. Do not repeat password
8. Choose security question 
9. Text answer for security question
10. Click "Register"

Expected result:
Validation message appears.
Registration is not performed.
User account is not created.

---

### TC-04 Register with weak password

Preconditions:
User is on the registration page.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter valid email
6. Enter weak password (for example: 123456 or password)
7. Repeat password
8. Choose security question
9. Enter answer for security question
10. Click "Register"

Expected result:
Password strength validation message appears.
Registration is not performed.
User account is not created.

---

### TC-05 Register with password shorter than required

Preconditions:
User is on the registration page.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter valid email
6. Enter password shorter than the minimum required length (for example: 123)
7. Repeat password
8. Choose security question
9. Enter answer for security question
10. Click "Register"

Expected result:
Validation message appears indicating password length requirement.
Registration is not performed.
User account is not created.

---

### TC-06 Register with existing email

Preconditions:
User account with the email already exists in the system.

Steps:
1. Open http://localhost:3000
2. Click "Account"
3. Click "Login"
4. Click "Not yet a customer?"
5. Enter email that is already registered in the system
6. Enter valid password
7. Repeat password
8. Choose security question
9. Enter answer for security question
10. Click "Register"

Expected result:
System displays error message that email already exists.
Registration is not performed.
User account is not created.

---

### TC-07 Login with valid credentials

Preconditions:
User account exists.

Steps:
1. Open login page
2. Enter valid email
3. Enter correct password
4. Click "Log in"

Expected result:
User is logged in and redirected to the main page.

---

### TC-08 Login with Google 

Preconditions:
User account exists.

Steps:
1. Open login page
2. Click "Log in with Google"
3. Choose valid Gogle account
4. Confirm authorization

Expected result:
User is logged in and redirected to the main page.

---

### TC-09 Login with wrong password

Preconditions:
User account exists.

Steps:
1. Open login page
2. Enter valid email
3. Enter incorrect password
4. Click "Log in"

Expected result:
System displays an error message.
User remains on the login page.

---

### TC-10 Login with empty fields

Preconditions:
User is on login page.

Steps:
1. Leave email empty
2. Leave password empty
3. Click "Log in"

Expected result:
Validation message appears.
Login is not performed.

---

### TC-11 Login without email

Preconditions:
User account exists.

Steps:
1. Open login page
2. Leave email empty
3. Enter valid password
4. Click "Log in"

Expected result:
System displays an error message.
User remains on the login page.

---

### TC-12 Re-login with the 'Remember Me' checkbox checked

Preconditions:
User account exists.

Steps:
1. Open login page
2. Enter valid email
3. Enter valid password
4. Check the 'Remember Me' checkbox
5. Click "Log in"
6. Close the site page
7. Open the site page again

Expected result:
User session persists after reopening the site.

---

### TC-13 Logout test

Preconditions:
User is logged in.

Steps:
1. Click "Account"
2. Click "Logout"

Expected result:
User is logged out and redirected on the main page.