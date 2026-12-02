# Demo output reference

| Project | Output | Expected result for the default sample |
| --- | --- | --- |
| Auth Triage Lab | JSON | Five events and two alerts, exit 0 |
| Baseline Review | JSON | One mismatch, exit 1 |
| Incident Timeline | CSV | Three rows in UTC order, exit 0 |
| Support Export Sanitizer | JSON | The example contact and session fields are removed, exit 0 |
| Evidence Integrity | JSON | Two evidence paths in the snapshot, exit 0 |
| Access Review | JSON | Three findings, exit 1 |

Use this alongside the examples in each repository. The configuration and entitlement demos use exit status 1 to indicate a finding. Read their JSON output to distinguish a successful comparison with findings from an input error.
