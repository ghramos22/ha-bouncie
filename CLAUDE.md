# CLAUDE.md

This file provides AI assistants with the context needed to work effectively in
this repository.

## Project Overview

**ha-bouncie** is a Home Assistant custom integration for the
[Bouncie](https://bouncie.com/) vehicle tracking service. It polls the Bouncie
REST API on a configurable interval and exposes vehicle data as Home Assistant
sensor and device tracker entities.

- **Domain:** `bouncie`
- **Version:** 0.8.0
- **HA Minimum Version:** 2022.11.0
- **IoT Class:** `cloud_polling` (not real-time; REST polling)
- **Platforms:** `sensor`, `device_tracker`
- **Runtime dependency:** `bounciepy==0.3.0`

---

## Repository Structure

```
ha-bouncie/
├── custom_components/
│   └── bouncie/              # Integration source
│       ├── __init__.py       # Entry setup/unload + patch_missing_data()
│       ├── config_flow.py    # UI config flow (credentials + scan_interval)
│       ├── const.py          # All constants (DOMAIN, keys, attribute names)
│       ├── coordinator.py    # DataUpdateCoordinator wrapping bounciepy
│       ├── device_tracker.py # BouncieVehicleTracker entity
│       ├── sensor.py         # BouncieSensor + 8 sensor definitions
│       ├── manifest.json     # HA integration metadata
│       ├── strings.json      # UI string keys
│       └── translations/en.json
├── tests/
│   ├── conftest.py           # Shared pytest fixtures
│   ├── const.py              # Mock data (MOCK_VEHICLES_RESPONSE, etc.)
│   ├── __init__.py           # Test utilities
│   ├── test_init.py          # Integration setup/unload tests
│   ├── test_config_flow.py   # Config flow tests
│   ├── test_sensor.py        # Sensor entity tests
│   ├── test_device_tracker.py
│   └── bandit.yaml           # Bandit security scanner config
├── .github/workflows/        # CI/CD (push.yml, pull.yml, cron.yml)
├── .pre-commit-config.yaml   # Pre-commit hooks
├── .flake8                   # Flake8 config
├── pylintrc                  # Pylint config
├── setup.cfg                 # Pytest + flake8 + isort config
├── Coveragerc                # Coverage config
├── requirements_test.txt     # Test dependencies
├── requirements_dev.txt      # Dev dependencies (homeassistant)
├── hacs.json                 # HACS store metadata
└── README.md
```

---

## Architecture

### Data Flow

```
Bouncie REST API
      │
      ▼
BouncieDataUpdateCoordinator   ← async_config_entry_first_refresh()
  (coordinator.py)               polls every CONF_SCAN_INTERVAL seconds
      │
      ├──► BouncieSensor (×8 per vehicle)   sensor.py
      └──► BouncieVehicleTracker            device_tracker.py
```

### Key Components

**`__init__.py`**
- `async_setup_entry()` — creates the coordinator, stores it in
  `hass.data[DOMAIN][entry.entry_id]`, forwards setup to PLATFORMS.
- `async_unload_entry()` — unloads platforms and cleans `hass.data`.
- `patch_missing_data(vehicle_info)` — normalises raw API responses.
  Always call this before consuming vehicle data. It fills in missing keys:
  `mil`, `battery`, `location`, `fuelLevel`, `nickName`, and computes
  `dtcCount`/`dtcDetails` from `qualifiedDtcList`.

**`coordinator.py`** — `BouncieDataUpdateCoordinator`
- Extends `DataUpdateCoordinator`.
- `_async_update_data()` calls `bouncie_client.get_all_vehicles()` and
  returns `{"vehicles": [...]}`.
- Wraps `BouncieException` and `ClientConnectorError` as `UpdateFailed`.

**`config_flow.py`** — `ConfigFlow` (VERSION=1)
- Single step (`async_step_user`).
- Schema fields: `client_id`, `client_secret`, `redirect_uri`, `code`,
  `scan_interval` (default 10 seconds).
- `validate_input()` creates an `AsyncRESTAPIClient` and calls
  `get_access_token()`; raises `InvalidAuth` on failure.

**`sensor.py`** — 8 sensors per vehicle

| Key | State | Notes |
|-----|-------|-------|
| `car-last-update` | ISO timestamp | Full JSON dump in attributes |
| `car-info` | `Running`/`Not Running` | Vehicle info in attributes |
| `car-odometer` | miles | `TOTAL_INCREASING` state class |
| `car-address` | street address | — |
| `car-fuel` | % (0–100) | — |
| `car-speed` | mph | `MEASUREMENT` state class |
| `car-mil` | `True`/`False`/`Not available` | MIL on/off |
| `car-dtc-count` | integer | DTC list in attributes |
| `car-battery` | `normal`/`warning`/`Not available` | — |

**`device_tracker.py`** — one `BouncieVehicleTracker` per vehicle
- `source_type`: `SourceType.GPS`
- Exposes `latitude`, `longitude`, plus `heading` and `speed` as extra
  state attributes.
- Identified by VIN.

**`const.py`**
- All string keys live here. When adding new API fields, define constants
  here — never use bare string literals in business logic.

---

## Development Workflow

### Environment Setup

```bash
# Install test dependencies
pip install -r requirements_test.txt

# Install dev dependencies
pip install -r requirements_dev.txt

# Install pre-commit hooks
pre-commit install
```

### Running Tests

```bash
# Basic run (no coverage report)
pytest --no-cov

# With coverage (matches CI)
pytest --cov=custom_components --cov-report=term-missing

# Parallel (matches CI)
pytest -n auto --cov=custom_components
```

Coverage must remain at **100%** — enforced by `--cov-fail-under=100` in CI.

### Pre-commit Checks

All hooks run automatically on `git commit`. To run manually:

```bash
pre-commit run --all-files
```

Individual tools and their roles:

| Tool | Purpose |
|------|---------|
| `black` (22.12.0) | Code formatting (88-char lines) |
| `isort` (5.12.0) | Import ordering (`--profile=black`) |
| `autoflake` | Remove unused imports |
| `pyupgrade` | Modernise to Python 3.9+ syntax |
| `flake8` (6.0.0) | Linting (with docstrings, comprehensions plugins) |
| `pylint` | Deep linting (via `run-in-env.sh`) |
| `bandit` | Security scanning |
| `codespell` | Spell checking |
| `yamllint` | YAML validation |
| `prettier` | Non-Python file formatting |

**Note:** `mypy` is configured but currently disabled (commented out in
`.pre-commit-config.yaml`).

Direct commits to `main` are blocked by pre-commit hook (`no-commit-to-branch`).

### CI/CD (GitHub Actions)

- **`push.yml`** (main branch): HACS validation → Hassfest → Black check →
  pytest (100% coverage) → publish Allure reports + coverage to `gh-pages`.
- **`pull.yml`** (PRs): Same checks, no `gh-pages` publishing.
- Python version used in CI: **3.10**.

---

## Code Conventions

### Style

- **Formatter:** Black, 88-character line length. Do not adjust.
- **Import order:** isort with `--profile=black`. Import groups:
  `FUTURE → STDLIB → THIRDPARTY → FIRSTPARTY → LOCALFOLDER`.
- **`from __future__ import annotations`** must be the first import in every
  source file.
- **Google-style docstrings** on all public classes, methods, and functions.
  Module-level docstrings are required (`"""The bouncie integration."""`).
- **Type hints** on all function signatures, including return types.

### Naming

| Kind | Convention | Example |
|------|-----------|---------|
| Constants | `UPPER_CASE` | `DOMAIN`, `VEHICLE_STATS_KEY` |
| Private attributes | `_leading_underscore` | `self._vehicle_data` |
| Classes | `PascalCase` | `BouncieDataUpdateCoordinator` |
| Functions / methods | `snake_case` | `patch_missing_data()` |
| Entity unique IDs / keys | `kebab-case` | `"car-odometer"` |

### Home Assistant Patterns

- **Entity naming:** `has_entity_name = True`. Entity IDs are derived from
  the device name + description name automatically.
- **Device info:** One device per vehicle, keyed by `(DOMAIN, VIN)`.
  `manufacturer` = make, `model` = model name, `name` = `nickName`,
  `hw_version` = year.
- **Coordinator access:** Always read from
  `hass.data[DOMAIN][entry.entry_id]` in platform `async_setup_entry()`.
- **Coordinator entities:** Extend `CoordinatorEntity[BouncieDataUpdateCoordinator]`
  and override `_handle_coordinator_update()` for data refresh.
- **No YAML config support:** `async_setup()` returns `True` but does nothing.
  All config is via the UI flow (`config_flow.py`).

---

## Testing Conventions

### Fixtures (conftest.py)

| Fixture | Effect |
|---------|--------|
| `auto_enable_custom_integrations` | Auto-applied; loads the integration |
| `bypass_get_data` | Patches `get_all_vehicles` to return `None` |
| `error_on_get_data` | Patches `get_all_vehicles` to raise `BouncieException` |

### Mock Data (tests/const.py)

`MOCK_VEHICLES_RESPONSE` contains three vehicles to cover edge cases:

1. **Toyota Prius** (`"my prius"`) — complete data, MIL off, no DTCs
2. **Broken Prius** (`"my broken prius"`) — MIL on, three DTC codes
3. **Acura RDX** (`"rdx wo mil"`) — no `mil` key at all (tests
   `patch_missing_data` handling of missing fields)

When adding new sensor logic or API fields, add a corresponding mock vehicle
or extend existing mocks to cover the new branch.

### Patching Pattern

Always patch at the point of use (coordinator module), not at the definition:

```python
with patch(
    "custom_components.bouncie.coordinator.AsyncRESTAPIClient.get_all_vehicles",
    return_value=MOCK_VEHICLES_RESPONSE,
):
    ...
```

### 100% Coverage Rule

Every branch in the source must be exercised by a test. When adding new code:

1. Identify every `if`/`else` and exception path.
2. Add test cases that exercise each path.
3. Verify locally with `pytest --cov=custom_components --cov-report=term-missing`.

---

## Adding a New Sensor

1. **Define any new constants** in `const.py`.
2. **Add a `BouncieSensorEntityDescription`** entry to the `SENSORS` tuple in
   `sensor.py`. Provide `value_fn` and optionally `extra_attrs_fn`.
3. **Update `patch_missing_data()`** in `__init__.py` if the new sensor reads
   a field that may be absent from the API response.
4. **Add tests** in `test_sensor.py` covering normal data and any missing-data
   edge cases.
5. **Update translations** in `translations/en.json` and `strings.json` if
   the sensor needs a user-visible name/description.

---

## Common Pitfalls

- **Never use bare string literals** for API field names or config keys.
  All keys belong in `const.py`.
- **Always call `patch_missing_data()`** before reading vehicle stats.
  The API omits fields inconsistently (e.g., `mil`, `battery`, `fuelLevel`).
- **`qualifiedDtcList` can be absent or empty.** `patch_missing_data()`
  handles both; downstream code should read `dtcCount`/`dtcDetails` instead.
- **`scan_interval` is in seconds** (stored as integer in `entry.data`).
  Wrap it in `datetime.timedelta(seconds=...)` when passed to the coordinator.
- **Do not add YAML config.** This integration is UI-only. `async_setup()`
  is a stub.
- **Do not push to `main` directly.** CI will reject it via the pre-commit
  `no-commit-to-branch` hook.

---

## Key File Quick Reference

| Need to… | Look at |
|-----------|---------|
| Add/change config fields | `config_flow.py`, `const.py` |
| Add a sensor | `sensor.py` (`SENSORS` tuple) |
| Change polling behaviour | `coordinator.py` |
| Handle missing API fields | `__init__.py` (`patch_missing_data`) |
| Add/change device tracker attributes | `device_tracker.py` |
| Update UI strings | `strings.json`, `translations/en.json` |
| Change test mock data | `tests/const.py` |
| Change shared test fixtures | `tests/conftest.py` |
