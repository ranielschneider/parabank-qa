# Login — Test Cases

| Document Control | Details |
|---|---|
| Document ID | QA-TC-LOGIN-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Draft — Requirements Review Required |
| Related Jira Issue | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Related Test Scenarios | [QA-TS-001](../test-scenarios/README.md) |

---

## 1. Purpose

This document defines the detailed manual test cases for the Login functionality. The cases are derived from the high-level scenarios documented in [QA-TS-001](../test-scenarios/README.md).

The current interface inspection identified the visible login controls and their presentation. It did not establish the application's complete authentication rules or expected validation messages. Those details remain subject to confirmation before final test assessment.

## 2. Scope

The test cases cover:

- Authentication with valid credentials.
- Authentication attempts with an invalid username.
- Authentication attempts with an invalid password.
- Login form submission with empty fields.

The recovery and registration links are visible on the login page but are not included in this Login test set.

## 3. Preconditions

- The ParaBank public demonstration environment is accessible.
- The tester has access to a registered fictitious demo user.
- The tester knows the valid username and password for that user.
- The application is in a logged-out state before each test.
- The tester can identify whether the application has granted access to an authenticated area.

## 4. Test Data

| Data ID | Description | Value / Handling |
|---|---|---|
| TD-LOGIN-001 | Valid credentials | Use the registered fictitious demo user's credentials. Do not store the password in this repository. |
| TD-LOGIN-002 | Invalid username | Use a username that is not registered, for example `qa_invalid_user_001`. |
| TD-LOGIN-003 | Invalid password | Use an incorrect password for the valid demo username. |
| TD-LOGIN-004 | Empty credentials | Leave both Username and Password fields blank. |
| TD-LOGIN-005 | Username empty | Leave Username blank and enter the valid demo password. |
| TD-LOGIN-006 | Password empty | Enter the valid demo username and leave Password blank. |

Test values must use fictitious demonstration data only. Do not include real credentials or personal information in execution evidence or repository files.

## 5. Test Cases

### QA-TC-LOGIN-001 — Log in using valid credentials

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-LOGIN-001 |
| Priority | High |
| Type | Positive / Authentication |
| Execution status | **Pass** — see [QA-TR-007](../test-execution/QA-TR-007.md) |

**Test data**
- Username: valid username from the fictitious demo user.
- Password: corresponding valid password.

**Steps**
1. Open the ParaBank login page.
2. Enter the valid username in the Username field.
3. Enter the corresponding valid password in the Password field.
4. Click **LOG IN**.
5. Observe the application response and the page displayed after submission.
6. Verify whether authenticated functionality is accessible.

**Expected result**
- The application authenticates the registered demo user.
- The user is able to access the authenticated area of the application.
- The application displayed the authenticated Account Services area. See [QA-TR-007](../test-execution/QA-TR-007.md) and [QA-EVD-LOGIN-001](../evidence/login/QA-EVD-LOGIN-001.png).

---

### QA-TC-LOGIN-002 — Attempt login using an invalid username

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-LOGIN-002 |
| Priority | High |
| Type | Negative / Authentication |
| Execution status | **Blocked** — see [QA-TR-008](../test-execution/QA-TR-008.md) |

**Test data**
- Username: `qa_invalid_user_001` or another confirmed unregistered username.
- Password: valid password belonging to the fictitious demo user.

**Steps**
1. Open the ParaBank login page.
2. Enter the invalid username in the Username field.
3. Enter the valid demo password in the Password field.
4. Click **LOG IN**.
5. Observe the application response.
6. Verify whether authenticated functionality is accessible.

**Expected result**
- The authentication outcome must be assessed against the applicable authentication requirement.
- The application response and any displayed message must be recorded.
- The exact expected message and error-handling behaviour require confirmation.
- No authenticated access was observed. See [QA-TR-008](../test-execution/QA-TR-008.md).

**Execution note:** The application displayed “The username and password could not be verified.” The case remains Blocked because the exact expected authentication response has not been confirmed against an authoritative requirement.

---

### QA-TC-LOGIN-003 — Attempt login using an invalid password

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-LOGIN-003 |
| Priority | High |
| Type | Negative / Authentication |
| Execution status | **Blocked** — see [QA-TR-009](../test-execution/QA-TR-009.md) |

**Test data**
- Username: valid username from the fictitious demo user.
- Password: an incorrect password that does not match the valid username.

**Steps**
1. Open the ParaBank login page.
2. Enter the valid demo username in the Username field.
3. Enter the incorrect password in the Password field.
4. Click **LOG IN**.
5. Observe the application response.
6. Verify whether authenticated functionality is accessible.

**Expected result**
- The authentication outcome must be assessed against the applicable authentication requirement.
- The application response and any displayed message must be recorded.
- The exact expected message and error-handling behaviour require confirmation.
- No authenticated access was observed. See [QA-TR-009](../test-execution/QA-TR-009.md).

**Execution note:** The application displayed “The username and password could not be verified.” The case remains Blocked because the exact expected authentication response has not been confirmed against an authoritative requirement.

---

### QA-TC-LOGIN-004 — Submit the login form with empty fields

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-LOGIN-004 |
| Priority | High |
| Type | Negative / Input Validation |
| Execution status | **Blocked** — see [QA-TR-010](../test-execution/QA-TR-010.md) |

**Test data and variations**

| Variation | Username | Password |
|---|---|---|
| A | Empty | Empty |
| B | Empty | Valid demo password |
| C | Valid demo username | Empty |

**Steps**
1. Open the ParaBank login page.
2. Execute variation A: leave both fields empty and click **LOG IN**.
3. Record the application response.
4. Return to the logged-out login page.
5. Execute variation B: leave Username empty, enter the valid demo password, and click **LOG IN**.
6. Record the application response.
7. Return to the logged-out login page.
8. Execute variation C: enter the valid demo username, leave Password empty, and click **LOG IN**.
9. Record the application response.
10. Verify whether any variation grants authenticated access.

**Expected result**
- The expected handling of empty fields must be confirmed against an authoritative requirement.
- All three variations displayed the message: “Please enter a username and password.”
- No variation granted access to the authenticated area.
- The required-field rules and expected validation behavior remain pending confirmation.

**Execution reference:** All three variations were executed on 2026-11-28. See [QA-TR-010](../test-execution/QA-TR-010.md) and evidence [QA-EVD-LOGIN-004-A](../evidence/login/QA-EVD-LOGIN-004-A.png), [QA-EVD-LOGIN-004-B](../evidence/login/QA-EVD-LOGIN-004-B.png), and [QA-EVD-LOGIN-004-C](../evidence/login/QA-EVD-LOGIN-004-C.png).

## 6. Exploratory Interface Observations

The following observations were made during visual inspection of the Login page. They are not formal test execution results.

| Observation ID | Observation | Status |
|---|---|---|
| OBS-LOGIN-001 | The initial Login page does not visibly mark the Username or Password fields as required. | Observed |
| OBS-LOGIN-002 | No Username length or format rules are displayed on the inspected page. | Not displayed in inspected interface |
| OBS-LOGIN-003 | No Password length or format rules are displayed on the inspected page. | Not displayed in inspected interface |
| OBS-LOGIN-004 | No validation or error message is visible before a login submission. | Observed |
| OBS-LOGIN-005 | Characters entered in the Username field are displayed as text. | Observed |
| OBS-LOGIN-006 | Characters entered in the Password field are visually masked. | Observed |

These observations describe only the inspected interface state. They do not prove that the application lacks validation rules.

## 7. Requirement Clarifications

The following points require confirmation before expected results and defect assessments can be finalised:

1. Are Username and Password mandatory fields?
2. Are there minimum or maximum length requirements for either field?
3. Is the Username case-sensitive?
4. What is the expected response to an invalid username?
5. What is the expected response to an invalid password?
6. What validation behaviour and messages are expected when either or both fields are empty?
7. Are there any authentication restrictions, such as a temporary lockout after repeated failed attempts?

Until these points are confirmed, exact validation messages and authentication error-handling rules must not be treated as approved requirements.

## 8. Execution and Traceability

Execution results must be recorded separately in the test execution documentation. Each execution record must reference the relevant test case ID and include the actual result, status, and supporting evidence where applicable.

The exploratory observations in Section 6 must remain distinct from formal Pass, Fail, Blocked, or Not Run execution outcomes.

---

**Document ID:** QA-TC-LOGIN-001  
**Version:** 1.0  
**Status:** Draft — Requirements Review Required
