# Analyze A Vulnerable System For A Small Business

## Scenario 

I am a newly hired cybersecurity analyst for an e-commerce company. The company stores information on a remote database server, since many of the employees work remotely from locations all around the world. Employees of the company regularly query, or request, data from the server to find potential customers. The database has been open to the public since the company's launch three years ago. As a cybersecurity professional, I recognize that keeping the database server open to the public is a serious vulnerability.

I am tasked with completing a vulnerability assessment of the situation to communicate the potential risks to decision makers at the company. I must create a written report that explains how the vulnerable server is a risk to business operations and how it can be secured.

---

## System Description & Scope

The server hardware consists of a powerful CPU processor and 128GB of memory. It runs on the latest version of Linux operating system and hosts a MySQL database management system. It is configured with a stable network connection using IPv4 addresses and interacts with other servers on the network. Security measures include SSL/TLS encrypted connections.

The scope of this vulnerability assessment relates to the current access controls of the system. The assessment will cover a period of three months, from June 20XX to August 20XX. NIST SP 800-30 Rev. 1 is used to guide the risk analysis of the information system.

## Purpose

The database is extremely valuable to the business as employees are constantly querying it to find potential customers and increase their sales. Without it, sales could slow down or halt entirely. The data is currently public and not secured within the business. This is a serious concern for a few reasons. One being that malicious attackers can take the data and use it to their advantage. From another view, other companies could also take customers away by providing their services instead. If the server was disabled, the majority of employees could no longer query the database and complete their work. This is why the vulnerability analysis is crucial. 

## Risk Assessment

| Threat Source | Threat Event | Likelihood | Severity | Risk |
|---------------|--------------|:----------:|:--------:|:----:|
| Competitor | Obtain sensitive information via exfiltration | 3 | 3 | 9 |
| Power Outage | Loss of operating procedures | 2 | 3 | 6 |
| Data Tamperer | Alter/Delete critical information | 3 | 3 | 9 |

---

## Approach

I picked these 3 specific threat sources as I believe they could cause the most damage to the company. All are based on stopping sales and operating procedures. A competitor has the opportunity to compete and take away all of the company's potential customers as they too have all the information they need to contact them. A power outage could cause the server to go offline. This would stop sales and all users would be unable to get new customers. This is dependent on whether the server is backed with a generator incase of such events. The last being a data tamperer. This could be a malicious person who decides to delete or edit all of the existing potential customer data, rendering it useless. This again would stop future operating procedures. 

## Remediation Strategy

My strategy for this would be to immediately only allow connections from the company's network or through a VPN, and require authentication (MFA). This would take away a variety of threat sources, including 2 of the ones I have mentioned in the risk assessment. Also accompanying this with principle of least privilege would allow more sensitive information to be locked unless you are a person with the required access. Having regular backups would also give the ability to restore deleted or altered data. As for the power outage, having the server operate on an a backup power supply (UPS) and generator can eliminate this problem. 

