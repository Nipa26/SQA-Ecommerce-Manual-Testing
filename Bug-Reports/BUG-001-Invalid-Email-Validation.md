# BUG-001: Invalid Email Validation

## Bug Information

- **Bug ID:** BUG-001
- **Title:** Invalid email format does not show clear validation feedback
- **Module:** Login
- **Severity:** Medium (Proposed)
- **Priority:** Medium (Proposed)
- **Status:** Needs Investigation
- **Test Case:** LOGIN-003

## Environment

- Application: nopCommerce Demo
- URL: https://demo.nopcommerce.com/
- Browser: Google Chrome
- Operating System: Windows 10/11
- Testing Type: Manual Testing

## Preconditions

The login page is accessible.

## Steps to Reproduce

1. Open the nopCommerce demo website.
2. Click the Log in option.
3. Enter `invalid-email` in the email field.
4. Enter a test password.
5. Click the Log in button.

## Expected Result

The application should display a clear email format validation message.

## Actual Result

The application displayed:

- Login was unsuccessful. Please correct the errors and try again.
- The credentials provided are incorrect.

A clear email format validation message was not observed.

## Evidence

Screenshot: Pending

## Remarks

The behavior requires further investigation to confirm whether this is a product defect or expected application behavior.

## Reported By

SQA Tester
