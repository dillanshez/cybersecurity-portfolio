# Determine Appropriate Data Handling Practices

## Project Description

I work for an educational technology company that developed an application to help teachers automatically grade assignments. The application handles a wide range of data that it collects from academic institutions, instructors, parents, and students.

My team was alerted to a data leak of internal business plans on social media. An investigation by the team discovered that an employee accidentally shared those confidential documents with an external business partner. An audit into the leak is underway to determine how similar incidents can be avoided.

A supervisor provided me with information regarding the leak. It appears that the principle of least privilege was not observed by employees at the company during a sales meeting. I have been asked to analyze the situation and find ways to prevent it from happening again.

First, I'll need to evaluate details about the incident. Then, I'll review the controls in place to prevent data leaks. Next, I'll identify ways to improve information privacy at the company. Finally, I'll justify why I think my recommendations will make data handling at the company more secure.

---

## Incident Summary

A customer success representative received access to a folder of internal documents from a manager. It contained files associated with a new product offering, including customer analytics and marketing materials. The manager forgot to unshare the folder. Later, the representative copied a link to the marketing materials to share with a business partner during a sales call. Instead, the representative shared a link to the entire folder. During the sales call, the business partner received the link to internal documents and posted it to their social media page.

---

## Data Leak Worksheet

**Control:** Least privilege

| | |
|---|---|
| **Issue(s)** | Uncontrolled sharing of documents and access privileges led to people who aren't supposed to have the data, having it. The manager never revoked access after the meeting, shared a whole folder rather than needed files and a rep shared the wrong link with someone outside of the company. |
| **Review** | The NIST SP 800-53: AC-6 says that only the minimal access and authorization required to complete a task or function should be provided to users. Processes, user accounts and roles should be enforced as necessary to achieve least privilege. |
| **Recommendation(s)** | Restrict access to sensitive resources based on user role. Automatically revoke access to information after a period of time. |
| **Justification** | By restricting access to sensitive records based on user role, the leak wouldn't have occurred as only the people who were allowed access could view the data. Revoking access after a period of time would stop people who are no longer allowed access to something from having it, i.e.  the rep's access to the folder would have expired after the meeting, so there'd have been nothing to share on the call. |

---

## NIST SP 800-53: AC-6 (Least Privilege)

Only the minimal access and authorization required to complete a task or function should be provided to users.

---

## Summary

The data that was leaked could've been prevented if the two recommendations above were implemented. Having uncontrolled access to the folder allowed for a data leak to occur.