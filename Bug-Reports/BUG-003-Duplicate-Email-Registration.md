# BUG-003: Duplicate Email Registration Is Accepted

## Bug Information

- Bug ID: BUG-003
- Title: Duplicate Email Registration Is Accepted
- Module: Registration
- Severity: Medium (Proposed)
- Priority: High (Proposed)
- Status: Needs Investigation
- Test Case ID: REG-005
- Application: https://demo.nopcommerce.com/

## Environment

- Browser: Microsoft Edge
- Operating System: Windows
- Testing Type: Manual Testing

## Preconditions

- A user account already exists.
- The same email address is used for another registration attempt.

## Steps to Reproduce

1. Open the registration page.
2. Enter the same email address used for the existing account.
3. Fill in all other required fields.
4. Submit the registration form.

## Expected Result

The system should prevent registration with an already registered email address and display an appropriate error message.

## Actual Result

The registration was successful even though the previously registered email address was used.

## Test Result

Fail

## Evidence

Screenshot: `Screenshots/duplicate-email-registration.png`

## Remarks

The issue should be investigated to confirm whether duplicate email registration is being accepted by the application.
