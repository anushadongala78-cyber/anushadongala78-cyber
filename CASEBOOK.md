# Defensive operations casebook

The following exercises use fictional records. Each one pairs runnable code with a question a reviewer can use to check the reasoning.

| Exercise | Input | Expected observation | Review question |
| --- | --- | --- | --- |
| [Sign-in triage](https://github.com/anushadongala78-cyber/auth-triage-lab) | Five authentication events | One failure burst and one later success from the same account and source | Which MFA and session facts would change the priority? |
| [Configuration review](https://github.com/anushadongala78-cyber/baseline-review) | An audit policy and a sample configuration | `audit.enabled` differs from the policy | Who owns the exception, and is there an approved compensating control? |
| [Incident timeline](https://github.com/anushadongala78-cyber/incident-timeline) | Three events with different time offsets | The UTC record sorts as `n1`, `n2`, then `n3` | Which entries are direct observations, and what would prove the hypothesis? |
| [Support export review](https://github.com/anushadongala78-cyber/support-export-sanitizer) | One JSON ticket with nested contact and session fields | The named fields disappear while status and category stay | What personal information could still be present in free text? |
| [Evidence handoff](https://github.com/anushadongala78-cyber/evidence-integrity) | A fictional message and an analyst note | Verification detects any added, changed, or missing files | Who needs access to the trusted manifest and where should it be stored? |
| [Entitlement review](https://github.com/anushadongala78-cyber/access-review) | A sample role policy and assignment export | One extra permission, one missing permission, and one unknown role | Which exceptions should be checked before changing access? |

## A complete exercise

Start with the sign-in dataset and write a two-sentence case summary. Put the findings in UTC order. Keep the successful sign-in as an observation and any explanation as a hypothesis. Snapshot the fictional evidence folder before changing a copied file, then verify that the tool detects the change. Prepare a sanitized copy for a support handoff and inspect the result for free-text information before sharing it.
