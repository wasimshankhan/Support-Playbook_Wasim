# Documentation Standards

**Owner:** Product Support Manager · **Review:** Quarterly and after material change

## Required content

Procedures identify owner, audience, trigger, review cycle, prerequisites, execution steps, expected observations, decision points, stop/escalation conditions, and related links. Troubleshooting articles also follow the required metadata in the Knowledge Management module.

## Writing and safety rules

1. Write for the person taking the next safe action. Distinguish confirmed facts from hypotheses.
2. Clearly label illustrative examples. Never invent production findings, service topology, or customer scenarios.
3. Use fictional examples and reserved domains such as `example.com`; never expose secrets, credentials, tokens, private keys, personal data, customer names, or unredacted logs.
4. Commands are read-only by default and require stated authorization/environment. Avoid destructive commands and security-control bypasses.
5. Provide an escalation, rollback, or containment path for risky work. Production changes belong to authorized resolver teams under change controls.
6. Metrics define numerator, denominator, time window, timezone, exclusions, source, and whether contractual or internal.
7. Use descriptive headings, `kebab-case.md` filenames, relative links, and GitHub-compatible Mermaid. Define acronyms on first use.

## Review lifecycle

Authors check links, accuracy, completeness, and redaction. Subject-matter reviewers validate technical/process accuracy; Security reviews access and data handling; Support leadership approves policy and customer commitments. Review procedures quarterly, and security/recovery/customer-facing procedures at least every six months or on relevant change. Retire obsolete content with a link to its replacement. Automated checks supplement, not replace, human review.