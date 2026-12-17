# Authentication Test Cases

Application: Swag Labs

## Preconditions

- Open https://www.saucedemo.com/
- Start each test with a logged-out session.
- Use the public demo credentials.

| ID | Scenario | Steps / Test Data | Expected Result | Status |
|---|---|---|---|---|
| TC-001 | Valid login | Enter standard_user and secret_sauce, then click Login | Product catalog is displayed | PASS |
| TC-002 | Invalid password | Enter standard_user and Wrong123, then click Login | Error message is displayed; login is denied | PASS (Functional) |
| TC-003 | Empty username | Leave username empty, enter valid password, click Login | Username required error is displayed | PASS |
| TC-004 | Empty password | Enter standard_user, leave password empty, click Login | Password required error is displayed | PASS |
| TC-005 | Empty credentials | Leave both fields empty and click Login | Required field validation is displayed | PASS |
| TC-006 | Locked account | Enter locked_out_user and secret_sauce, click Login | Login is denied and locked account error is displayed | PASS |
| TC-007 | Password masking | Enter secret_sauce in the password field | Password characters are masked | PASS |
| TC-008 | Logout | Log in with standard_user, open menu, click Logout | Login page is displayed | PASS |

## Related Documentation

- [Authentication Test Execution Results](../test-results/Authentication-Results.md)
- [BUG-001 – Clipped Login Error Message](../bug-reports/BUG-001.md)

**Note:** All functional authentication tests passed. One visual defect was identified in Opera GX during TC-002.
