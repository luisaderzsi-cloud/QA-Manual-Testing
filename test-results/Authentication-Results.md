# Authentication Test Execution Results

## Execution Information

- Tester: Luisa Derzsi
- Application: Swag Labs
- URL: https://www.saucedemo.com/
- Execution Date: December 17, 2026
- Operating System: Windows 11
- Browsers used: Microsoft Edge and Opera GX
- Test Type: Manual Functional Testing

## Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 8 |
| Executed | 8 |
| Passed | 8 |
| Failed | 0 |
| Blocked | 0 |
| Functional Pass Rate | 100% |
| Visual Defects Identified | 1 |

---

## TC-001 – Valid Login

**Test Data:** standard_user / secret_sauce

**Expected Result:** The user successfully logs in and is redirected to the product catalog.

**Actual Result:** The application successfully authenticated the user and displayed the product catalog.

**Status:** PASS

**Evidence:** [View Screenshot](TC-001-Valid-Login.png)

---

## TC-002 – Invalid Password

**Test Data:** standard_user / Wrong123

**Expected Result:** Authentication is denied and an invalid credentials error message is displayed.

**Actual Result:** The application prevented login and displayed the invalid credentials error message. However, the message was partially clipped in Opera GX.

**Status:** PASS (Functional)

**Related Defect:** [BUG-001](../bug-reports/BUG-001.md)

**Evidence:**
- [Opera GX Screenshot](../bug-reports/Screenshot%202026-12-17%20155903.png)
- [Microsoft Edge Screenshot](../bug-reports/Screenshot%202026-12-17%20160019.png)

---

## TC-003 – Empty Username

**Test Data:** Empty username / secret_sauce

**Expected Result:** Authentication is denied and username validation is displayed.

**Actual Result:** The application prevented login and displayed the message "Epic sadface: Username is required".

**Status:** PASS

**Evidence:** [View Screenshot](TC-003-Empty-Username.png)

---

## TC-004 – Empty Password

**Test Data:** standard_user / Empty password

**Expected Result:** Authentication is denied and password validation is displayed.

**Actual Result:** The application prevented login and displayed the message "Epic sadface: Password is required".

**Status:** PASS

**Evidence:** [View Screenshot](TC-004-Empty-Password.png)

---

## TC-005 – Empty Credentials

**Test Data:** Empty username / Empty password

**Expected Result:** Authentication is denied and required field validation is displayed.

**Actual Result:** The application prevented login and displayed the message "Epic sadface: Username is required".

**Status:** PASS

**Evidence:** [View Screenshot](TC-005-Empty-Credentials.png)

---

## TC-006 – Locked Account

**Test Data:** locked_out_user / secret_sauce

**Expected Result:** Authentication is denied and a locked account notification is displayed.

**Actual Result:** The application prevented login and displayed the message "Epic sadface: Sorry, this user has been locked out."

**Status:** PASS

**Evidence:** [View Screenshot](TC-006-Locked-Account.png)

---

## TC-007 – Password Masking

**Test Data:** secret_sauce

**Expected Result:** Password characters are masked by default during input.

**Actual Result:** All entered password characters were masked before submitting the login form.

**Status:** PASS

**Evidence:** [View Screenshot](TC-007-Password-Masking.png)

---

## TC-008 – Logout

**Test Data:** standard_user / secret_sauce

**Expected Result:** The user is logged out and redirected to the login page.

**Actual Result:** The user successfully logged out and was redirected to the login page.

**Status:** PASS

**Evidence:** [View Screenshot](TC-008-Logout.png)

---

## Defect Summary

| Bug ID | Description | Severity | Status |
|---|---|---|---|
| [BUG-001](../bug-reports/BUG-001.md) | Login error message is partially clipped in Opera GX | Low | Open |

## Conclusion

All eight functional authentication test cases passed. One visual defect was identified during cross-browser testing.

The authentication functionality remains operational, but the error message rendering issue in Opera GX requires further investigation.
