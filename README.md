# M57.Biz Digital Forensics Investigation

A digital forensics investigation into a simulated corporate data breach involving the leak of a confidential employee spreadsheet.

I completed this project as part of my BSc in Cyber Security and Digital Forensics at Middlesex University. I acted as lead investigator during the incident-scene stage and contributed to the acquisition, evidence handling, technical analysis and final findings.

**[Read the full case study](./M57_Digital_Forensics_Case_Study.pdf)**

![Preview of the M57.Biz case study](./case-study-preview.png)

---

## The scenario

A confidential spreadsheet containing employee information from the fictional company M57.Biz was discovered outside the organisation. The investigation focused on how the file left the company and whether the evidence pointed to an insider, an external attacker or a compromised account.

---

## What I found

- The spreadsheet appeared in Outlook Sent Items as an attachment at **20 July 2008, 02:28:03 UTC**. This was the strongest evidence of an email-based disclosure.
- The suspicious email used an internal-looking sender identity, but the **Return-Path** referred to an unrelated DreamHost account and the **Reply-To** redirected the response to an external Gmail address. This was consistent with impersonation or phishing.
- ClamAV scanned **26,087 files** and returned **10 detections**, including Trojans, worms and browser-related malware. I treated these as security risks rather than proof that malware caused the leak.
- A USB flash drive was connected at **02:26:18 UTC**, roughly two minutes before the spreadsheet timestamp. The timing was relevant, but no direct file-transfer artefact confirmed that the spreadsheet moved through the device.
- A text file on a separate USB image contained plaintext email credentials, showing poor credential handling and another possible route for account compromise.

**Conclusion:** The most strongly supported explanation was a social-engineering attack through email impersonation. Malware and USB activity were investigated, but the available evidence did not confirm either as the cause.

---

## Tools used

| Tool | Purpose |
|---|---|
| FTK Imager | Forensic acquisition and hash verification |
| FTK | File-system, email, spreadsheet and metadata analysis |
| Autopsy | Independent review of Windows and file-system artefacts |
| ClamAV | Malware scanning across the forensic image |
| Windows Registry | User, device and system-activity analysis |

---

## Standards applied

- **ISO/IEC 27037** - identification, collection, acquisition and preservation of digital evidence
- **ISO/IEC 27041** - assurance that investigation methods are suitable and reliable
- **ISO/IEC 27042** - analysis and interpretation of digital evidence
- **ISO/IEC 27043** - incident investigation and reconstruction
- **ACPO Good Practice Guide for Digital Evidence** - evidence integrity, competent handling and audit trail

---

## My role

- Secured and documented the incident scene.
- Acquired and verified the forensic image using FTK Imager and a hardware write blocker.
- Maintained acquisition and chain-of-custody documentation.
- Led the email header review and spreadsheet artefact examination.
- Contributed to malware, Registry and USB analysis, timeline reconstruction and final findings.

---

## Full case study

The PDF explains the investigation process, evidence timeline, confidence levels, limitations and security recommendations.

**[Open the full investigation report](./M57_Digital_Forensics_Case_Study.pdf)**
