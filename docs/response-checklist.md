# Response and verification checklist

Use this checklist for the fictional training portal. Keep the incident record and test results in the team's approved workspace.

## Contain and document

1. Assign an incident lead and record when the issue was reported, which workflow is affected, and which details still need confirmation.
2. Preserve relevant application logs and change records. Limit access to the evidence to people working on the incident.
3. Restrict the affected workflow while the team assesses potential exposure. Give service owners a timeframe for the next update without overstating what is known.

## Verify a candidate fix

Run these checks in a test environment using synthetic records. Record the expected result, actual result, build version, and reviewer.

| Test | Expected outcome |
| --- | --- |
| Learner opens their own assigned record | The portal returns the record. |
| Learner requests a record assigned to another learner | The application denies access without returning record details. |
| Instructor accesses a record in their assigned class | The portal allows the action permitted by the instructor's role. |
| Instructor requests a record outside their assigned class | The application denies access. |
| Form submissions fail normal server-side validation | The portal returns a validation message and stores no changes. |
| A restricted action is denied | Application logs contain an event that the response team can correlate with the request without logging submitted record contents. |

## Approve and monitor

- The application owner reviews the test evidence and approves release.
- The incident lead records when the restriction was lifted and which signals the team will monitor.
- Engineering records the root cause and assigns an owner for automated checks so the same failure is covered in future releases.

