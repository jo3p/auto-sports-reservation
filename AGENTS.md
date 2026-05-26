# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a Python CLI tool (`crossfit.py`, `tennis.py`) that automates sports class reservations using Selenium. There is no web server, no database, no tests, and no linter configured.

### Environment
- **Python 3.9** (required by `Pipfile`; installed via `deadsnakes` PPA)
- **Pipenv** for dependency management
- **Virtualenv** at `/home/ubuntu/.local/share/virtualenvs/workspace-dqq3IVyd`
- **Google Chrome** + **ChromeDriver** (for Selenium browser automation)
- On Linux, Chrome runs in headless mode automatically (see `helpers.py`)

### Key gotchas
- **urllib3 compatibility**: Selenium 3.141.0 is incompatible with urllib3 >= 2.0. The virtualenv must have `urllib3<2` pinned. The `Pipfile.lock` has urllib3 1.26.3 pinned, but if dependencies are installed fresh (not from lockfile), urllib3 2.x may be pulled in and cause `ValueError: Timeout value connect was <object>` errors.
- **pip version**: pip >= 25 dropped Python 3.9 support. The virtualenv must use `pip<25`. Since pipenv bundles its own pip, you may need to create the venv manually with `python3.9 -m venv` and downgrade pip before installing packages.
- **Interactive scripts**: Both `crossfit.py` and `tennis.py` use `input()` / `getpass()` and cannot be run non-interactively. They also require real credentials for external websites.
- **External site access**: The target booking sites (`crossfitclubpiushaven.sportbitapp.nl`, `dmsonline.uvt.nl`) may not be reachable from the Cloud Agent VM due to DNS/SSL restrictions. This doesn't affect development of the scripts themselves.

### Running scripts
```bash
pipenv run python crossfit.py   # interactive - prompts for credentials and date
pipenv run python tennis.py     # interactive - prompts for credentials and date
```

### Verifying the environment
```bash
pipenv run python -c "from helpers import WebDriver, chrome_options; from seleniumrequests import Chrome; print('OK')"
```
