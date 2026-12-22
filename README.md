# NAITS government website guideline skill

An [Agent Skill](https://agentskills.io) that helps AI agents build, audit and contract Syrian government websites according to the official guideline from the National Authority for IT Services (NAITS), 3rd edition, 2025.

> **Unofficial.** This is an independent English summary. NAITS did not write, review or endorse it. The [Arabic guide](https://naits.gov.sy/announcements/12) prevails, and passing this checklist is not NAITS approval.

Arabic: [بالعربية](#بالعربية)

## Install

```bash
npx skills add totti786/naits-gov-website-guidelines
```

Add `-g` to install it for all your projects. To get later corrections, run `npx skills update naits-gov-website-guidelines`.

## Use

Ask your agent in plain words, in English or Arabic:

- "Audit this site against the NAITS guideline."
- "What is missing before we can launch this ministry site?"
- "Draft the security clauses for a government website tender."

### Example

Asked about a made-up ministry site hosted in Germany, with its admin panel at `/admin` and built by a freelancer, Claude Sonnet answered (shortened):

> **Launch blockers**
> 1. **Hosting in Germany (M, §2.7.1):** move to a host inside Syria, with an SLA and NDA. Servers the ministry doesn't own need Ministry of Communications approval.
> 2. **Testing and approval (M, §2.9.3, §3.1.5):** a NAITS-approved body must run functional, usability, interface, compatibility, performance and security/penetration tests, and give launch approval.
> 3. **Freelancer (M, §2.9.1):** the guide says to contract companies, not individuals.
>
> **Admin panel (all M):** add 2FA to every account (§2.2.5). Move off `/admin` (§2.6.28) and restrict access to trusted IPs or Zero Trust (§2.6.15).

## What it does

- Checks a site against both of the guide's checklists and cites the section behind each finding.
- Marks every rule as **must (M)**, **should (S)** or **strength not stated (U)**, following the Arabic wording.
- Puts first what can block a launch: hosting, accreditation, testing and registration.
- Points out where the guide contradicts itself or conflicts with current web practice.

It can't see hosting contracts, backups or staff access from outside, so it asks you for proof of those.

## Contents

| File | Covers |
| --- | --- |
| [`SKILL.md`](skills/naits-gov-website-guidelines/SKILL.md) | Workflow, labels, launch blockers, points that need interpreting |
| [`security.md`](skills/naits-gov-website-guidelines/references/security.md) | §2.1-2.7: security and hosting |
| [`operations.md`](skills/naits-gov-website-guidelines/references/operations.md) | §2.8-2.9, §3, §4: incidents, contracts, testing, running and closing a site |
| [`design-content.md`](skills/naits-gov-website-guidelines/references/design-content.md) | §5-§10: identity, design, content, accessibility, SEO, legal |
| [`checklist.md`](skills/naits-gov-website-guidelines/references/checklist.md) | Appendices 1 and 2: building, running, contracts, delivery, registration |

## بالعربية

مهارة تساعد وكلاء الذكاء الاصطناعي على بناء المواقع الحكومية السورية وتدقيقها وكتابة عقودها وفق «دليل الإجراءات الاسترشادية لتطوير مواقع ومنصات الويب الحكومية»، الإصدار الثالث، الصادر عن الهيئة الوطنية لخدمات تقانة المعلومات.

ثبّتها بالأمر السابق، ثم اسأل وكيلك مثلًا: «ما الذي ينقص موقع الوزارة قبل إطلاقه بحسب دليل الهيئة؟». يذكر الجواب رقم الفقرة لكل ملاحظة، ويميّز الواجب من المستحسن.

هذا ملخص مستقل بالإنجليزية، لم تكتبه الهيئة ولم تراجعه. والمرجع هو [الدليل العربي](https://naits.gov.sy/announcements/12)، واجتياز القائمة لا يعني موافقة الهيئة.

## Source and corrections

The source is the 3rd edition of *دليل الإجراءات الاسترشادية لتطوير مواقع ومنصات الويب الحكومية*, announced on 1 November 2025. The guide is not included here; download it from [NAITS](https://naits.gov.sy/announcements/12). `SKILL.md` records the exact PDF the summary was checked against.

Found a mistake or a newer edition? [Open an issue](https://github.com/totti786/naits-gov-website-guidelines/issues) with the section number and the Arabic text.

## License

[MIT](LICENSE) for this summary. The guide itself belongs to NAITS.
