# BUG-002: Empty Password Validation

## Bug Information

- **Bug ID:** BUG-002
- **Title:** Empty password does not show clear required-field validation
- **Module:** Login
- **Severity:** Medium (Proposed)
- **Priority:** Medium (Proposed)
- **Status:** Needs Investigation
- **Test Case:** LOGIN-007

## Environment

- Application: nopCommerce Demo
- URL: https://demo.nopcommerce.com/
- Browser: Google Chrome
- Operating System: Windows 10/11
- Testing Type: Manual Testing

## Preconditions

A registered customer account exists.

## Steps to Reproduce

1. Open the nopCommerce demo website.
2. Click the Log in option.
3. Enter a registered email address.
4. Leave the password field empty.
5. Click the Log in button.

## Expected Result

The application should display a clear password-required validation message.

## Actual Result

The application displayed:

- Login was unsuccessful. Please correct the errors and try again.
- The credentials provided are incorrect.

A clear password-required validation message was not observed.

## Evidence

Screenshot: Pending

## Remarks

The behavior requires further investigation to confirm whether this is a product defect or expected application behavior.

## Reported By

SQA Tester
