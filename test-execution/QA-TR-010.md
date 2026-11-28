# Test Execution Record — Login with Empty Fields

**Document ID:** QA-TR-010  
**Version:** 1.0  
**Status:** Completed — BLOCKED  
**Application:** ParaBank  
**Test Case:** [QA-TC-LOGIN-004](../test-cases/login-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-LOGIN-004 |
| Feature | Login |
| Variations executed | A, B, and C |
| Execution status | **BLOCKED** |

## 2. Preconditions

- ParaBank was accessible.
- The application was on the Customer Login page.
- A valid fictitious demo username and corresponding password were available for the relevant input variations.

## 3. Test Data and Actions

The tester executed all three variations defined in QA-TC-LOGIN-004:

| Variation | Username | Password | Action |
|---|---|---|---|
| A | Empty | Empty | Submitted the login form |
| B | Empty | Valid demo password | Submitted the login form |
| C | Valid demo username | Empty | Submitted the login form |

The valid password and username are omitted from this public record.

## 4. Actual Results

The application displayed the same validation message for all three variations:

> Please enter a username and password.

For each variation:
- The application displayed the Error heading and the validation message.
- The Customer Login page remained displayed.
- The authenticated Account Services area was not reached.

For variation B, the tester confirmed that the valid password was entered while Username was left empty. The form response shown after submission displayed both fields empty.

## 5. Expected vs. Actual Result

| Variation | Expected behavior | Actual behavior | Assessment |
|---|---|---|---|
| A — Both fields empty | Required-field validation behavior must be confirmed against an authoritative requirement. | “Please enter a username and password.” | Requirement clarification required |
| B — Username empty, Password populated | Expected handling when Username is missing must be confirmed. | The same message was displayed: “Please enter a username and password.” | Requirement clarification required |
| C — Username populated, Password empty | Expected handling when Password is missing must be confirmed. | The same message was displayed: “Please enter a username and password.” | Requirement clarification required |

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-LOGIN-004-A | [QA-EVD-LOGIN-004-A.png](../evidence/login/QA-EVD-LOGIN-004-A.png) | Login form response when both Username and Password fields were empty |
| QA-EVD-LOGIN-004-B | [QA-EVD-LOGIN-004-B.png](../evidence/login/QA-EVD-LOGIN-004-B.png) | Login form response when Username was empty and Password was populated |
| QA-EVD-LOGIN-004-C | [QA-EVD-LOGIN-004-C.png](../evidence/login/QA-EVD-LOGIN-004-C.png) | Login form response when Username was populated and Password was empty |

## 7. Blocker and Requirement Clarification

The execution is recorded as **Blocked**, not Pass or Fail, because the project does not currently have an authoritative requirement defining:

- Whether both fields are mandatory.
- Whether field-specific validation is expected when only one field is empty.
- Whether the same combined validation message is the approved response for all three variations.

The observed responses are documented as evidence. They must be compared with confirmed requirements before a formal Pass/Fail assessment or defect classification is made.

## 8. Conclusion

All three variations of QA-TC-LOGIN-004 were executed. ParaBank displayed “Please enter a username and password.” for each variation and did not grant authenticated access.

The test case remains Blocked pending confirmation of the required-field rules and expected validation behavior.

---

**Document ID:** QA-TR-010  
**Version:** 1.0  
**Status:** Completed — BLOCKED
