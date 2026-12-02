<div align="center">

![Mediroza Penetration Testing Capstone](https://capsule-render.vercel.app/api?type=waving&color=0:042755,100:007C91&height=180&section=header&text=Mediroza%20Capstone%20Project&fontSize=36&fontColor=FFFFFF)

### Black-Box Web Application Security Assessment

![Networkwalks Batch B084](https://img.shields.io/badge/Networkwalks-Batch%20B082-042755?style=for-the-badge)
![Week 4 Capstone](https://img.shields.io/badge/Week%204-Capstone-007C91?style=for-the-badge)
![Black-Box Assessment](https://img.shields.io/badge/Assessment-Black%20Box-6251A3?style=for-the-badge)

**Prepared by Ndidiamaka Okorie**

</div>

## Project Overview

This Week 4 capstone for the Networkwalks Cybersecurity Internship focuses on assessing the Mediroza web application in a training environment. The project covers authentication, access to confidential documents, and backup security. Its goal is to explain the impact of verified weaknesses and recommend practical fixes.

## Assessment Objectives

- Review authentication and access controls for restricted resources.
- Assess how confidential documents and application backups are protected.
- Document verified findings with redacted evidence and prioritize recommended fixes by severity.

## Security Review and Remediation

| Area | Risk to assess | Recommended fix |
| --- | --- | --- |
| Login responses | Different error messages may reveal whether an account exists. | Use a consistent response for failed login attempts. |
| Database queries | Unsafe handling of login inputs may undermine authentication. | Use parameterized queries and limit database account privileges. |
| Document access | Missing permission checks may expose confidential reports. | Check authorization on the server for every document request. |
| Document protection | Weak passwords may leave exported files vulnerable. | Use controlled document delivery and strong, unique passwords where needed. |
| Document metadata | Exported files may contain internal comments or sensitive information. | Remove unnecessary metadata and review documents before release. |
| Backup storage | Publicly accessible backups may expose application data. | Keep backups in private storage with restricted access. |
| Backup contents | Unprotected backups may expose confidential records. | Encrypt backups and review access logs if exposure is suspected. |

## Findings and Evidence

## Findings and Evidence

| ID | Finding | Severity | Potential impact | Recommended fix | My verification |
| --- | --- | --- | --- | --- | --- |
| F-01 | Username enumeration | 🟡 Medium | Different login error messages can disclose whether an account exists. | Return the same message for all failed login attempts. | Pending |
| F-02 | SQL injection in the login flow | 🔴 Critical | Unsafe database queries can allow unauthorized access to the application. | Use parameterized queries and restrict database account privileges. | Pending |
| F-03 | Insufficient access controls on patient reports | 🟠 High | Confidential reports could be accessed by users without permission to view them. | Verify permissions on every document request and store reports outside the public web directory. | Pending |
| F-04 | Weak passwords on protected PDFs | 🟠 High | Anyone who obtains a copy of a weakly protected PDF could gain access to its contents. | Deliver reports through an authenticated portal and use strong, unique passwords where PDF protection is required. | Pending |
| F-05 | Sensitive information in PDF metadata | 🟡 Medium | Exported reports can disclose internal notes or system details through their metadata. | Remove unnecessary metadata and inspect exported files before distribution. | Pending |
| F-06 | Public exposure of a database backup | 🔴 Critical | A backup stored in a publicly accessible directory can expose application data. | Remove backups from public storage, disable directory listing, and restrict backup access. | Pending |
| F-07 | Sensitive records stored in plaintext in a backup | 🔴 Critical | Exposure of the backup can disclose confidential staff and shareholder records. | Encrypt backups, restrict access to decryption keys, and review logs for evidence of exposure. | Pending |

*Source: Public Mediroza capstone write-up by Okorie Ndidiamaka. Severity ratings reflect the reference assessment.*

## Key Takeaways

- Authentication and document-level permissions both help protect confidential records.
- Exported documents can contain sensitive metadata that is invisible in the normal reading view.
- Backup security depends on where backups are stored, how they are protected, and who can access them.

## Acknowledgments

- **Training provider:** Networkwalks
- **Reference:** Okorie Ndidiamaka, author of the public Mediroza capstone write-up.
