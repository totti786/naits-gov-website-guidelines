---
name: naits-gov-website-guidelines
description: "Applies Syria's official government website guideline (NAITS, الهيئة الوطنية لخدمات تقانة المعلومات, 3rd edition, 2025): hosting, security, visual identity, content, accessibility, SEO, legal pages and procurement. Use when building, auditing or launching a Syrian government (gov.sy) website or platform, preparing for NAITS security testing or accreditation, or writing tender and contract terms for one."
license: MIT
metadata:
  version: "1.0"
---

# NAITS Government Website Guideline (Syria)

Unofficial English summary, not a NAITS publication. The Arabic guide prevails wherever the two differ.

**Source:** *دليل الإجراءات الاسترشادية لتطوير مواقع ومنصات الويب الحكومية*, 3rd edition, National Authority for IT Services (NAITS), announced 2025-11-01.
- Announcement, with the current download link: https://naits.gov.sy/announcements/12
- PDF this skill was checked against: https://naits.gov.sy/storage/media/laws/aldlyl-alastrshady-lttoyr-almoakaa-alhkomy/files/26c24b30-fbb5-48f4-b96b-fbe6de2836cb.pdf (66 pages, SHA-256 `f33810dc7c453ea292c9dea99fc5ef375eefa4cc31fa281ec111527655eacfc1`)

For a formal audit, open the announcement first. If it offers a newer edition, tell the user which rules may have changed.

## Labels

Every rule in the references carries the strength of its Arabic wording:

| Label | Meaning | Arabic wording |
| --- | --- | --- |
| **M** | Must | يجب، يمنع، يشترط، لا يجوز, an instruction addressed to entities (على الجهات…، تلتزم، يتعين), or a list introduced by one of them |
| **S** | Should | ينبغي، يفضل، ينصح، يوصى، يستحسن، من المهم |
| **U** | Unstated: the guide lists it without saying how strong it is | none of the above |

Copy the label into each finding. Report a missed **S** as a recommendation. Report a missed **U** as a gap and say that the guide does not state its strength.

## Audit workflow

1. **Scope.** Record whether the site is public or internal, whether it carries e-transactions (§2.9.2), its domain, where it is hosted and which body owns it. Done when all five are known or listed as open questions.
2. **Check.** Go through every item in [references/checklist.md](references/checklist.md), opening the matching reference for the detail. Done when every item is `pass`, `gap`, `N/A` or `not verifiable`, each with evidence. Hosting location, backups, contracts and staff access can't be seen from outside: ask for proof.
3. **Report.** One line per gap: `[M|S|U] §ref - requirement - evidence - fix - owner - due`. Record each justified deviation with its reason, risk owner and expiry date.
4. **Order the fixes.** Launch blockers, then other **M** gaps by risk, then **U**, then **S**.

When building instead of auditing, read the reference for the part in hand before writing code, then run the checklist before launch.

## Launch blockers

Settle these first, because they stop a launch or are expensive to undo:

- Hosting inside Syria, with Ministry approval for servers the Ministry doesn't own (§2.7.1).
- Accreditation for platforms that carry e-transactions (§2.9.2).
- Six kinds of test by a NAITS-approved body, which holds final launch approval (§3.1.5).
- NAITS security tests done and every finding fixed before acceptance (§2.9.3).
- Registration with the Information Security Center and its written approval (Appendix 2, part 3).

## Where the guide needs interpreting

- **Section numbers:** the guide's contents page and its body disagree from chapter 8 on. This skill cites the headings in the body: §8 content, §9 accessibility and SEO, §10 legal. The contents page numbers these 9, 10 and 11.
- **Internal platforms:** platforms that are internal, run work procedures or are not open to the public are exempt from the content-planning and page-structure rules (note in §7.4, printed p. 39). Every other chapter still applies.
- **OPTIONS, TRACE and DELETE (§2.6.5):** the guide says to disable all three. CORS preflight needs OPTIONS and many REST APIs use DELETE. Disable TRACE, and record a deviation for each of the others you keep.
- **X-XSS-Protection (§2.2.6):** the guide says to enable it, but current browsers have dropped it. Rely on CSP, send `X-XSS-Protection: 0`, and record the deviation.
- **Idle sessions (§2.5.1):** an absolute token lifetime does not meet this rule. The session has to close after a short idle period. The guide gives no number, so agree one with the entity.
- **Static `auth-code` (§2.2.8):** a code shipped inside a public app can be extracted. Add it because the guide asks for it, and protect private data with real authentication.
- **CMS (§7.9.1):** the guide says "advised" and then "must" in the same section. Treat it as **M**.
- **Dark mode:** "preferred" in §7.5.2, "must" in §7.6.4. Treat it as **M**.
- **Ownership line:** header or footer in §6.1.3, both in Appendix 1. Putting it in both satisfies either reading.
- **Government data center:** "preferred" in §2.7.1.6, listed plainly in Appendix 1. Treat it as **S**. Hosting inside Syria is **M**.
- **Accreditation timing (§2.9.2):** the guide wants a platform accredited before the supply or development contract is signed. For a platform that doesn't exist yet, ask NAITS in writing how to apply this.
- **WCAG (§9.1):** the guide names no version or level. Agree one with the entity; WCAG 2.2 AA is a sensible default.
- **Analytics (§9.3.8):** Google Analytics is only an example. Check any tool against the privacy rules in §10.3 and the Personal Data Protection Law.

## References

- [references/security.md](references/security.md): §2.1-2.7. Read for code, APIs, logins, databases, backups, servers, hosting or WAF.
- [references/operations.md](references/operations.md): §2.8-2.9, §3 and §4. Read for incidents, contracts, SLAs, testing, maintenance, moving pages or closing a site.
- [references/design-content.md](references/design-content.md): §5-§10. Read for the homepage, logo and colors, domains, layout, text, accessibility, SEO or legal pages.
- [references/checklist.md](references/checklist.md): both appendices, for audits, tenders and handover.
