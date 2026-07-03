
## Step 1 — Identity Security Posture Summary


### Identity Security Posture Summary

The `lab.local` identity environment was assessed across authentication, authorization, governance, service identity, and monitoring controls. 
The environment is centered on a Windows Server 2019 Domain Controller, `WIN-IFT0OS1BH7T.lab.local` (`192.168.56.100`), operating as the 
Tier Zero identity core for Active Directory, Kerberos, and LDAP services.

Authentication resilience was validated through domain connectivity and centralized Windows Security telemetry. Successful logon activity and 
Kerberos authentication events were available in Splunk through Event IDs 4624, 4768, and 4769, enabling authentication activity to be searched 
and investigated centrally.

Privilege governance was reviewed through Active Directory group membership. The `Domain Admins` group contained only the designated 
`Administrator` account, reducing unnecessary directory-level administrative exposure. The Domain Controller was also validated within the 
**Domain Controllers** organizational unit, establishing a documented Tier Zero trust boundary.

Password, account lockout, and Kerberos policies were reviewed through the Default Domain Policy. These settings were documented as 
the current baseline rather than represented as newly hardened 
controls. Advanced Audit Policy subcategories were not explicitly configured in the reviewed policy, which remains a visibility and 
governance maturity gap despite the availability of core identity telemetry in Splunk.

Service-account governance was assessed through Active Directory review and Kerberos service-ticket visibility. 
No dedicated custom domain service accounts were identified in the lab scope. The built-in `krbtgt` 
account was recognized as a Tier Zero service identity, while managed service accounts, explicit encryption-type governance, and 
formal service-account lifecycle controls remain future maturity improvements.

Overall, the environment demonstrates a functional IAM baseline with constrained privileged membership, observable authentication activity, 
centralized SIEM visibility, and documented identity trust boundaries. Remaining work is primarily maturity-focused: explicit advanced 
audit policy configuration, standard-user validation using governed test credentials, formal service-account governance, and deeper privilege-path analysis.

---

## Step 3 — Attack Surface Interpretation


### Identity Attack Surface Interpretation

The identity attack surface was evaluated from the perspective of common Active Directory attack paths: credential compromise, excessive privilege, 
Kerberos abuse, weak audit coverage, and unmanaged service identities.

The most sensitive asset is the Domain Controller, which operates as the Tier Zero identity core. Compromise of the Domain Controller or the 
`lab\administrator` account would create a high-impact risk because these assets control directory authentication, Kerberos ticketing, and privileged 
authorization across the environment. The constrained `Domain Admins` membership reduces the number of direct Tier Zero access paths, 
but it also concentrates administrative risk in a single highly privileged identity.

Password-guessing and authentication-abuse attempts remain relevant risks where account lockout and password-policy settings have only been 
baselined rather than deliberately hardened during this task. Centralized Splunk visibility for successful logons and Kerberos events improves 
detection and investigation capability, but it does not replace preventive identity controls.

Kerberos ticket activity is observable through Event IDs 4768 and 4769. This provides a foundation for investigating authentication anomalies 
and service-ticket activity. However, the environment has not yet implemented advanced controls such as managed service accounts, explicit 
Kerberos encryption-type enforcement, or dedicated detection logic for suspicious ticket behavior. These remain areas for future identity-security maturity.

The review also identified an audit-governance gap: Advanced Audit Policy subcategories were not explicitly configured in the reviewed Default 
Domain Policy. Existing Windows Security events are available in Splunk, but explicit audit-policy configuration would improve consistency, 
coverage, and defensibility of identity monitoring.

No custom domain service-account sprawl was identified in the lab environment, reducing the immediate exposure associated with unmanaged 
non-human identities. The built-in `krbtgt` account remains a critical Tier Zero identity and should be governed through protected lifecycle 
procedures in a mature production environment.

The resulting posture is best described as **operationally observable with targeted governance maturity gaps**. The environment supports 
identity-based investigation and centralized monitoring today, while the next improvements should focus on explicit audit-policy configuration, 
governed standard-user testing, service-account lifecycle controls, and graph-based privilege-path analysis.
