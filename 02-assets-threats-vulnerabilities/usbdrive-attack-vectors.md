# Identify the attack vectors of a USB drive

## Scenario

I am part of the security team at Rhetorical Hospital and arrive to work one morning. On the ground of the parking lot, I find a USB stick with the hospital's logo printed on it. There’s no one else around who might have dropped it, so I decide to pick it up out of curiosity.

I bring the USB drive back to my office where the team has virtualization software installed on a workstation. Virtualization software can be used for this very purpose because it’s one of the only ways to safely investigate an unfamiliar USB stick. The  software works by running a simulated instance of the computer on the same workstation. This simulation isn’t connected to other files or networks, so the USB drive can’t affect other systems if it happens to be infected with malicious software.

## Parking lot USB Exercise

| | |
|---|---|
| **Contents** | On the USB drive there is family and dog pictures, a hiring letter, shift schedules, employee budget plan , vacation ideas, a wedding list and a resume. |
| **Attacker Mindset** | The information on the USB stick could be used in a variety of ways. For example, leaking wedding information which could be used to get PII and create phishing emails. Also the shift schedule can help identify who's working and when at the hospital. PII will be on his resume and the attacker can take key information. One of the main issues is the budget plan. The attacker can leak the hospital's budget plan and cause a plethora of issues. Family photos could be deleted or shared online without permission. |
| **Risk Analysis** | Password protect files on the USB to stop unwanted people from accessing files. Cutting all network access on a device if the USB is plugged in that is not verified before being tested. Alert on computer when a USB is plugged in that hasn't been tested. Disable USB connections. Not implementing controls like this can lead to loss and leak of patient data, allowing viruses, ransome ware and key loggers to be used on the hospitals network. |
