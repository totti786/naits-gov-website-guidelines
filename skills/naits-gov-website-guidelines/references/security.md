# Security and hosting (§2.1-2.7)

Labels: **M** must, **S** should, **U** strength not stated. Item numbers match the guide, so item 10 under §2.6 is cited as §2.6.10.

## General rules (§2.1-2.2)

- **M** Ensure the confidentiality, integrity and availability of online resources.
- **M** Comply with the National Information Security Policy, the law on online communication and cybercrime, the Personal Data Protection Law and the Electronic Transactions Law.

Best practices listed in §2.2, all **M**:

1. **M** Keep the operating system, web server, database and CMS updated.
2. **M** Block direct database access over the internet. Allow it only through the server's internal address.
3. **M** Give each database account the least privilege it needs. Never use one account for more than one database.
4. **M** Follow known vulnerabilities in the software used and patch critical ones immediately.
5. **M** Turn on 2FA for **every** control-panel account, through a trusted authenticator app or by email.
6. **M** Send security headers: a strict content security policy, `X-XSS-Protection` (see the interpretation note in SKILL.md) and `X-Frame-Options`. securityheaders.com is suggested as a checking tool.
7. **M** Protect every form against CSRF with a unique token, verified on the server before the form is processed.
8. APIs used by mobile apps, separate front ends or third parties:
   - **M** Public data: a fixed `auth-code` header, changed with every software release.
   - **M** Private data: authentication sent with each request, such as basic auth, bearer or JWT.
   - **M** Where the environment calls for it: a CORS allowlist of specific origins.

## Data in transit (§2.3)

1. **M** Trusted TLS certificate with the full certificate chain, so browsers show no warnings.
2. **M** TLS 1.2 or later, following the national encryption policy, with modern algorithms such as ECDSA and SHA-256.
3. **M** Encrypted protocols only: HTTPS for the web, SFTP for files.

## Databases (§2.4.1)

1. **M** Hash passwords with Argon2, bcrypt or scrypt plus a salt. Never store plain text or use fast hashes such as MD5 alone. Allow at most 5 login attempts in 5 minutes.
2. **M** Separate the database from the web server, especially on sensitive or high-demand platforms.
3. **M** No direct access over the internet through third-party tools such as phpMyAdmin. Use the hosting control panel or an SSH tunnel.
4. **M** Only the authorized user may read, download or write the database connection file.
5. **M** Use the account in the connection file for that purpose only. No person, program or tool shares it.
6. **M** Keep large files and attachments out of the database, in a dedicated secure path with set permissions.
7. **M** No default accounts or passwords. Use strong, unique ones.
8. **M** Turn on logging and auditing where possible.
9. **M** Distrust all user input: validate and sanitize it before display or use. **S** Use well-known validation libraries.
10. **S** Intrusion detection (Snort, Suricata), a WAF (ModSecurity) and honeypots.
11. **M** Never keep database files or backups where a direct URL can reach them.

## Backups and recovery (§2.4.2)

- **M** Back up all hosted content regularly: databases, web files and folders.

1. **M** Business continuity and disaster recovery plan covering critical data, backup and restore procedures, and responsibilities.
2. **M** Test backups regularly by really restoring them and comparing the result with the original.
3. **S** Follow 3-2-1: three copies, two kinds of media, one off site. **M** Block public access to every backup location. **S** Keep one copy immutable or offline. The 3-2-1-1-0 variant is optional.
4. **M** Encrypt all backups to national and international standards.
5. **M** Test disaster recovery regularly against several scenarios (breach, data loss, ransomware), record the results and update the plan.
6. **M** Monitor backup logs and keep detailed backup and restore records.
7. **S** Automate daily incremental and weekly full backups for sensitive systems, and review the backup policy regularly.

Minimum frequencies are in §3.1.6: two restore tests and one disaster recovery test a year.

## Data in use (§2.5)

1. **M** Prevent sessions staying open long after the user stops. Close them automatically after a short idle period.
2. **S** Keep screens used for administration or data entry out of view of unauthorized people, cameras, windows and doors.

## Web applications (§2.6)

All 35 items are **M**, apart from one **S** inside item 12.

1. **M** Show users no sensitive error or environment details. Keep technical details in internal logs.
2. **M** 2FA for all administrator roles, according to sensitivity, with trusted tools such as Google Authenticator or YubiKey.
3. **M** Slow down guessing of passwords and one-time codes: lock the account temporarily or block the IP after repeated failures.
4. **M** Validate input on both client and server with known libraries, and sanitize it before processing or display.
5. **M** Use POST for data entry such as registration, login and uploads. Disable OPTIONS, TRACE and DELETE (see the interpretation note in SKILL.md).
6. **M** Change all default settings, file and folder names, and login and admin addresses.
7. **M** Turn off unused features, services, libraries and options, including directory listing.
8. **M** Ask for the password again before sensitive actions such as changing a password or paying.
9. **M** Use the latest runtimes, components and libraries at design time, and keep them updated.
10. **M** Uploads: scan, check extensions, filter and rename, store in protected folders outside the web root, and remove execute permission.
11. **M** Never give any file or folder full permissions. Block user access to source and configuration files.
12. **M** Keep archives and backups out of the web root and its subfolders. **S** Keep them off the server.
13. **M** Remove test pages and unneeded files from production.
14. **M** Keep file, folder, upload and code paths out of URLs.
15. **M** Restrict admin login pages to specific IP addresses or a Zero Trust network tied to trusted addresses.
16. **M** Block path traversal requests containing `/..`.
17. **M** Make sure input fields can't run operating system commands.
18. **M** Keep privileged users to a minimum and apply least privilege.
19. **M** Grant permissions by task only.
20. **M** Give each CMS role no more than it needs, especially publishers and managers.
21. **M** Review permissions at least every 6 months. Revoke them as soon as the task ends.
22. **M** Enforce a strict password policy that blocks weak and repeated passwords.
23. **M** Scan site files regularly for malware with server tools.
24. **M** Change admin passwords at least every 3 months. Disable or delete accounts unused for a month.
25. **M** Block download or display of environment and configuration files such as `.env`.
26. **M** Secure APIs with token authentication such as JWT, and make tokens expire.
27. **M** Put a firewall or WAF in front of all sensitive points such as control panels and databases.
28. **M** Use uncommon admin login addresses. Avoid `/admin` and `/login`.
29. **M** CAPTCHA on logins and file uploads.
30. **M** Monitor vulnerabilities continuously, with regular security and penetration tests.
31. **M** Block suspicious IP addresses automatically, based on behavior.
32. **M** Harden file and folder access.
33. **M** Analyze `User-Agent` and limit outside scanning by location or VPN detection, where needed.
34. **M** Apply a Content Security Policy that blocks unauthorized code sources.
35. **M** Send `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` and `Strict-Transport-Security`.

## Hosting (§2.7.1)

1. **M** Host inside Syria only (Council of Ministers circular 15/7944 of 7 June 2012). Get approval from the Ministry of Communications for any server it doesn't own.
2. **M** Sign an SLA and an NDA with the hosting provider.
3. **M** Choose a secure, standards-based hosting plan with physical and logical protection.
4. **S** The provider offers a separate, secure test environment for checks before launch.
5. **M** Entities that host in their own data centers must meet the data center requirements of the national network services body (الهيئة الوطنية لخدمات الشبكة, as the guide names it).
6. **S** Use an approved government data center, such as the National Data Center or the government cloud center.

## Server hardening (§2.7.2)

1. **M** Keep the host system updated (also §2.2.1), after checking that updates don't break the site.
2. **S** Use the latest stable web server release.
3. **M** Review system accounts, especially those created during installation, and keep only the necessary ones.
4. **M** Close unneeded ports and disable services such as SMB and NetBIOS unless they are really needed.
5. **M** Use encrypted protocols such as SSH for system access. Avoid RDP and tools such as AnyDesk. If RDP is required, use it only through a secure VPN.
6. **U** Turn on auditing and logging, and keep logs for at least 6 months. Appendix 1 repeats this.
7. **M** Put the server on a secure network isolated from others.
8. **M** Protect servers physically and limit who may be near them.
9. **M** Run regular stress tests and fix what they show. Use advanced DDoS protection, continuous traffic monitoring and an emergency plan that includes the provider. **S** Simulate DDoS attacks regularly.

## WAF (§2.7.3)

1. **U** The WAF inspects incoming traffic and blocks malicious requests (OWASP Top 10, DDoS, exploit attempts). §2.6.27 makes one mandatory for sensitive points.
2. **M** Review WAF settings and update its rules regularly, especially after any application change.
3. **S** Turn on WAF logging and analyze the logs continuously.

## Geographic restriction (§2.7.4)

1. **U** Access can be limited to chosen regions, and high-risk ones blocked. Appendix 1 says "when needed".
2. **U** Rules can use IP address, country code or network properties, with exceptions.
3. **U** Stated benefits: fewer cross-border attacks and support for digital sovereignty.
4. **S** Limit admin panels and sensitive portals to specific networks inside the country or approved secure channels.
