# Worked example: one risk from start to finish

This traces a single risk, **R02 Privileged account misuse compromises tenant data**, through every record AssureLedger keeps, so a reader can see how a technical concern becomes an owned, rated, treated and reviewed risk. Every value below comes from `data/scenario.json` or from the engine's output in `reports/` for the demo date of 10 October 2026. The company, people and evidence are fictional.

Why this risk: it is the register's closest match to account takeover. One common way it could happen, given here only as an illustration and not recorded in the scenario, is an attacker phishing a tenant administrator's sign-in and using that account to read or export customer data.

## The trace

| Step | Record | Value | Source |
|---|---|---|---|
| Asset | AS01 | Microsoft 365 tenant, classified confidential, owned by the IT lead | `assets` |
| Risk owner | R02 | IT lead | `risks` |
| Inherent rating | R02 | Likelihood 3 × impact 5 = **15, high** | `risks`, scored by the engine |
| Who could accept it as it stands | Risk criteria | Owner limit 8, management limit 15. A score of 15 is the most the simulated managing director could accept; anything above must be treated or escalated | `risk_criteria` |
| Treatment option | R02 | **Modify** (reduce the risk), status in progress, due 30 October 2026 | `risks` |
| Treatment plan | R02 | Extend the access review to guest and emergency accounts and keep independent evidence | `risks` |
| Target rating | R02 | 2 × 5 = **10**. This is a forecast, not an achieved result | `risks`, scored by the engine |
| Residual rating | R02 | **Not recorded.** No residual is entered until the treatment is finished and evidenced | `risks` |
| Statement of Applicability controls | A.5.15, A.8.2 | A.5.15 Access control rules ("Privileged access is material to customer confidentiality") and A.8.2 Privileged access rights ("Admin misuse has high impact"). Both included and implemented | `controls`, `reports/soa.csv` |
| Evidence | E02 | `evidence/access-review.txt`: "12 of 12 privileged accounts reviewed... Sampling excludes guest accounts." Collected 1 October 2026, expires 31 December 2026, accepted by the simulated assurance lead, SHA-256 recorded | `evidence` |
| Control assurance | A.5.15, A.8.2 | **Supported for review**: the linked evidence is current, accepted and its hash matches | `reports/assessment.json` |
| Legal obligation linked | OB01 | Privacy Act 1988 (Cth), APP 11, through control A.5.15. Applicability is assumed and needs legal confirmation | `obligations` |
| Acceptance | R02 | Not requested | `risks` |
| Review decision on 10 October 2026 | Engine | No issue raised for R02. Treatment is in progress and not yet due, and the controls are supported | `reports/assessment.json` |

## What the trace shows

- **The evidence and the treatment point at the same gap.** E02 says guest accounts were not sampled, and the treatment is to extend the review to guest and emergency accounts. A reviewer should not treat the risk as reduced until a new review covering those accounts is collected and accepted.
- **"Supported" is not "effective".** The engine says the controls are supported for review because E02 is current and accepted. It does not say privileged access is safe; the target of 10 is still a plan.
- **The picture changes with time.** Running the assessment for 28 December 2026 (`python -m assureledger --as-of 2026-12-28`) raises a high-severity `treatment_overdue` issue for R02, because the treatment was due on 30 October and is still in progress. E02 also expires on 31 December 2026, after which both controls lose their supporting evidence. (That run overwrites `reports/`; restore them with `git checkout -- reports` before running the tests, which check the 10 October outputs byte for byte.)

## Next review decision

For the next management review, the options for R02 are to finish the extended access review and record a residual rating, to set a new due date with a reason, or to escalate. Retaining it as it stands is at the limit of the managing director's authority (15), so it cannot be accepted by the IT lead.

See [Risk methodology](RISK-METHODOLOGY.md) for the scoring rules and two shorter examples (R03 and R06).
