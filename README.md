# AutoPulse

AutoPulse is a local workspace for reviewing vehicle software releases. Product and QA teams can inspect rollout issues, prioritize fixes and record the decision to expand or hold a release.

In the [sample review](docs/PORTFOLIO_CASE_STUDY.md), 982 of 1,000 updates succeeded. The decision depends on what happened to the other 18 vehicles and whether any blockers remain open.

![AutoPulse dashboard with sample fleet data](docs/dashboard-preview.png)

## Start locally

Use Python 3.11 in a virtual environment. From the repository root, install the dependencies.

```sh
python -m pip install -r requirements.txt
```

Set `AUTOPULSE_EDITOR_PASSWORD` and `AUTOPULSE_VIEWER_PASSWORD` to different private values in the current shell. Keep them out of version control. Start the API and dashboard together.

```sh
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

Open [the workspace](http://127.0.0.1:8000) and sign in as `editor` or `viewer`. A new SQLite database starts with synthetic opportunities. Interviews, feedback, trials and release records start empty. Set `AUTOPULSE_DB` before startup to use a separate database.

The optional US recall lookup sends the vehicle make, model and year to NHTSA. Public recall results stay separate from simulated fleet data. The app has no connection to vehicle controls.

## Verify

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

The API tests cover permissions, opportunity updates, release validation and pilot metrics. The dashboard uses precomputed model results.

[Product brief](docs/PRODUCT_BRIEF.md) · [Pilot plan](docs/VALIDATION_AND_GTM.md) · [Model notes](model-notes.md) · [Deployment notes](docs/DEPLOYMENT.md)
