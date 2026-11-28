# Test Execution Record — Access Accounts Overview After Login

**Document ID:** QA-TR-011  
**Version:** 1.0  
**Status:** Completed — PASS  
**Application:** ParaBank  
**Test Case:** [QA-TC-ACC-001](../test-cases/accounts-overview-test-cases.md)  
**Related Login Test:** [QA-TC-LOGIN-001](../test-cases/login-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-ACC-001 |
| Feature | Accounts Overview |
| Test context | Landing page displayed after successful authentication |
| Execution status | **PASS** |

## 2. Preconditions

- ParaBank was accessible.
- The tester had valid credentials for the fictitious demonstration user.
- The application was in a logged-out state before the Login test was performed.

## 3. Test Action

The tester authenticated using valid fictitious demo-user credentials as part of the execution of QA-TC-LOGIN-001.

The application redirected to the authenticated Account Services area, where the **Accounts Overview** section and account information table were displayed immediately after login.

No additional navigation or separate screenshot was required because the existing capture from QA-TC-LOGIN-001 directly demonstrates the Accounts Overview landing page.

## 4. Actual Results

The post-login page displayed:
- The **Welcome John Smith** message.
- The **Account Services** navigation menu.
- The **Accounts Overview** heading.
- The account information table with Account, Balance*, and Available Amount columns.
- The **Log Out** option, confirming that the authenticated area was active.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Access after authentication | Authenticated user can access Accounts Overview | Accounts Overview was displayed immediately after successful login | Pass |
| Account overview content | Page displays the Accounts Overview heading and account table | Heading and account table were visible | Pass |
| Authenticated session | User remains in the authenticated area | Account Services menu and Log Out option were displayed | Pass |

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-LOGIN-001 | [QA-EVD-LOGIN-001.png](../evidence/login/QA-EVD-LOGIN-001.png) | Existing screenshot from QA-TC-LOGIN-001 showing the authenticated landing page with Accounts Overview and the account table |

**Evidence reuse note:** QA-EVD-LOGIN-001 was originally captured for QA-TC-LOGIN-001. It is also referenced here because the same screenshot directly demonstrates the result of QA-TC-ACC-001. The image is stored once in the repository to avoid duplicate evidence files.

## 7. Conclusion

QA-TC-ACC-001 passed. After successful authentication, ParaBank displayed the authenticated Account Services page with Accounts Overview and the account information table as the landing content.

This execution reuses the screenshot already captured and registered for QA-TC-LOGIN-001. No duplicate screenshot was created.

---

**Document ID:** QA-TR-011  
**Version:** 1.0  
**Status:** Completed — PASS
