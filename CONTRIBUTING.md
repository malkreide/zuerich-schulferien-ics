# Contributing

Contributions are welcome — bug reports, data quality findings, and pull
requests alike.

## Development setup

```bash
pip install -r requirements-dev.txt
pytest -q                     # offline, no network needed
python generate_ics.py        # writes three .ics feeds and index.html to public/
```

## Before opening a pull request

- Run `pytest -q` — the suite runs on fixtures and needs no network
- Run `ruff check .` and `ruff format --check .`
- Run `python generate_ics.py` against the live API; the sanity gate must pass
- Preserve the exclusive `end_date` for records with a positive span. The
  generator advances the end by one day only when the two source dates are
  equal. Do **not** add a day to every `end_date`. That would extend the
  school holidays and make `pytest` fail.
- Do **not** change `UID_DOMAIN`, not even when the repository moves to
  another owner. Subscribed calendars match events by UID; repointing it
  removes and re-adds every holiday in every subscriber's calendar. See
  `docs/BETRIEB.md`.
- Check the intended feed in `FEED_VARIANTS` in `generate_ics.py`:
  `ferien.ics` contains school records, `nur-ferien.ics` includes only
  multi-day school closures, and `alles.ics` also includes plain public
  holidays. Do **not** change what `ferien.ics` contains. People already
  subscribe to it.
- Before cutting a release, run `python scripts/compare_official_ics.py`. It
  needs network access and checks the CKAN dataset against the city's own
  per-school-year `.ics` downloads — two separate exports of one source of
  truth. A non-zero exit means a school record exists in one and not the
  other, so one of the two is stale.

## Commit style

Short, imperative subject lines. Reference issues where applicable.
