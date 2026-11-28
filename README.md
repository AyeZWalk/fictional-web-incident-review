# Web Application Incident Review

**October 2026 · Web App Security · B.S. Cybersecurity**

I wrote an incident report for a fictional web application and studied how teams use software security maturity models to evaluate their development practices. This portfolio case study adapts that coursework into a response plan for a fictional training portal.

## Scenario

A security review found that the portal did not consistently enforce user permissions and needed stronger server-side handling of input. The portal serves learners, instructors, and administrators. The immediate question is which records and workflows might be affected, followed by what the team needs to verify before restoring normal use.

## Response decisions

| Decision | What I would document |
| --- | --- |
| Limit the affected workflow | The restricted feature, when the restriction started, the approver, and how users can continue essential work |
| Determine scope | A timeline from the original report and relevant application logs, plus which record types and roles may be affected |
| Fix access checks | Evidence that the application verifies both the user's role and access to the specific record on the server |
| Verify the fix | A role-based regression test, a record of the deployed version, and an owner for post-release monitoring |

## Preventing recurrence

My software security maturity coursework emphasized reviewing evidence of what a team actually does. For this case, I’d look for a signed-off design review of the access rules, automated tests that run before release, a tracked fix with a named owner, and a follow-up review of the root cause. Those artifacts show where an improvement can be checked again later.

The scenario and planned checks are illustrative. The coursework produced a report and recommendations. The checks below are ready for a team to use during a future exercise.

- [Response and verification checklist](docs/response-checklist.md)
- [NIST incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)

