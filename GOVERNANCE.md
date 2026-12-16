# Project governance

Edition 4 · applies to this repository. Keep stricter contribution and release requirements in force.

## Before changing the project

Identify the owner, intended user, scope and source revision. Record what stays outside the change.
Use a small acceptance case and a counterexample. Keep secrets and personal or customer data out of examples, logs and patches.

## Review and release

Review public examples for unintended dependencies. Run the example in a clean checkout. Use synthetic data and remove references to private systems.
Keep the revision, expected and actual results, reviewer, remaining limitations and recovery procedure together.
A successful automated check alone does not establish end-user acceptance.

## Feedback

For a failed check, record the cause, corrective change and outcome on another case.
For a proposed improvement, give the maintainer a reproducible example, impact and limits.
Document any exception with its owner, justification, compensating check and review date.
Revisit the decision when the source or release changes. Keep previous decisions traceable.

## First debugging session

Every application, service, integration and tool must support verbose logging by component, operation or job.
Before the first attempt to reproduce an error, enable verbose logging for the affected area only.
If missing, implement and test it there immediately. Trace each step, branch, dependency call and retry
with a timestamp, correlation ID, elapsed time, outcome and safe error class. Check the external result
before retrying a write. Never record secrets, personal data or raw payloads.
Bound duration, volume, access and retention. Restore normal logging automatically, including on failure.
Test a synthetic failure, isolation from other operations, redaction and return to normal. Record the
activation command, output location, scope and proof with the change.
