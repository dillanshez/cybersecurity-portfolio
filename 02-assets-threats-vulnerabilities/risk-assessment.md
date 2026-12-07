# Score Risks Based on Their Likelihood and Severity

## Project Description


In this scenario I have joined a new cybersecurity team at a commercial bank. The team is conducting a risk assessment of the bank's current operational environment. As part of the assessment, they are creating a risk register to help them focus on securing the most vulnerable risks. I have been asked to evaluate a set of risks that the cybersecurity team has recorded in the risk register. For each risk, I will first determine how likely that risk is to occur. Then, I will determine how severely that risk may impact the bank. Finally, I will calculate a score for the severity of that risk. I will then compare scores across all risks so the team can determine how to prioritize their attention for each risk.

---

## Operational Environment

In this scenario, the team has identified characteristics of the operating environment that could factor into the bank's risk profile:

The bank is located in a coastal area with low crime rates. Many people and systems handle the bank's data—100 on-premise employees and 20 remote employees. The customer base of the bank includes 2,000 individual accounts and 200 commercial accounts. The bank's services are marketed by a professional sports team and ten local businesses in the community. There are strict financial regulations that require the bank to secure their data and funds, like having enough cash available each day to meet Federal Reserve requirements.

---

## Risk Register

**Asset:** Funds

| Risk | Description | Likelihood | Severity | Priority |
|------|-------------|:----------:|:--------:|:--------:|
| Business email compromise | An employee is tricked into sharing confidential information. | 3 | 2 | 6 |
| Compromised user database | Customer data is poorly encrypted. | 2 | 3 | 6 |
| Financial records leak | A database server of backed up data is publicly accessible. | 3 | 3 | 9 |
| Theft | The bank's safe is left unlocked. | 1 | 3 | 3 |
| Supply chain attack | Delivery delays due to natural disasters. | 1 | 3 | 3 |

### Notes

As there are 120 employees, including 20 remote, lots of people could be phished and remote access is harder to secure. There are 2200 customer accounts. Therefore, there is lots of customer 
data to target and exploit. With marketing partners there are more third parties so the supply-chain risk increases. A leak of data means heavy fines can be given on top of the damages as banks have very strict regulations.

---

## Risk Matrix

**Risk = Likelihood × Severity**

| Likelihood ↓ / Severity → | Low (1) | Moderate (2) | Catastrophic (3) |
|---------------------------|:-------:|:------------:|:----------------:|
| **Certain (3)** | 3 | 6 | 9 |
| **Likely (2)** | 2 | 4 | 6 |
| **Rare (1)** | 1 | 2 | 3 |

- **1–2:** Low priority
- **3–4:** Medium priority
- **6–9:** High priority

---

## Summary

The financial record leak has the highest priority. This could be detrimental to the company and they will be imposed with heavy fines. 