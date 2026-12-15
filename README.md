<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/laurelshield-lockup-dark.png">
    <img src="assets/laurelshield-lockup-light.png" alt="Laurelshield" width="420">
  </picture>
</p>

# Laurelshield PQC Consulting Kit

**The working toolkit behind the Laurelshield [PQC Readiness Program](https://security.laurelshield.com/pqc-readiness.html)**: nine editable templates to find your cryptography, rank the quantum risk, question your vendors, set the rules, manage the work against published deadlines, track exceptions, rehearse an emergency, and brief executives and the board.

Used in Laurelshield engagements for enterprises and public-sector organizations in the United States, Canada and worldwide. Free to use, share and adapt under CC BY 4.0 (see [Attribution and license](#attribution-and-license)).

**Laurelshield Edition v1.0 · December 2026** · [security.laurelshield.com](https://security.laurelshield.com/) · contact@laurelshield.com

---

## What is in the kit

All files are in the [`kits/`](kits/) folder and open in Microsoft Excel, Word and PowerPoint. To work in Google Workspace, upload a file to Google Drive and open it with Google Sheets, Docs or Slides.

| # | Template | What it is for | Where it is used in the program |
|---|---|---|---|
| 1 | [**CBOM Template**](kits/Laurelshield-PQC-Kit-01-CBOM-Template.xlsx) (v1.2) | A living Cryptographic Bill of Materials: 53 fields per cryptographic instance, mapped to CycloneDX, with automatic quantum-vulnerability flags, a CNSA 1.0 interim hardening check, priority scoring and a dashboard | Phase 2: Discover |
| 2 | [**Cryptographic Discovery Coverage Checklist**](kits/Laurelshield-PQC-Kit-02-Cryptographic-Discovery-Coverage-Checklist.xlsx) | Where cryptography hides, the technique that finds it, and what each technique misses | Phase 2: Discover |
| 3 | [**PQC Vendor Briefing Checklist**](kits/Laurelshield-PQC-Kit-03-PQC-Vendor-Briefing-Checklist.xlsx) | 88 questions to send vendors across 18 domains, with what a good answer looks like and a scorecard | Phase 5: Govern and procure |
| 4 | [**PQC Migration Project Plan**](kits/Laurelshield-PQC-Kit-04-PQC-Migration-Project-Plan.xlsx) (v1.1) | 79 tasks in nine phases with timeline, phase gates, RACI, risk register, KPIs, communications plan and budget | Phases 1, 4 and 5 |
| 5 | [**Quantum Risk Assessment and Prioritization Worksheet**](kits/Laurelshield-PQC-Kit-05-Quantum-Risk-Assessment-Prioritization-Worksheet.xlsx) (v1.1) | Scores each system with Mosca's test and a likelihood and impact matrix, checks it against the 2030 and 2031 deadlines, flags interim hardening, and sorts systems into migration waves | Phase 3: Assess and prioritize |
| 6 | [**PQC Exception and Risk Acceptance Register**](kits/Laurelshield-PQC-Kit-06-PQC-Exception-Risk-Acceptance-Register.xlsx) | A register for systems that cannot migrate in time: the reason, the compensating controls, who accepted the risk, the expiry date and the exit plan, with a one-page record for sign-off | Phase 5: Govern and procure |
| 7 | [**PQC Cryptographic Policy and Standard**](kits/Laurelshield-PQC-Kit-07-PQC-Cryptographic-Policy-and-Standard.docx) (v1.2) | A ready-to-adopt policy and technical standard: approved algorithms and parameter sets, legacy and banned lists, hybrid rules, key and certificate lifetimes, migration dates and the exception process | Phase 4: Architect |
| 8 | **Quantum-Break Tabletop Exercise: Operation Shattered Curve** (v1.1): [Facilitator edition](kits/Laurelshield-PQC-Kit-08a-Tabletop-Exercise-Facilitator-Edition.docx) and [Player edition](kits/Laurelshield-PQC-Kit-08b-Tabletop-Exercise-Player-Edition.docx) | A discussion-based exercise that tests how you would respond if 256-bit elliptic curves were broken overnight: 4 modules, 19 injects, 18 decisions, facilitator notes, a scoring rubric and a 90-day roadmap | Phase 6: Rehearse and brief |
| 9 | [**PQC Executive and Board Briefing Deck**](kits/Laurelshield-PQC-Kit-09-PQC-Executive-and-Board-Briefing-Deck.pptx) (v1.2) | A 16-slide deck to win funding and report status: the decisions needed, where you are exposed, the dates, three options, a 90-day plan, six oversight measures and the motion, with speaker notes and sources | Phase 6: Rehearse and brief |

## Suggested order

1. **Project plan**: set the start date, name a sponsor and a migration lead, and confirm which deadlines apply to you.
2. **Cryptographic policy and standard**: adopt the rules early, so every later step has something to measure against.
3. **Discovery checklist**: decide which discovery techniques you will run and who owns each.
4. **CBOM template**: record what discovery finds, one row per algorithm, key, certificate or protocol.
5. **Risk assessment worksheet**: score each system, decide what moves first, and set the migration waves.
6. **Vendor checklist**: send the questions to your critical vendors and score the answers.
7. **Exception register**: record every system that cannot migrate in time, with an approver, an expiry date and an exit plan.
8. **Tabletop exercise**: run it once the inventory and policy exist, to find out whether the plan holds up when the timeline shrinks from years to days. Repeat it every 12 months.
9. **Executive and board briefing deck**: use it first to win funding, filling it with what you know so far, then again each quarter to report progress from the other templates.

The project plan links to the CBOM, discovery checklist, vendor checklist and risk worksheet at the tasks where each one is used. The exception register supports phase 8 of the plan, and the policy sets the algorithms, dates and exception rules the others rely on. The tabletop exercise points back to each template at the module where it closes a gap.

## How to use the templates

1. Open a template from the table above and save your own copy.
2. Each workbook opens on a Read me tab that explains its tabs, which cells to fill in, and its sources. The policy opens with an About section: replace the items in [square brackets] and have legal and compliance review it before you adopt it.
3. The briefing deck is a template for an internal audience and holds no real company data. Replace every item in [square brackets]. Slides 1 to 11 are the live presentation, and slides 12 to 15 are appendix and pre-read. Delete slide 16 (About this template) before you present, and keep the attribution line in your files. If you only have five minutes, present slides 2, 4, 8 and 11.
4. The tabletop exercise scenario is fiction. Keep the **Facilitator edition** with the exercise staff only, and send the **Player edition** to players one week before. Plan for about 4 hours with 8 to 15 players, a facilitator, an evaluator and a timekeeper. A 90 minute executive version is in Appendix D of the facilitator edition. Version 1.1 is a pilot release: run it once with a facilitator who knows your environment and adjust before wide use.

External facts in the deck were checked on 6 December 2026 by the original author. Re-check dates and requirements against the primary documents before each meeting.

## Work with Laurelshield

The kit is free. The value in an engagement is applying it: scoping, discovery, independent scoring, the technical strategy and implementation case, procurement requirements, the tabletop and the board briefing. The **PQC Readiness Program** runs from a one-week executive briefing to a retained program partner, with fixed-scope pricing, written rules of engagement and delivery in the US, Canada and globally.

- Program page: [security.laurelshield.com/pqc-readiness.html](https://security.laurelshield.com/pqc-readiness.html)
- Contact: contact@laurelshield.com · +1 (403) 966-8833 · Calgary, Alberta and Philadelphia, Pennsylvania

## Guidance the kit draws on

Each workbook and document lists its own sources. The main ones are:

- NIST [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final), and [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (transition timeline)
- NSA [CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF), and the NSA advisory [*Immediate Actions to Push Toward Post-Quantum*](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (December 2026)
- US [Executive Order 14412](https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks) and [OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf)
- Mosca and Mulholland, [*A Methodology for Quantum Risk Assessment*](https://globalriskinstitute.org/mp-files/a-methodology-for-quantum-risk-assessment-pdf.pdf/), and the Global Risk Institute [*Quantum Threat Timeline Report*](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/)
- [NIST SP 800-30 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf), *Guide for Conducting Risk Assessments*
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), control CA-5 *Plan of Action and Milestones*, and the [PCI DSS](https://www.pcisecuritystandards.org/document_library/) compensating controls worksheet
- NIST's [statement of 3 December 2026](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) on recent research, [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) (hybrid key agreement for TLS 1.3) and the [CA/Browser Forum certificate lifetime schedule](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)
- The Chrome Security Team's [December 2026 notice](https://blog.google/security/keeping-https-connections-safe-in-chrome/) on CA keys that use ECDSA P-256
- For the tabletop exercise: the [CISA Tabletop Exercise Package](https://www.cisa.gov/resources-tools/resources/ctep-package-documents) documents, [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and the [joint statement by Anthropic and OpenAI](https://www.anthropic.com/news/joint-statement-cryptography) of 5 December 2026
- The [Post-Quantum Cryptography Coalition (PQCC)](https://pqcc.org) *PQC Migration Roadmap*
- NIST NCCoE [*Migration to Post-Quantum Cryptography*](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) project
- ASD's ACSC, CISA and NSA, [*Post-quantum questions to ask your vendors*](https://www.cyber.gov.au/business-government/secure-design/quantum/post-quantum-questions-to-ask-your-vendors)
- OWASP CycloneDX [*Authoritative Guide to CBOM*](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-CBOM-en.pdf)

## Things to know

- These are planning aids, not legal or compliance advice. Check dates and requirements against the primary documents before relying on them.
- Standards and deadlines in this area change. The workbooks reflect research done in November and December 2026.
- Never store key material, passwords or secrets in the workbooks. Record identifiers and locations only.
- Task durations, scoring weights and risk scores are starting assumptions. Adjust them to your organization.

## Attribution and license

**The templates in this kit are the work of Anshu Gupta.** Created by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/) as a work under [Project S (Skills)](https://docs.google.com/presentation/d/1LvQ-neAuVhU2dEkUm3f8KwKn3T94VR9SngJ53Xx52NI/edit?usp=sharing) of [Tejas Cyber Network](https://www.tejascybernetwork.com). Original: [github.com/anshug/pqc-migration-kit](https://github.com/anshug/pqc-migration-kit).

All templates are licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to use, share and adapt them, including commercially, as long as you give attribution.

How to attribute, for example: "CBOM Template by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/), licensed under CC BY 4.0", with a link to the license and a note if you changed it.

**This is an adapted edition.** Laurelshield added its logo, headers, footers, an adaptation notice, this README and [NOTICE.md](NOTICE.md) (the full change list). The substance of the templates is unchanged. Laurelshield's changes are released under the same CC BY 4.0 license. The original author and Tejas Cyber Network have not endorsed this edition or Laurelshield's services.

The **Laurelshield name and logo** are not licensed under CC BY 4.0. If you adapt these files for your own use, remove them first.

Copyright 2026 [Anshu Gupta](https://www.linkedin.com/in/fromanshu/) for the original templates. Adaptations Copyright 2026 Laurelshield. Provided as is, without warranty of any kind.

## Feedback

Found a gap or an error in the Laurelshield edition? Open an issue here or write to contact@laurelshield.com. For the original templates, reach out to the author on [LinkedIn](https://www.linkedin.com/in/fromanshu/).
