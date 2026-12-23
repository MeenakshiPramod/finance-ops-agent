# Problem and MVP

(Draft. Edit every answer into your own words before you commit.)

## 1. Who is the user, and who pays?
- **User:** an accounts-payable analyst who handles invoice exceptions every day (amount does not match the purchase order, missing approval, possible duplicate).
- **Payer:** the finance manager, who wants exceptions closed faster and with fewer mistakes.

## 2. How do we measure success?
- Less time spent per invoice exception.
- Every suggestion cites the exact policy line it comes from.
- The suggested action is right on the test set (target to set after the first evaluation).
- Nothing is changed without a person approving it.

## 3. What data exists?
All synthetic for this project:
- Invoices (fake vendors, amounts, dates)
- Purchase orders
- A short finance policy document (approval limits, tolerance rules, duplicate rules)
- A small set of labelled exceptions with the correct action, for testing

## 4. What is the smallest version I could build in a week?
Paste in one invoice exception. The app finds the matching policy lines, suggests an action with citations, and lets a person approve or reject it. Each step is saved in an audit log.

## Out of scope for now
Real payments, real company data, user logins, a polished interface.

## Open questions
- Which 3 to 5 exception types should the first version handle?
- What counts as a correct suggestion for each type?
