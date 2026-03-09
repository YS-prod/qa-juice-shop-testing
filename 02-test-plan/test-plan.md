# Test Plan

## 1. Project information
Application: OWASP Juice Shop  
Type: Web-app  
Test environment: Local installation  
URL: http://localhost:3000  

## 2. Objective
Verify that core functionality of the web application works correctly and identify defects in authentication, product catalog, basket and checkout modules.

## 3. Scope of testing

Modules included in testing:

- Authentication (registration, login, logout)
- Product catalog
- Product search
- Basket
- Checkout
- User profile

Out of scope:

- performance testing
- security penetration testing
- mobile device testing

## 4. Test types

The following testing types will be used:

- functional testing
- UI testing
- negative testing
- exploratory testing
- API testing

## 5. Test environment

Operating system: Windows 11 
Browser: Google Chrome 45.0.7632.160 
Local server: Node.js  
Application started via `npm start`.

## 6. Test data

Test users will be created through the registration page.  
Test products will be taken from the product catalog.

## 7. Entry criteria

Testing starts when:

- application is successfully launched
- main pages load without critical errors

## 8. Exit criteria

Testing is completed when:

- all planned test cases are executed
- critical defects are documented

## 9. Risks

Possible risks:

- unstable local environment
- incomplete test coverage
- undocumented API behaviour