# Improve Authentication, Authorization and Accounting For A Small Business

## Project Description

I'm the first cybersecurity professional hired by a growing business.

Recently, a deposit was made from the business to an unknown bank account. The finance manager says they didn’t make a mistake. Fortunately, they were able to stop the payment. The owner has asked me to investigate what happened to prevent any future incidents.

To do this, I'll need to do some accounting on the incident to better understand what happened. First, I will review the access log of the incident. Next, I will take notes that can help me identify a possible threat actor. Then, I will spot issues with the access controls that were exploited by the user. Finally, I will recommend mitigations that can improve the business' access controls and reduce the likelihood that this incident reoccurs.

---

## Access Controls Worksheet

| Note(s) | Issue(s) | Recommendation(s) |
|---------|----------|-------------------|
| **Authorization / authentication**<br>*Information that helps identify the threat: who caused it, when it happened, what device was used.* | **Objective**<br>*Authorization issues: what level of access did the user have? Should their account be active?* | **Mitigation**<br>*Controls (technical, operational or managerial) that could prevent this happening again.* |
| The event occurred on 10/03/2023 at 8:29:57 AM. From first glance I can see that the computer used to access it was called `Up2-NoGud`. The device name doesn't match a known company machine. I also saw that the payroll event added was for FAUX_BANK. Which is again suspicious. The login time and IP address (152.207.255.255) are associated with `Robert Taylor Jr.` who is a legal attorney and is a contractor. He has `Admin` privileges. The event was logged under a generic admin account rather than a named user. | A contractor should not have full `Admin` privileges as they are not directly employed within the company. However, every single employee seems to have `Admin` privileges. This is a big red flag. Also the users `End Date` has passed and they still seem to have admin controls. Due to the payment being made through a generic admin account there is no clear record of who did it. | I would recommend introducing `Least privilege` to only give access to people who need it. This would stop unauthorised payments and other types of fraudulent activity from occurring. I would also ensure that the `End Date` removes privileges from employees once passed. `MFA` being introduced for people who can make payments would be ideal. |

---

## Event Log

| Field | Value |
|-------|-------|
| Event type | Information |
| Event source | AdsmEmployeeService |
| Event category | None |
| Event ID | 1227 |
| Date / time | 10/03/2023 / 8:29:57 AM |
| User | Legal\Administrator |
| Computer | Up2-NoGud |
| IP address | 152.207.255.255 |
| Description | Payroll event added. FAUX_BANK |

---

## Summary

To conclude a contractor whose contract had ended still had an active admin account and a shared admin login hid who made the payment. Introducing `Least privilege` would be beneficial as it will only allow the required and authorised people access to do certain actions. Such as making payments. This is ultimately what caused this issue to occur. Also implementing `MFA` would be a great boost to the company's security.
