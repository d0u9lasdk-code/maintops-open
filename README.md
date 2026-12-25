# MaintOps Open

**An offline-first, open-source maintenance operations dashboard.**

MaintOps Open helps small teams inspect a maintenance register, monitor backlog and overdue work, and export a filtered view. The first release is deliberately dependency-free: it runs in a modern browser and does not send data to a server.

> Status: early MVP (`v0.1.0`). This is a community project, not a certified computerized maintenance management system (CMMS).

## Features

- Maintenance dashboard with total work orders, open backlog, overdue count and completion rate.
- Filters by text, area, status and priority.
- CSV import and export.
- Inline status updates.
- Printable operational report.
- Browser-local persistence using `localStorage`.
- Sample data for a safe first run.
- Responsive layout and no external runtime dependencies.

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Explore the sample work orders, or import your own CSV.

No package manager, build step, API key or server is required.

## CSV format

The importer expects a header row and these fields:

| Column | Required | Format |
|---|---|---|
| `id` | Yes | Unique work-order identifier |
| `asset` | Yes | Equipment or asset identifier |
| `description` | Yes | Short work description |
| `area` | Yes | Area, site or department |
| `priority` | Yes | `High`, `Medium` or `Low` |
| `due` | Yes | `YYYY-MM-DD` |
| `status` | Yes | `Open`, `In progress` or `Completed` |

A sample file is available at [`data/sample-work-orders.csv`](data/sample-work-orders.csv). The importer also accepts common aliases such as `work_order`, `equipment`, `location`, `due_date` and `state`.

## Privacy and limitations

- Imported data and status changes are stored in the current browser's local storage.
- The app has no backend, authentication, encryption-at-rest, multi-user sync or automatic backup.
- Do not use sensitive, personal, regulated or confidential operational data in this MVP.
- Browser storage can be cleared by the browser or device. Export your data regularly.
- The demo records are fictional and must not be treated as real maintenance records.
- The current release does not include an AI model or claim to generate AI recommendations.

## Development and validation

The frontend is plain HTML, CSS and JavaScript. A small Python standard-library validator checks the sample CSV:

```bash
python -m unittest discover -s tests -v
python scripts/validate_csv.py data/sample-work-orders.csv
```

## Roadmap

- [ ] Unit tests for CSV parsing and KPI calculations.
- [ ] Excel (`.xlsx`) import with explicit column mapping.
- [ ] Asset register and maintenance-plan views.
- [ ] Configurable SLA and overdue rules.
- [ ] Optional backend with authentication and role-based access.
- [ ] Optional AI-assisted summaries with user-controlled provider configuration.
- [ ] Internationalization (Portuguese and Spanish).
- [ ] Accessibility audit and automated browser tests.

Roadmap items are proposals, not existing features.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md), open an issue before large changes, and include tests or clear manual verification steps.

## License

Released under the [MIT License](LICENSE).
