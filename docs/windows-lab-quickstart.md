# Run the portfolio labs in PowerShell

Install Python 3.11 or later and start in the project’s root directory. Run python -B -m unittest discover -v to check the local fixture and tests.

For Auth Triage Lab:

    python auth_triage.py examples/auth.jsonl

For Baseline Review:

    python baseline.py examples/policy.json examples/config.json
    $LASTEXITCODE

The baseline example intentionally finds drift and exits with 1. The authentication example prints five events and two alerts. Use the synthetic fixtures to practice reading the results before trying any work data.
