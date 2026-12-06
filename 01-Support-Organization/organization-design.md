# Organization Design and Tier Responsibilities

**Owner:** Product Support Manager · **Audience:** Support and resolver teams · **Review:** Quarterly

## Mission and principles

Support restores customer productivity safely, provides accurate status, and turns recurring symptoms into durable improvements. A named support owner retains the customer relationship through escalation. Engineering owns code changes; DevOps owns platform operations; Product owns product decisions; Security owns security incident response.

- Escalation transfers technical work, not customer accountability.
- Diagnose from least risky to more invasive; prefer approved read-only evidence.
- Distinguish confirmed impact from technical hypothesis.
- Do not promise resolution time unless contract or authorized incident lead permits it.
- Escalate security/privacy signals immediately through approved channels.

## Proposed structure

```text
Product Support Manager (player-coach / service owner)
├── Engineer A — L1 intake, triage, customer communication
├── Engineer B — L1/L2 identity, APIs, integrations
└── Engineer C — L1/L2 application, data flow, reporting
    └── Shared L3 resolver groups: Engineering, DevOps, QA, Security, Product, vendors
```

## Tier responsibilities

| Tier | Responsibility | Examples | Handoff contents |
|---|---|---|---|
| L1 | Intake, validation, classification, safe known procedures, updates | Confirm tenant/time/scope; check approved status; collect request IDs | Impact, scope, attempted steps, sanitized evidence, expectations, next update |
| L2 | Complex product/configuration diagnosis | Correlate approved logs/metrics; inspect identity/API metadata | Facts vs hypothesis, time range, error, evidence, specific resolver ask |
| L3 | Code, infrastructure, product, security, or vendor remediation | Authorized engineering or operations changes | Finding/change reference; Support continues customer ownership |

## Accountability

| Activity | Accountable | Consulted / responsible |
|---|---|---|
| Classification, case ownership, updates | Support case owner | Support lead; Customer Success |
| Major incident command | Designated Incident Commander | DevOps, Engineering, Security, Support |
| Code remediation | Engineering lead | QA validates; Support supplies evidence |
| Platform recovery | DevOps lead | Engineering; Support communications |
| Security/privacy triage | Security incident lead | Support preserves evidence, avoids unauthorized disclosure |
| Contract interpretation | Support Manager / commercial owner | Legal, Customer Success |
| KB accuracy | Named article owner | Technical and peer reviewers |

## Example

Illustrative: multiple users at one tenant report SSO failure at 09:12 UTC. L1 confirms tenant, scope, and first failure time, checks approved status, and links cases to an incident if warranted. L2 collects a redacted identity-provider error and configuration metadata through approved means. If evidence points to a certificate issue, the authorized identity owner validates it. Support continues customer updates; no certificate is changed based only on a screenshot.