# IPAtlas — IP Geolocation and Network Mapper

[![CI](https://github.com/NazhRomar/ipatlas/actions/workflows/ci.yml/badge.svg)](https://github.com/NazhRomar/ipatlas/actions/workflows/ci.yml)

IPAtlas is a small Python web app that shows your public **IPv4** and **IPv6** addresses and where they are in the world. Look up any IP to see its city, country, ISP and network (ASN) with a pin on a map. Past lookups are kept in a history list that survives restarts.

Built for IT26210 (System Integration and Architecture), Topic 2: *IP Geolocation and Network Mapper*.

## Features

- Detects your public IPv4 and IPv6 address (shows "not detected" when the network has no IPv6).
- Geolocates any public IPv4/IPv6 address: city, region, country, ISP, ASN, timezone and coordinates.
- Interactive Leaflet / OpenStreetMap map.
- Lookup history stored in SQLite, with a cache to stay within the free API rate limit.
- Friendly messages for invalid or private IPs and for upstream API failures.
- GitHub Actions CI (lint and tests on Python 3.11 and 3.12) and a tag-triggered release workflow.

## Tech stack

| Concern | Choice |
|---|---|
| Language | Python 3.11+ |
| Backend | Flask (JSON REST API) |
| IP discovery | [ipify](https://www.ipify.org/): `api.ipify.org` (IPv4), `api6.ipify.org` (IPv6) |
| Geolocation | [ipapi.co](https://ipapi.co/) (`/{ip}/json/`, no API key needed on the free tier) |
| Frontend | Jinja template, vanilla JS, Leaflet, OpenStreetMap tiles |
| Storage | SQLite |
| Tests | pytest, responses, pytest-cov, flake8 |
| CI/CD | GitHub Actions |

## Getting started (Windows PowerShell)

```powershell
git clone https://github.com/NazhRomar/ipatlas.git
cd ipatlas
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt -r requirements-dev.txt
copy .env.example .env   # optional
python run.py
```

Open <http://127.0.0.1:5000>. Try `8.8.8.8` and `2001:4860:4860::8888` in the lookup box.

On macOS/Linux, create the environment with `python3 -m venv .venv` and activate it with `source .venv/bin/activate`.

## Configuration

All settings are optional environment variables (read from `.env`; see `.env.example`).

| Variable | Default | Purpose |
|---|---|---|
| `IPAPI_BASE_URL` | `https://ipapi.co` | Geolocation API base URL |
| `IPAPI_KEY` | *(empty)* | Optional ipapi.co key for higher limits |
| `HTTP_TIMEOUT` | `5` | Timeout in seconds for outgoing requests |
| `CACHE_TTL` | `86400` | Seconds a lookup is served from the cache |
| `DB_PATH` | `instance/ipatlas.db` | SQLite database location |
| `FLASK_DEBUG` | `0` | Set to `1` for debug mode |

`.env` and the database file are git-ignored; never commit keys.

## API

| Endpoint | Description |
|---|---|
| `GET /api/health` | Liveness check |
| `GET /api/myip` | Public `ipv4` / `ipv6` of this machine (`null` if unavailable) |
| `GET /api/lookup/me` | `myip` plus geolocation of the primary address |
| `GET /api/lookup/<ip>` | Geolocate any public IPv4/IPv6 address |
| `GET /api/history?limit=20` | Recent lookups |
| `DELETE /api/history` | Clear history |

Errors are returned as JSON: `{"error": {"code": "...", "message": "..."}}`.

## Project layout

```
app/
  __init__.py          Flask app factory
  config.py            Settings from environment variables
  routes.py            Page and API endpoints
  validators.py        IP parsing and public-address checks
  storage.py           SQLite history and cache
  errors.py            Error types and JSON error handlers
  services/            ipify and ipapi.co clients
  templates/           Dashboard page
  static/              Dashboard CSS and JavaScript
tests/                 pytest suite (all HTTP is mocked)
.github/workflows/     CI and release workflows
run.py                 Development entry point
```

## Testing

```powershell
pytest --cov=app
flake8 app tests
```

Tests mock all HTTP calls, so no network access is needed.

## Continuous integration

- `ci.yml` runs on pushes and pull requests to `main` and `develop`: installs dependencies, runs flake8, then pytest with an 80% coverage minimum on Python 3.11 and 3.12.
- `release.yml` runs on tags matching `v*`: repeats the lint and tests, then publishes a GitHub Release.

## Contributing

`main` is protected. Work on a branch (`feature/…`, `fix/…`, `docs/…`), open a pull request, wait for CI to pass, and get a review before merging.

## Limitations

- IP geolocation is approximate, usually accurate to city or ISP level rather than a street address.
- The free ipapi.co tier is rate limited; repeated lookups are served from the SQLite cache where possible.
- IPv6 detection depends on the network you are on; many home and campus networks have none.

## Data sources

- IP discovery by [ipify](https://www.ipify.org/).
- Geolocation by [ipapi.co](https://ipapi.co/).
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, rendered with [Leaflet](https://leafletjs.com/).
