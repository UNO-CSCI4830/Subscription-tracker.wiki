# Bug Management & Quality Assurance

This document tracks the lifecycle of defects identified during the development of SubTracked. As part of our QA process led by **Violet (Testing Lead)**, we utilized GitHub Issues to log bugs, assign them to developers, and verify fixes through peer review.

## 1. Bug Tracking Workflow
We followed a standardized workflow for all reported issues:
1. **Reported:** Bug identified and logged in GitHub Issues with the `bug` label.
2. **Assigned:** Developer assigned to investigate and provide a fix.
3. **Resolved:** Bug fix pushed to a development branch and verified.
4. **Closed:** Bug verified by QA and merged into the `main` branch.

## 2. Bug Log (Sprint 1 & 2)

| ID | Description | Severity | Status | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **B-01** | Date selection icon invisible on high-brightness displays. | Low | Resolved | Adjusted CSS contrast for the date input icon. |
| **B-02** | Login page allows bypass via direct URL manipulation. | High | Resolved | Implemented Auth Guards/Redirects in Supabase logic. |
| **B-03** | Local storage not clearing properly on Logout. | Medium | Resolved | Added `localStorage.clear()` to the logout function. |
| **B-04** | Form allows submission of negative subscription prices. | Medium | Resolved | Added input validation to prevent values < 0. |
| **B-05** | Email notification script failing due to SMTP timeout. | High | Resolved | Switched to an Edge Function with a 10s timeout limit. |
| **B-06** | Mobile UI overlap on subscription list view. | Low | Resolved | Implemented media queries for responsive layout. |

---

## 3. Testing Statistics
* **Total Bugs Identified:** 6
* **Total Bugs Resolved:** 6
* **Resolution Rate:** 100%
* **Unit Test Coverage:** Verified 100% of core logic via **Jest** (Testing files located in `/tests`).

## 4. Final Audit (April 28, 2026)
As of the final release, there are **zero known critical bugs** in the SubTracked application. All "Open" issues in the GitHub repository have been audited and closed.