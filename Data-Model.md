# Data Model

The HomeFlow data model is designed around strict user isolation, application-layer encryption for highly sensitive fields, and a flexible reference-data system for symptom tracking. 

## Design Principles

* **Reference Data over Enums:** Symptom options (emotions, pain locations, etc.) are stored in lookup tables rather than hardcoded enums. This allows new options to be added via database migrations without altering application code or column types.
* **Identity Owned by Keycloak:** The `users` table holds only what the application strictly needs: a stable internal UUID and the Keycloak subject ID (`sub` claim). Passwords, emails, and usernames are managed entirely by Keycloak.
* **Application-Layer Encryption:** Highly sensitive health columns are encrypted at the application layer using AES-256-GCM before being written to the database. Decryption happens in the Ktor service layer; the database only ever stores ciphertext.
* **Row-Level Ownership:** Every health data table carries a `user_id` foreign key. All queries must scope to the authenticated user's ID derived from the JWT.
* **Cycles as the Top-Level Unit:** All logged health data belongs to a menstrual cycle. A cycle has a start date and an optional end date (set when the next cycle begins or when closed manually).
* **Daily Logs as Anchors:** A `daily_logs` row acts as the anchor record for a specific user on a specific calendar date. All symptom sub-logs hang off this anchor.
* **Migrations:** Database schema changes are version-controlled and applied using Flyway.

## Entity Hierarchy

```text
users
  ├── cycles
  │    └── daily_logs
  │         ├── daily_log_emotions
  │         ├── daily_log_sleep
  │         ├── daily_log_energy          (single value)
  │         ├── daily_log_sex             (encrypted payload)
  │         ├── daily_log_discharge
  │         ├── daily_log_skin
  │         ├── daily_log_digestion
  │         ├── daily_log_flow            (single value, menstruation only)
  │         ├── daily_log_collection      (single value, menstruation only)
  │         ├── daily_log_mind            (menstruation only)
  │         └── pain_logs
  │              └── pain_log_locations
  └── user_dashboard_preferences

ref_symptom_categories
  └── ref_symptom_options

ref_pain_regions
  └── ref_pain_locations
```

## Core Tables

### `users`
Minimal app-side user record. Identity is managed by Keycloak.
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | Internal app ID. |
| `keycloak_sub` | `varchar(255)` UNIQUE NOT NULL | Keycloak `sub` claim. Used to look up the user on every authenticated request. |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | |

### `cycles`
One row per menstrual cycle per user. Cycle length and period length are derived at query time, not stored.
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | |
| `start_date` | `date` NOT NULL | First day of the cycle. |
| `end_date` | `date` | Null until the next cycle begins or the user closes it manually. |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | |

### `daily_logs`
One row per user per calendar date. The anchor for all data logged on a given day.
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | Denormalized for query performance and row-level security enforcement. |
| `cycle_id` | `uuid` FK -> `cycles.id` NOT NULL | |
| `log_date` | `date` NOT NULL | |
| `notes` | `text` | **[encrypted]** Free-text notes field. |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | |
*Constraint:* `UNIQUE (user_id, log_date)` — one log per day per user.

## Symptom Sub-Logs

Most symptom categories follow a standard pattern: a junction table linking the `daily_logs` anchor to a specific option in the reference data tables. 

### Standard Multi-Select Tables
Used for: `emotions`, `sleep`, `discharge`, `skin`, `digestion`, and `mind` (menstruation only).
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `daily_log_id` | `uuid` FK -> `daily_logs.id` NOT NULL | |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | For row-level scoping. |
| `option_id` | `uuid` FK -> `ref_symptom_options.id` NOT NULL | Must belong to the correct category. |
| `created_at` | `timestamptz` NOT NULL | |
*Constraint:* `UNIQUE (daily_log_id, option_id)`

### Standard Single-Select Tables
Used for: `energy` (always), `flow` (menstruation only), and `collection` (menstruation only).
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `daily_log_id` | `uuid` FK -> `daily_logs.id` NOT NULL UNIQUE | One per log. |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | |
| `option_id` | `uuid` FK -> `ref_symptom_options.id` NOT NULL | Must belong to the correct category. |
| `created_at` | `timestamptz` NOT NULL | |

### The `daily_log_sex` Exception (Encrypted Payload)
Sex and intimacy data is the highest-sensitivity category in the data model. To prevent option IDs from being visible as plaintext in the database, this table departs from the standard multi-select junction pattern. Instead of one row per option, it stores a single encrypted JSON payload per daily log.

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `daily_log_id` | `uuid` FK -> `daily_logs.id` NOT NULL UNIQUE | Exactly one row per daily log. |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | |
| `encrypted_payload` | `text` NOT NULL | AES-256-GCM encrypted JSON array of option ID strings. Format: `base64(iv):base64(ciphertext):base64(authTag)` |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | |

*Design Trade-off:* There is no database-level foreign key to `ref_symptom_options`. Referential integrity is enforced in the application service layer before encryption. The database sees only ciphertext.

## Pain Tracking

Pain tracking is split into two tables to allow a user to log multiple pain locations on a single day, each with its own severity rating.

### `pain_logs`
Acts as the anchor for a given day's pain entries.
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `daily_log_id` | `uuid` FK -> `daily_logs.id` NOT NULL UNIQUE | One per log. |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | |

### `pain_log_locations`
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `pain_log_id` | `uuid` FK -> `pain_logs.id` NOT NULL | |
| `user_id` | `uuid` FK -> `users.id` NOT NULL | |
| `location_id` | `uuid` FK -> `ref_pain_locations.id` NOT NULL | |
| `severity` | `smallint` | 1-10 for this location; `null` means selected but not yet rated. |
| `created_at` | `timestamptz` NOT NULL | |
*Constraints:* `UNIQUE (pain_log_id, location_id)`, `CHECK (severity >= 1 AND severity <= 10)`

## Preferences

### `user_dashboard_preferences`
Stores the user's custom ordering of data rows on tracking pages.
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK -> `users.id` NOT NULL UNIQUE | One preferences record per user. |
| `category_order` | `jsonb` NOT NULL | Ordered array of `ref_symptom_categories.slug` values. |
| `updated_at` | `timestamptz` NOT NULL | |

## Reference Data

These tables are seeded via Flyway migrations and treated as read-only at runtime.

### `ref_symptom_categories`
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `slug` | `varchar(100)` UNIQUE NOT NULL | e.g., `emotions`, `blood_flow` |
| `label` | `varchar(255)` NOT NULL | Display name. |
| `selection_type` | `varchar(20)` NOT NULL | `single` or `multi` |
| `phase` | `varchar(20)` NOT NULL | `always` or `menstruation` |
| `sort_order` | `integer` NOT NULL | Default display order. |

### `ref_symptom_options`
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `uuid` PK | |
| `category_id` | `uuid` FK -> `ref_symptom_categories.id` NOT NULL | |
| `slug` | `varchar(100)` NOT NULL | e.g., `mood_swings` |
| `label` | `varchar(255)` NOT NULL | Display label. |
| `sort_order` | `integer` NOT NULL | |
*Constraint:* `UNIQUE (category_id, slug)`

### `ref_pain_regions` & `ref_pain_locations`
Pain regions represent the collapsible anatomical groups (e.g., Head & Neck, Abdomen). Locations represent the specific selectable points within those regions (e.g., Migraine, Uterus). They follow the same structural pattern as symptom categories and options, linked by a `region_id` foreign key.

## Analytics (Derived Queries)

Analytics features are computed at query time by the Ktor server using `:core` domain math. They are not persisted as separate tables.

| Feature | Source Tables | Computation |
| :--- | :--- | :--- |
| Average cycle length | `cycles` | Mean of `end_date - start_date` across closed cycles. |
| Cycle variation | `cycles` | Standard deviation of cycle lengths over the last 6 months. |
| Average period length | `daily_logs` + `daily_log_flow` | Count distinct `log_date` values with a flow log, grouped by cycle. |
| Ovulation prediction | `cycles` | Estimated as `predicted_period_start - 14 days`. |
| Sleep predictions | `daily_logs` + `daily_log_sleep` | Aggregate sleep option frequency by cycle phase. |