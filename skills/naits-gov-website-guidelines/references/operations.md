# Incidents, contracts, development and operation (§2.8-2.9, §3, §4)

Labels: **M** must, **S** should, **U** strength not stated. Item numbers match the guide.

## Incidents and duties (§2.8)

1. **M** Report any emergency, breach or attack to the NAITS Information Security Center within 72 hours of discovering it. Channels: `infosec@naits.gov.sy`, fax, or phone 0113937032 from 09:00 to 16:00.
2. **M** After a breach, keep a copy of the compromised site as evidence before restoring a clean backup.
3. **M** Set aside a yearly budget for fixing vulnerabilities that NAITS scans find.
4. **M** Fix every vulnerability NAITS reports, and cooperate fully with its tests and emergency response.
5. **M** Provide qualified staff and continuous training for those who manage and publish on the site, starting before launch.
6. **M** Security review and penetration test by a NAITS-approved body at least once a year, and after any major change or new service. Record findings and fixes.
7. **M** Revoke all access immediately when someone leaves, for any reason.
8. **M** Name an official contact for security incidents and urgent faults, with email, phone and phone hours. Publish it on the contact page or in the site header.

Sample notice from §2.8.8, which includes the Center's own contact details:

> في حال اكتشاف أي ثغرة أمنية أو تعرض الموقع لهجوم أو عطل، يرجى التواصل فوراً مع مركز أمن المعلومات عبر البريد الإلكتروني infosec@naits.gov.sy أو رقم الهاتف 0113937032 من التاسعة صباحاً حتى الرابعة مساءً

Confirm the details with NAITS before publishing, and keep them in the site's settings so they can be updated.

## Contracts (§2.9)

1. **M** Contract experienced, reputable companies, public or private. Avoid individual freelancers.
2. **M** A platform with e-transactions must hold NAITS accreditation before the supply or development contract is signed.
3. **M** Don't accept the site, platform or app before NAITS security tests. The developer fixes every vulnerability found.
4. **M** The developer delivers the full unencrypted source code and a complete guide to the site's structure, management, updating and development, and signs an NDA.
5. **M** The developer hands over every account used in development. The entity changes the passwords at once and stores them securely.
6. **M** When the technical team changes or a contract ends: hand over all accounts, passwords and recent copies of the databases and source code, change all passwords at once, limit access to authorized people and document the handover officially.
7. **M** A clear clause obliges the developer to fix vulnerabilities found during the warranty or support period.
8. **S** A clause sets out how the parties cooperate with NAITS on accreditation, security testing, source code delivery and vulnerabilities.

**SLA contents (U):** uptime, delivery time, emergency response time, resolution and update time, and corrective actions and penalties for missed targets.

## Building the site (§3.1)

- **M** Goals (§3.1.1): expected results for the public, funding for running and maintenance, expected design quality.
- **M** Requirements (§3.1.2): beneficiaries, resources, who provides them, and the timeline.
- **M** Planning (§3.1.3): structure, supervision team, funding and marketing, technical, functional and non-functional specifications, and domain reservation.
- Design and build (§3.1.4):
  1. **M** Professional interface that follows the guide's design chapter.
  2. **S** Code that follows standards and secure-by-design principles, and is easy to read and maintain.
  3. **S** Common platforms such as .NET, PHP or Java.
  4. **M** The government entity owns the full source code, databases and technical documents.
- **M** Minimum tests (§3.1.5): functions, usability, interface, compatibility, performance, and security with penetration testing. A trusted body approved by NAITS runs them all and holds final launch approval.

## Maintenance and quality (§3.1.6)

All **M**:

- Check links regularly, review site statistics and monitor the site's email.
- Confirm that disaster recovery plans are ready.
- Train the content team continuously, and evaluate the site regularly as a project.
- Keep the hosting environment ready and renew it when needed.
- Monitor availability from outside the servers and network.
- Back up regularly and test restoring **at least twice a year**.
- Test the disaster recovery plan **at least once a year**, and update it after major changes.
- Monitor attacks continuously with real-time tools.
- Assess vulnerabilities **at least monthly**, with analytical reports.

## Running the site (§4)

- **M** Set the site's goals and review them regularly.
- **M** Provide enough people, technology and money to keep it running well.
- **M** Provide the services and information that beneficiaries need.
- **M** Review usability, content and services regularly, using performance indicators.

**Operating plan (§4.1-4.2)**
- **M** Cover online services, finances, risk, information management and, where needed, marketing.
- **S** State when the plan is reviewed, with clear dates for applying and updating it.
- **M** Each review compares expected benefits with results, plans for surprises such as extra costs or staff changes, looks for service improvements, reviews service fees and adjusts content.
- **U** Plan reviews also cover activity on the site, changes to the site, data storage and retrieval, hardware and software updates, and training for new staff.

**Feedback and self-audit (§4.3)**
- **M** Give users a way to send feedback. A named employee replies within 72 hours (§4.3.1).
- **S** Audit the site internally: reported problems, reliability and use, accuracy and completeness, compliance with policy (§4.3.2).

**Keeping information sound (§4.4.1)**
1. **M** Check published information regularly and update it.
2. **M** Remove sections that are no longer useful, following archiving rules. Never remove or move a page without a link from the old address to the new or archived one.
3. **M** Check that external links still work and that their content is still suitable. **S** Use automatic link checking.
4. **M** Keep any promise made to users about new information or services.

## Closing a site (§4.4.2)

**M** Review sites regularly, and close one that:
- serves no defined government purpose,
- was built for a project or strategy that has ended, or
- belonged to a finished campaign, especially if traffic shows it wasn't used.

When closing:
1. **M** Archive the content properly.
2. **U** Delete or disable all admin accounts and permissions.
3. **U** Archive official correspondence and content securely, leaving no active account or unauthorized way in.
4. **U** Keep a full copy, including the database and all files, in the entity's archive system.
5. **U** Include the procedures and metadata needed to rebuild the site later.
6. **M** If the archive stays online, say that it is no longer updated, give the archive date and state that it is for reference only.
7. **U** Revoke certificates, delete the domain, remove databases and update firewall settings.
8. **U** Update the entity's records and make sure the content can be retrieved for official requests.
