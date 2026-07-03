# Task 10 — IAM & Identity Resilience Engineering

## Objective

Validate enterprise identity controls across the `lab.local` Active Directory environment, assess privilege boundaries, review identity governance posture, and confirm centralized identity monitoring through Splunk.

## Environment

| Component           | Role                                                         | Address / Context                              |
| ------------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| Windows Server 2019 | Active Directory Domain Controller / Tier Zero identity core | `WIN-IFT0OS1BH7T.lab.local` — `192.168.56.100` |
| Windows 10 Client   | Domain-joined endpoint / authentication consumer             | Lab client                                     |
| pfSense             | Lab network gateway                                          | `192.168.56.254`                               |
| Splunk Enterprise   | Centralized identity telemetry and investigation             | Kali bare-metal workstation                    |
| Winlogbeat          | Windows event forwarding                                     | Domain Controller telemetry source             |

## Identity Architecture

```text
Windows 10 Client
        │
        ▼
pfSense Gateway — 192.168.56.254
        │
        ▼
Windows Server 2019 Domain Controller — 192.168.56.100
Active Directory • Kerberos • LDAP • Tier Zero
        │
        ▼
Windows Security Event Logs
        │
        ▼
Winlogbeat
        │
        ▼
Splunk Enterprise
Authentication Monitoring • Privilege Review • Investigation
```

## Phase 1 — Active Directory Security Baseline

The Active Directory environment was baselined using domain and forest discovery, Active Directory Users and Computers, and functional-level review.

Validated baseline:

* Domain: `lab.local`
* Domain Controller: `WIN-IFT0OS1BH7T.lab.local`
* Domain Controller address: `192.168.56.100`
* Domain functional level: Windows Server 2016 domain mode
* Forest functional level: Windows Server 2016 forest mode
* Administrative context: `lab\administrator`
* Domain Controller classified as a Tier Zero asset

## Phase 2 — Authentication and Policy Baseline

The Default Domain Policy was reviewed to establish the current authentication and identity-control baseline.

Reviewed controls:

* Password Policy
* Account Lockout Policy
* Kerberos Policy
* Advanced Audit Policy configuration

Password, lockout, and Kerberos settings were documented as baseline controls. They were not represented as newly hardened settings during this task.

Advanced Audit Policy subcategories for Account Logon, Account Management, Logon/Logoff, Privilege Use, Directory Service Access, and Policy Change were not explicitly configured in the reviewed Default Domain Policy. This was recorded as a governance and monitoring maturity gap.

## Phase 3 — Identity Governance and Privileged Access Review

Privileged Active Directory groups were reviewed to establish the least-privilege baseline.

| Privileged Control       | Validation Result                                                                                  | Governance Outcome                                |
| ------------------------ | -------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Domain Admins membership | Only `Administrator` present                                                                       | Directory-level administrative access constrained |
| Domain Controllers OU    | Domain Controller located in dedicated OU                                                          | Tier Zero trust boundary documented               |
| Built-in Administrator   | Used as designated lab administrative identity                                                     | Privileged identity identified for governance     |
| Guest account            | Reviewed during baseline                                                                           | Unauthorized guest access assessed                |
| Privileged group review  | Domain Admins, Enterprise Admins, Administrators, Account Operators, and Backup Operators reviewed | Administrative boundaries documented              |

## Phase 4 — Privilege Boundary Validation

The administrative boundary between the Windows 10 client and the Domain Controller was reviewed through local administrator membership, domain authentication context, and Splunk identity telemetry.

The available interactive client session used `lab\administrator`. Standard-user interactive validation was deferred because existing standard-user credentials were unavailable during the assessment window.

This limitation was documented rather than bypassed through guessed credentials or ungoverned account changes.

## Phase 5 — Service Account Governance

No dedicated custom domain service accounts were identified in the current lab scope. The review focused on built-in service identities and Kerberos service-ticket visibility.

| Control Area                       | Current State                              | Residual Risk                |
| ---------------------------------- | ------------------------------------------ | ---------------------------- |
| Dedicated domain service accounts  | None identified                            | Low within current lab scope |
| `krbtgt` identity                  | Present and treated as Tier Zero           | Medium                       |
| Kerberos service-ticket monitoring | Event ID 4769 visible in Splunk            | Low–Medium                   |
| Managed service accounts           | Not implemented                            | Medium                       |
| Kerberos encryption governance     | Baseline reviewed; not separately enforced | Medium                       |

## Phase 6 — Identity Architecture Validation

The identity architecture was validated across the client, network gateway, Domain Controller, Windows event logging, Winlogbeat, and Splunk.

Authentication and Kerberos telemetry was centrally searchable through Splunk using:

```spl
index=main host=WIN-IFT0OS1BH7T (EventCode=4624 OR EventCode=4768 OR EventCode=4769)
| table _time EventCode user src_ip host
| sort - _time
```

The following identity events were observed and used as evidence:

* Event ID 4624 — Successful logon
* Event ID 4768 — Kerberos Authentication Service ticket request
* Event ID 4769 — Kerberos service-ticket request

## Identity Security Posture Summary

The `lab.local` identity environment was assessed across authentication, authorization, governance, service identity, and monitoring controls. The environment is centered on a Windows Server 2019 Domain Controller, `WIN-IFT0OS1BH7T.lab.local` (`192.168.56.100`), operating as the Tier Zero identity core for Active Directory, Kerberos, and LDAP services.

Authentication resilience was validated through domain connectivity and centralized Windows Security telemetry. Successful logon activity and Kerberos authentication events were available in Splunk through Event IDs 4624, 4768, and 4769, enabling authentication activity to be searched and investigated centrally.

Privilege governance was reviewed through Active Directory group membership. The `Domain Admins` group contained only the designated `Administrator` account, reducing unnecessary directory-level administrative exposure. The Domain Controller was also validated within the Domain Controllers organizational unit, establishing a documented Tier Zero trust boundary.

Password, account lockout, and Kerberos policies were reviewed through the Default Domain Policy. These settings were documented as the current baseline rather than represented as newly hardened controls. Advanced Audit Policy subcategories were not explicitly configured in the reviewed policy, which remains a visibility and governance maturity gap despite the availability of core identity telemetry in Splunk.

Service-account governance was assessed through Active Directory review and Kerberos service-ticket visibility. No dedicated custom domain service accounts were identified in the lab scope. The built-in `krbtgt` account was recognized as a Tier Zero service identity, while managed service accounts, explicit encryption-type governance, and formal service-account lifecycle controls remain future maturity improvements.

Overall, the environment demonstrates a functional IAM baseline with constrained privileged membership, observable authentication activity, centralized SIEM visibility, and documented identity trust boundaries. Remaining work is primarily maturity-focused: explicit advanced audit policy configuration, standard-user validation using governed test credentials, formal service-account governance, and deeper privilege-path analysis.

## Security Control Effectiveness Review

| Control                            | Status              | Reason                                                                        |
| ---------------------------------- | ------------------- | ----------------------------------------------------------------------------- |
| Domain logon monitoring            | Effective           | Successful logon events were observable in Splunk                             |
| Kerberos authentication monitoring | Effective           | Event IDs 4768 and 4769 were searchable in Splunk                             |
| Password policy                    | Baseline reviewed   | Policy was documented but not tuned during this task                          |
| Domain Admin restriction           | Effective           | Only the designated Administrator account was present                         |
| Tier Zero separation               | Effective           | Domain Controller and privileged groups were documented as Tier Zero          |
| Security event collection          | Effective           | Windows telemetry was centralized in Splunk                                   |
| Advanced Audit Policy GPO          | Needs improvement   | Relevant subcategories were not explicitly configured                         |
| Service-account governance         | Partially effective | No custom service-account sprawl, but lifecycle controls were not implemented |
| Identity lifecycle management      | Needs improvement   | Formal provisioning, review, and deprovisioning workflow not implemented      |

## Identity Attack Surface Interpretation

The identity attack surface was evaluated from the perspective of common Active Directory attack paths: credential compromise, excessive privilege, Kerberos abuse, weak audit coverage, and unmanaged service identities.

The most sensitive asset is the Domain Controller, which operates as the Tier Zero identity core. Compromise of the Domain Controller or the `lab\administrator` account would create a high-impact risk because these assets control directory authentication, Kerberos ticketing, and privileged authorization across the environment. The constrained `Domain Admins` membership reduces the number of direct Tier Zero access paths, but it also concentrates administrative risk in a single highly privileged identity.

Password-guessing and authentication-abuse attempts remain relevant risks where account lockout and password-policy settings have only been baselined rather than deliberately hardened during this task. Centralized Splunk visibility for successful logons and Kerberos events improves detection and investigation capability, but it does not replace preventive identity controls.

Kerberos ticket activity is observable through Event IDs 4768 and 4769. This provides a foundation for investigating authentication anomalies and service-ticket activity. However, the environment has not yet implemented advanced controls such as managed service accounts, explicit Kerberos encryption-type enforcement, or dedicated detection logic for suspicious ticket behavior. These remain areas for future identity-security maturity.

The review also identified an audit-governance gap: Advanced Audit Policy subcategories were not explicitly configured in the reviewed Default Domain Policy. Existing Windows Security events are available in Splunk, but explicit audit-policy configuration would improve consistency, coverage, and defensibility of identity monitoring.

No custom domain service-account sprawl was identified in the lab environment, reducing the immediate exposure associated with unmanaged non-human identities. The built-in `krbtgt` account remains a critical Tier Zero identity and should be governed through protected lifecycle procedures in a mature production environment.

The resulting posture is best described as **operationally observable with targeted governance maturity gaps**. The environment supports identity-based investigation and centralized monitoring today, while the next improvements should focus on explicit audit-policy configuration, governed standard-user testing, service-account lifecycle controls, and graph-based privilege-path analysis.

## Residual Risk Summary

| Area               | Risk Level | Explanation                                                                                   |
| ------------------ | ---------- | --------------------------------------------------------------------------------------------- |
| Authentication     | Low–Medium | Centralized visibility exists; password and lockout controls were baselined rather than tuned |
| Privileged Access  | Low        | Domain Admins membership was limited to the designated Administrator account                  |
| Monitoring         | Medium     | Advanced Audit Policy subcategories were not explicitly configured                            |
| Service Identity   | Medium     | No custom service-account sprawl, but managed service-account governance is not implemented   |
| Identity Detection | Low–Medium | Core authentication and Kerberos telemetry is searchable in Splunk                            |

## Identity Resilience Outcome

The enterprise identity environment demonstrates a functional IAM baseline with clearly separated privilege boundaries, observable authentication events, and centralized security telemetry. While advanced audit policy configuration and service-account governance remain areas for future maturity improvements, the current architecture provides sufficient visibility for identity-based detection, investigation, and forensic analysis through Splunk.

## Evidence

* Domain Controller and AD functional baseline
* Active Directory Users and Computers domain structure
* Domain Admins membership review
* Password Policy baseline
* Account Lockout Policy baseline
* Kerberos Policy baseline
* Advanced Audit Policy baseline
* Windows 10 client domain connectivity
* Splunk Event ID 4624 evidence
* Splunk Event ID 4768 evidence
* Splunk Event ID 4769 evidence
* Security control effectiveness matrix
* Residual risk matrix

## Future Maturity Improvements

* Explicit Advanced Audit Policy configuration through domain GPO
* Governed standard-user test account for repeatable privilege-boundary validation
* Managed service accounts and documented service-account lifecycle management
* Kerberos encryption-type governance
* Dedicated detections for suspicious Kerberos activity
* Graph-based privilege-path analysis using BloodHound
* Formal privileged-access review cadence


---

# 💻 Tech Stack

<div align="center">

![Windows Server 2019](https://img.shields.io/badge/Windows_Server_2019-0078D4?style=for-the-badge\&logo=windows\&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge\&logo=microsoft\&logoColor=white)
![Windows 10](https://img.shields.io/badge/Windows_10-0078D4?style=for-the-badge\&logo=windows\&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge\&logo=powershell\&logoColor=white)
![Group Policy](https://img.shields.io/badge/Group_Policy-005A9C?style=for-the-badge\&logo=microsoft\&logoColor=white)

![Kerberos](https://img.shields.io/badge/Kerberos-005A9C?style=for-the-badge)
![LDAP](https://img.shields.io/badge/LDAP-006699?style=for-the-badge)
![Windows Security Logs](https://img.shields.io/badge/Windows_Security_Logs-008000?style=for-the-badge)
![Winlogbeat](https://img.shields.io/badge/Winlogbeat-005571?style=for-the-badge\&logo=elastic\&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge\&logo=splunk\&logoColor=white)

![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge\&logo=kalilinux\&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-4B275F?style=for-the-badge)
![Tier Zero](https://img.shields.io/badge/Tier_Zero-8B0000?style=for-the-badge)
![Least Privilege](https://img.shields.io/badge/Least_Privilege-0A9396?style=for-the-badge)
![Identity Resilience](https://img.shields.io/badge/Identity_Resilience-6A0DAD?style=for-the-badge)
![SIEM Monitoring](https://img.shields.io/badge/SIEM_Monitoring-CC0000?style=for-the-badge)

</div>

---

# 📊 GitHub Analytics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=solomonhenry-afk&show_icons=true&theme=chartreuse-dark&hide_border=true"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=solomonhenry-afk&theme=chartreuse-dark&hide_border=true"/>

</div>

<br>

<div align="center">

<img width="80%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=solomonhenry-afk&theme=github_dark"/>

</div>

---

# 📈 Repository Visitors

<div align="center">

![](https://komarev.com/ghpvc/?username=solomonhenry-afk\&style=for-the-badge\&color=brightgreen)

</div>

---

#  Author

## BASSEY SOLOMON HENRY

**Cybersecurity Engineer | SOC Analyst | Detection Engineer | Purple Team | Active Directory Security | Detection Engineering | SIEM | Enterprise Security**

Passionate about building enterprise-scale security laboratories that simulate real-world attack chains, validate defensive controls, strengthen detection engineering capabilities, and bridge offensive security with enterprise defense through hands-on Purple Team operations.

---

# 🤝 Connect With Me

<div align="center">

 **LinkedIn**

https://www.linkedin.com/in/bassey-solomon-henry/

🌐 **GitHub**

https://github.com/solomonhenry-afk/Bassey-Solomon-Henry

📧 **Email**

[solomon_henry111@outlook.com]

</div>

---

#  Personal Philosophy

> **The enterprise identity environment demonstrates a functional Identity and Access Management (IAM) baseline with clearly separated privilege boundaries, observable authentication events, and centralized security telemetry. While advanced audit policy configuration and service account governance remain areas for future maturity improvements, the current architecture provides sufficient visibility for identity-based detection, investigation, and forensic analysis through Splunk"**

### — Solomon Henry

---

<div align="center">

##  Enterprise Security Evolution

*Building modern cybersecurity expertise through enterprise attack simulation, Active Directory security, Detection Engineering, Purple Team validation, Threat Hunting, Digital Forensics, and Security Automation.*

**Enterprise Security Evolution is a multi-domain cybersecurity engineering portfolio documenting the design, execution, validation, and detection of enterprise attack simulations across Active Directory, Detection Engineering, Purple Team Operations, Cloud Security, Threat Hunting, Digital Forensics, and Security Automation. Each domain builds on the previous one to reflect how modern enterprise security teams defend real-world environments.**

 **If you found this project valuable, consider starring the repository and following my cybersecurity journey.**

</div>
