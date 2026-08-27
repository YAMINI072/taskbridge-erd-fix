# TaskBridge ERD Fix

This submission corrects the TaskBridge data model and translates it into an executable PostgreSQL schema. The design contains three normalized entities: `users`, `projects`, and `tasks`.

## Problems in the Original ERD

The supplied challenge brief describes an intentionally flawed ERD. Its main design risks are the absence of clearly defined primary keys, incomplete relationship notation, and insufficiently explicit foreign-key requirements. A task must belong to exactly one user and exactly one project, so both relationships need mandatory foreign-key columns on `tasks`. Required attributes also need `NOT NULL` constraints, and user email must be unique to prevent duplicate accounts.

The corrected design avoids storing copied user or project names inside `tasks`. Instead, `tasks.user_id` and `tasks.project_id` reference the owning rows. This removes update anomalies and keeps each fact in one logical place. Status and priority are constrained to controlled values so invalid workflow states cannot enter the database.

## Corrected Design

The corrected ERD is provided in [`corrected_erd.png`](corrected_erd.png). Its cardinalities are:

| Relationship | Cardinality | Implementation |
|---|---:|---|
| User to Task | One-to-many | `tasks.user_id` references `users.id` and is `NOT NULL` |
| Project to Task | One-to-many | `tasks.project_id` references `projects.id` and is `NOT NULL` |
| User to Project | No direct relationship required by the brief | No redundant owner column is added |

Every entity has a surrogate primary key. `users.email` is unique. User and project names are required, and task titles are required. The `status` and `priority` checks provide additional data-integrity protection.

## Database Schema Explanation

The complete implementation is in [`schema.sql`](schema.sql). The file is idempotent for local demonstration because it drops the three assignment tables before recreating them. In a production migration system, those destructive statements would be replaced by versioned migrations.

The schema creates `users` first and `projects` second because `tasks` depends on both tables. The two named foreign-key constraints enforce the relationships from the ERD. Deleting a user is restricted while tasks remain assigned to that user; deleting a project cascades to its tasks because the tasks cannot exist without their project. Indexes on both foreign keys support common assignment and project queries.

## PostgreSQL Verification

Run the schema with:

```bash
psql -v ON_ERROR_STOP=1 -U <username> -d <database_name> -f schema.sql
```

Inspect the resulting tables and constraints with:

```text
\\dt
\\d users
\\d projects
\\d tasks
```

The seed rows and verification query at the end of `schema.sql` demonstrate that one task is connected to both its assigned user and project. The expected result is one row showing `Review release checklist`, `Asha Rao`, and `Website Launch`.

## Submission Contents

| File | Purpose |
|---|---|
| `corrected_erd.png` | Rendered corrected ER diagram |
| `schema.sql` | PostgreSQL DDL, constraints, indexes, and verification data |
| `README.md` | Analysis and implementation explanation |
| `corrected_erd.mmd` | Editable Mermaid source for the diagram |

## Video Explanation Checklist

The 3–5 minute explanation should show the presenter on camera while covering the original ERD problems, the corrected ERD, the primary and foreign keys in `schema.sql`, and a short PostgreSQL demonstration using `\\dt`, `\\d tasks`, and the verification query. The final Drive sharing setting should be **Anyone with the link can view** (or edit if the class specifically requires that setting).
