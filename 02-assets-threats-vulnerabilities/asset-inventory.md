# Classify Assets Connected to a Home Network

## Project Description

In this scenario I am operating a small business from home and I must create an inventory of my network devices. This will help to determine which ones contain sensitive information that require extra protection. I will list the important characteristics of each device and then assign each device a level of sensitivity based on how important it is to protect.

Asset management is important as you cannot reliably protect systems, data and devices that you don't know exist. Maintaining an up-to-date inventory gives security teams the visibility to prioritise risks and respond quickly when issues occur.

---

## Asset Inventory

| Asset | Network access | Owner | Location | Notes | Sensitivity |
|-------|----------------|-------|----------|-------|-------------|
| Network router | Continuous | Internet service provider (ISP) | On-premises | Has a 2.4 GHz and 5 GHz connection. All devices on the home network connect to the 5 GHz frequency. | Confidential |
| Desktop | Occasional | Homeowner | On-premises | Contains private information, like photos. | Restricted |
| Guest smartphone | Occasional | Friend | On and Off-premises | Connects to my home network. Not managed by me, so its security is unknown. | Internal-only |
| Work smartphone | Continuous | Homeowner | On and Off-premises | Stores client data and leaves the house daily, so it is at higher risk of loss or theft. Protected with a PIN and biometrics. | Restricted |
| Smart TV | Continuous | Homeowner | On-premises | Connects over Wi-Fi with streaming accounts logged in. Holds no business data, but may not receive regular security updates. | Internal-only |
| Games console | Continuous | Homeowner | On-premises | Has saved payment card details linked to the account. A compromise could lead to unauthorised purchases. | Confidential |

---

## Categories

| Category | Access designation |
|----------|--------------------|
| Restricted | Need-to-know |
| Confidential | Limited to specific users |
| Internal-only | Users on-premises |
| Public | Anyone |

---

## Summary

I created an inventory of six devices on my home network and classified each one by how much damage a compromise could cause. The work smartphone and desktop were classified as Restricted because they hold client data and private information, while the games console and router were Confidential due to stored payment details and control over network access. This classification shows where to focus protection first, such as strong authentication and encryption on the most sensitive devices.