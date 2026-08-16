# API Contract

The HomeFlow server exposes a RESTful API consumed by the Desktop and Android clients. The API contract, including all Data Transfer Objects (DTOs) and domain math, is defined in the shared `:core` Kotlin Multiplatform module to guarantee type safety and prevent divergence between the server and clients.

## Conventions

* **Base Path:** All routes are prefixed with `/api/v1`.
* **Authentication:** Every route requires a valid JWT in the `Authorization: Bearer <token>` header unless explicitly marked as public.
* **User Scoping:** All health data routes are implicitly scoped to the authenticated user. The `user_id` is extracted from the validated JWT principal. It is never accepted from the request body.
* **Content Type:** `application/json` for all requests and responses (except Import/Export which use `multipart/form-data` or file downloads).
* **Dates:** ISO 8601 date strings (`YYYY-MM-DD`) for all date fields. Timestamps use ISO 8601 with timezone (`YYYY-MM-DDTHH:mm:ssZ`).
* **UUIDs:** All `id` fields are UUIDs (v4).
* **Error Shape:** All errors return a canonical JSON shape:
  ```json
  { "error": { "code": "RESOURCE_NOT_FOUND", "message": "Daily log not found for the given date." } }
  ```

## Error Codes

| Code | HTTP Status | Description |
| :--- | :--- | :--- |
| `UNAUTHORIZED` | 401 | No JWT provided, or JWT is invalid/expired/wrong audience. |
| `FORBIDDEN` | 403 | Valid JWT, but the user is not allowed to perform the action. |
| `RESOURCE_NOT_FOUND` | 404 | Resource is absent for this user. Also returned for cross-user access attempts to prevent user enumeration. |
| `VALIDATION_ERROR` | 400 | Request body fails validation rules (e.g., future dates, invalid option IDs). |
| `CONFLICT` | 409 | Unique constraint violation (e.g., attempting to create a daily log anchor for a date that already has one). |
| `INTERNAL_ERROR` | 500 | Unexpected server error. |

## Route Index

### Public Routes
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/health` | Health check for container/proxy probes. |
| GET | `/api/v1/version` | Server version and minimum client requirement. |

### Users
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/users/me` | Get the current user's internal record. |
| DELETE | `/api/v1/users/me` | Delete account, cascade all health data, and remove Keycloak identity. |

### Cycles
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/cycles` | List all cycles for the user, newest first. |
| POST | `/api/v1/cycles` | Start a new cycle (auto-closes the previous open cycle). |
| GET | `/api/v1/cycles/current` | Get the currently active (open) cycle. |
| GET | `/api/v1/cycles/:cycleId` | Get a single cycle by ID. |
| PATCH | `/api/v1/cycles/:cycleId` | Update a cycle (e.g., manually close it by setting `endDate`). |

### Daily Logs
The daily log acts as an anchor record for a given date. All symptom sub-logs hang off this anchor. Routes use `:date` (ISO 8601 string) as the natural key.

| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/daily-logs/:date` | Get the full assembled day log, including all sub-logs. |
| POST | `/api/v1/daily-logs` | Create the daily log anchor for a date. Must be called before `PUT` sub-logs. |
| PATCH | `/api/v1/daily-logs/:date/notes` | Update free-text notes (encrypted at rest). |
| PUT | `/api/v1/daily-logs/:date/emotions` | Replace emotion selections. |
| PUT | `/api/v1/daily-logs/:date/sleep` | Replace sleep quality selections. |
| PUT | `/api/v1/daily-logs/:date/energy` | Replace energy selection (single select). |
| PUT | `/api/v1/daily-logs/:date/sex` | Replace sex/sex life selections (encrypted at rest). |
| PUT | `/api/v1/daily-logs/:date/discharge` | Replace discharge selections. |
| PUT | `/api/v1/daily-logs/:date/skin` | Replace skin/face selections. |
| PUT | `/api/v1/daily-logs/:date/digestion` | Replace digestion selections. |
| PUT | `/api/v1/daily-logs/:date/flow` | Replace blood flow selection (menstruation phase). |
| PUT | `/api/v1/daily-logs/:date/collection` | Replace collection method selection (menstruation phase). |
| PUT | `/api/v1/daily-logs/:date/mind` | Replace mind/cognitive selections (menstruation phase). |
| PUT | `/api/v1/daily-logs/:date/pain` | Replace the full pain log (locations + severity). |

### Analytics
Analytics routes compute results at query time from historical data. They always return `200 OK`. If there is insufficient data to compute a statistic, the specific field returns `null`.

| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/analytics/cycle-stats` | Average cycle length, variation, and average period length. |
| GET | `/api/v1/analytics/period-length-chart` | Per-cycle bleeding day counts for charting. |
| GET | `/api/v1/analytics/ovulation-prediction` | Predicted ovulation and period days for the next 3 cycles. |
| GET | `/api/v1/analytics/sleep-predictions` | Sleep quality predictions grouped by cycle phase. |

### Preferences & Reference Data
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/preferences` | Get the user's dashboard category ordering. |
| PUT | `/api/v1/preferences` | Replace the dashboard category ordering. |
| GET | `/api/v1/ref-data/symptom-categories` | All symptom categories with nested options. |
| GET | `/api/v1/ref-data/pain-regions` | All pain regions with nested locations. |

### Import & Export
| Method | Path | Description |
| :--- | :--- | :--- |
| POST | `/api/v1/import?source=homeflow` | Import historical data or restore a backup (`multipart/form-data`). |
| GET | `/api/v1/export?format=json` | Export all user data as a downloadable JSON file. |

## Core Implementation Patterns

### Symptom Sub-log Replacement (`PUT`)
All symptom category routes use `PUT` (full replacement) rather than `PATCH`. The service layer deletes all existing rows for that `daily_log_id` and category, then inserts the new set. 
* Sending an array of UUIDs replaces the selections.
* Sending an empty array `[]` (or `null` for single-select categories) is a valid "clear all" operation.
* Submitted option IDs are validated against the category's reference data. An unknown ID or an ID from the wrong category results in a `400 VALIDATION_ERROR`.

### Anchor Creation
The client must create the daily log anchor (`POST /api/v1/daily-logs`) before writing any sub-logs. If a `PUT` sub-log route is called for a date that has no anchor, the server returns `404 RESOURCE_NOT_FOUND`.

### Date-as-Key Pattern
Daily log routes use the date string (e.g., `/daily-logs/2024-02-14`) rather than a UUID. The repository looks up the `daily_logs` row using the composite key of `(user_id, log_date)`.

### Menstruation-Phase Gating
Categories like `flow`, `collection`, and `mind` are conceptually gated to the menstruation phase. The API layer does not enforce a hard date gate; it simply validates that the submitted option ID belongs to the correct category. The client handles the UI logic of showing or hiding these fields based on the current cycle state.