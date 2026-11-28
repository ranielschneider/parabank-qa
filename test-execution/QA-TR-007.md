# Test Execution Record — Login with Valid Credentials

**Document ID:** QA-TR-007  
**Version:** 1.0  
**Status:** Completed — PASS  
**Application:** ParaBank  
**Test Case:** [QA-TC-LOGIN-001](../test-cases/login-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-LOGIN-001 |
| Feature | Login |
| Test data | Registered fictitious demo user credentials |
| Execution status | **PASS** |

## 2. Preconditions

- ParaBank was accessible.
- The application was in a logged-out state.
- The tester had valid credentials for the fictitious demonstration user.

## 3. Test Action

The tester entered the valid demonstration username and corresponding password in the Customer Login form and selected **LOG IN**.

Credentials are intentionally omitted from this public execution record.

## 4. Actual Results

The application accepted the login attempt and displayed the authenticated **Account Services** area.

The captured page showed:
- A welcome message identifying the demo user as John Smith.
- The Account Services navigation menu.
- The Accounts Overview section with account information.
- The Log Out option.

No login error message was displayed. The submitted screenshot provides evidence that the user reached the authenticated area.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Valid credentials | Application authenticates the registered demo user | Login was accepted | Pass |
| Authenticated access | User can access the authenticated area | Account Services and Accounts Overview were displayed | Pass |
| Login response | Application provides a successful authenticated result | Welcome message and authenticated navigation were displayed | Pass |

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-LOGIN-001 | [QA-EVD-LOGIN-001.png](../evidence/login/QA-EVD-LOGIN-001.png) | ParaBank authenticated Account Services page displayed after login with valid demo credentials |

## 7. Conclusion

QA-TC-LOGIN-001 passed for the registered fictitious demo user used during this execution. ParaBank accepted the valid credentials and displayed the authenticated Account Services area.

This result applies to the specific demonstration account and execution performed. It does not establish the behavior of invalid credentials or empty-field validation, which are covered by separate test cases.

---

**Document ID:** QA-TR-007  
**Version:** 1.0  
**Status:** Completed — PASS
