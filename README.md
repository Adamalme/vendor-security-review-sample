# Vendor Security Review: Sample Report

> **This is a sample.** The company, the vendors and every finding below are made up to show the format of the report. It is not a real client and not a real review.

**Prepared for:** Harbor Lane Accounting (fictional, 12 staff)

**Prepared by:** Adam Alme, Gaashaan Cyber

**Date:** December 2026


## 1. Summary

Harbor Lane relies on five outside software vendors. Three of them hold or can reach sensitive client data (accounting, payroll and remote support). None of the five has been reviewed before. The biggest gaps are that multi-factor authentication (MFA) is not turned on for every account, and that the payroll vendor shows no public security information.

**Top three actions:**
1. Turn on MFA for all five vendor accounts, starting with accounting, payroll and remote support.
2. Ask the payroll vendor for its security documentation and where it stores data.
3. Limit remote support access so it is switched on only when needed.

## 2. Vendors reviewed

| Vendor (fictional) | What it does | Data it holds or can reach | Risk | Why |
|---|---|---|---|---|
| Example Cloud Accounting | Client books and tax files | Client financial records | **High** | Most sensitive data, bank feeds connected, security report not seen |
| Example Payroll Service | Staff pay and tax forms | Staff personal and tax details | **High** | Highly sensitive data, no public security page found |
| Example Remote Support Tool | IT helper connects to office computers | Can reach every office computer | **High** | Direct access to systems, access not limited by time |
| Example File Sharing | Sends documents to clients | Client documents | **Medium** | Sensitive files, but sharing links can be set to expire |
| Example Newsletter Tool | Sends office news by email | Email addresses only | **Low** | Little sensitive data, no access to systems |

## 3. How each vendor was rated

Each vendor gets a score from 1 to 3 in three areas, and the three numbers are added together.

- **Data sensitivity:** 1 = little sensitive data, 3 = highly sensitive data.
- **Access to your systems:** 1 = none, 3 = direct access to your computers or accounts.
- **Evidence of good security:** 1 = clear public evidence, 3 = nothing found or unclear.

**Total:** 3 to 4 = Low, 5 to 6 = Medium, 7 to 9 = High.

| Vendor | Data | Access | Evidence | Total | Risk |
|---|---|---|---|---|---|
| Example Cloud Accounting | 3 | 2 | 2 | 7 | High |
| Example Payroll Service | 3 | 2 | 3 | 8 | High |
| Example Remote Support Tool | 2 | 3 | 2 | 7 | High |
| Example File Sharing | 2 | 2 | 2 | 6 | Medium |
| Example Newsletter Tool | 1 | 1 | 1 | 3 | Low |

This is a simple scoring method for small businesses. It is a guide for deciding what to look at first, not a precise measurement.

## 4. Priority actions

| Priority | Action | Why it matters |
|---|---|---|
| 1 | Turn on MFA for all five vendor accounts | A stolen password alone then cannot open the account |
| 2 | Ask Example Payroll Service for its security documentation and data location | The vendor holds staff tax details and shows no public security information |
| 3 | Switch on remote support access only during a support session | Permanent access leaves a door open |
| 4 | Keep one list of vendors and review it once a year | New tools get added and old ones are forgotten |
| 5 | Check that each contract says how and when the vendor must tell you about a breach | You can only protect your clients if you hear about a problem quickly |

## 5. Five questions to send each vendor

1. Do you support MFA for all customer accounts?
2. Where is our data stored, and who at your company can access it?
3. Do you have an independent security report or certification, and can you share a summary?
4. How and how quickly will you tell us if our data is affected by a breach?
5. What happens to our data when we stop using your service?

## 6. How this connects to common standards

This type of review supports supplier management requirements in common frameworks. This is a reference list, not a certification or a statement of compliance.

- NIST SP 800-53: SR-6 (supplier assessments and reviews), SA-9 (external system services)
- ISO/IEC 27001:2022: A.5.19 to A.5.22 (supplier relationships)
- SOC 2: CC9.2 (vendor and business partner risk)

## 7. Limits of this sample

- All data in this report is fictional.
- A real review would use public information and answers the vendors give. It would not scan or access any system without written permission.
- This report is not a legal opinion, an audit, or a statement that a business is compliant or secure.

## About the author

Adam Alme is an early-career GRC and security professional. This work comes from lab projects, and there is no client work yet. A related project: [third-party-risk-assessment](https://github.com/Adamalme/third-party-risk-assessment).
