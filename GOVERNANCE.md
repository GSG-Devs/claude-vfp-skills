# Project governance

Edition 3 · applies to this repository. Keep stricter contribution and release requirements in force.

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
