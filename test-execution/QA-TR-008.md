# Test Execution Record — Login with Invalid Username

**Document ID:** QA-TR-008  
**Version:** 1.0  
**Status:** Completed — BLOCKED  
**Application:** ParaBank  
**Test Case:** [QA-TC-LOGIN-002](../test-cases/login-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-LOGIN-002 |
| Feature | Login |
| Username | `qa_invalid_user_001` |
| Password | Valid demo-user password entered; value omitted |
| Execution status | **BLOCKED** |

## 2. Preconditions

- ParaBank was accessible.
- The application was in a logged-out state.
- A fictitious demonstration user and corresponding valid password were available.
- The test used a username intended to be invalid: `qa_invalid_user_001`.

## 3. Test Action

The tester entered `qa_invalid_user_001` in the Username field and entered the valid demonstration user's password in the Password field, then selected **LOG IN**.

The password value is intentionally omitted from this public record.

## 4. Actual Results

ParaBank returned the user to the Customer Login page and displayed the following message:

> The username and password could not be verified.

The authenticated Account Services area was not displayed.

The application therefore rejected the authentication attempt for the supplied credential combination.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Assessment |
|---|---|---|---|
| Authentication with invalid username | Authentication must be assessed against the applicable approved authentication requirement. | The application rejected the supplied credential combination. | Requirement clarification required |
| Error feedback | Exact expected message and handling must be confirmed. | “The username and password could not be verified.” was displayed. | Requirement clarification required |
| Authenticated access | Access outcome must be assessed against the applicable authentication requirement. | The login page remained displayed; authenticated area was not reached. | Observed |

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-LOGIN-002 | [QA-EVD-LOGIN-002.png](../evidence/login/QA-EVD-LOGIN-002.png) | ParaBank Login page displaying “The username and password could not be verified.” after the invalid-username attempt |

## 7. Blocker and Requirement Clarification

The execution is recorded as **Blocked**, not Pass or Fail, because the project does not currently have an authoritative authentication requirement defining the expected handling and response for an invalid username.

The observed response is documented as test evidence. The exact message and expected handling must be confirmed before a formal Pass/Fail assessment or defect classification is made.

## 8. Conclusion

The invalid-username attempt was executed. ParaBank rejected the credential combination, displayed the message “The username and password could not be verified.”, and did not display the authenticated area.

The case remains Blocked pending confirmation of the applicable authentication requirement and expected error-handling behavior.

---

**Document ID:** QA-TR-008  
**Version:** 1.0  
**Status:** Completed — BLOCKED
