# Contributing

Thanks for considering a contribution to MaintOps Open.

## Before you start

1. Search existing issues and pull requests.
2. For a substantial change, open an issue to discuss the problem and proposed approach.
3. Keep changes focused and avoid introducing dependencies without explaining why.

## Pull requests

Please include:
- A clear problem statement and summary of the change.
- Screenshots for meaningful UI changes.
- Test results or reproducible manual verification steps.
- Notes about browser compatibility or data-format changes.

## Local checks

```bash
python -m unittest discover -s tests -v
python scripts/validate_csv.py data/sample-work-orders.csv
```

For frontend changes, open `index.html` in a modern browser and verify CSV import, filtering, status updates, export and print layout.

## Project principles

- Keep the first-run experience simple.
- Never include real company, customer or personal data in fixtures.
- Do not claim a feature exists until it is implemented and tested.
- Prefer privacy-preserving defaults and transparent limitations.
