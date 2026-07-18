# GridMind — Smart Power Distribution & Consumption Analytics

A full-stack, database-driven application that models, manages, and analyzes electricity distribution and consumption at a city level. Built as a semester DBMS project.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Database Design](#database-design)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [SQL Files Reference](#sql-files-reference)
- [API Endpoints](#api-endpoints)
- [Task Progress](#task-progress)

---

## Project Overview

GridMind tracks the full lifecycle of electricity:

```
Power Grids → Distribution Areas → Consumers → Smart Meters → Bills
```

The system has two portals:
- **Admin Portal** — manage grids, areas, consumers, connections, readings, bills, and support tickets
- **Consumer Portal** — view personal bills, meter readings, connection details, and raise support tickets

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.13, Flask 3.1, Flask-CORS |
| Database | PostgreSQL (psycopg2-binary) |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Auth | Werkzeug password hashing, token-based password reset |
| Environment | python-dotenv |

---

## Database Design

### Tables

| Table | Description |
|---|---|
| `power_grid` | Top-level electricity grids |
| `distribution_area` | Areas served by a grid |
| `area_monthly_supply` | Units supplied to each area per month |
| `consumer` | Registered electricity consumers |
| `connection` | Consumer-to-area connections (Residential / Commercial / Industrial) |
| `meter_reading` | Monthly smart meter readings per connection |
| `tariff_slab` | Telescopic billing rate slabs by consumer category |
| `bill` | Auto-generated bills (triggered on meter reading insert) |
| `support_ticket` | Consumer help desk tickets |
| `ticket_reply` | Threaded replies on support tickets |
| `admin_users` | Admin authentication table |
| `consumer_users` | Consumer authentication table |
| `login_logs` | Audit log of all login attempts |

### Key Design Decisions

- **Telescopic billing** — bills are calculated by stepping through rate slabs (0–100 units at rate A, 100–300 at rate B, etc.), not just the highest slab
- **Auto-bill trigger** — inserting a meter reading automatically generates the corresponding bill via `trg_generate_bill`
- **Reading continuity trigger** — `trg_validate_reading_continuity` enforces that `previous_reading` always matches the last `current_reading`, preventing gaps
- **Overdue lazy update** — bills crossing their due date are marked Overdue on the next DB interaction, no cron job needed
- **Unique constraints** — duplicate readings for the same connection + month are blocked at DB level

### ERD

See `erd diagram.jpg` in the root of the repository.

---

## Features

### Admin Portal
- Dashboard with live stats (grids, areas, consumers, active connections, total units supplied)
- Full CRUD for power grids, distribution areas, consumers, and connections
- Add meter readings — bill is generated automatically
- View and manage all bills; mark bills as paid
- Analytics: area-wise consumption, power loss detection, high-consumption zones
- Support ticket management with threaded replies

### Consumer Portal
- Secure login with Consumer ID verification
- Personal dashboard: active connections, latest bill, total units consumed
- Full billing history with payment status
- Meter reading history per connection
- Profile management
- Support ticket creation and reply tracking

### Auth & Security
- Passwords hashed with Werkzeug (PBKDF2-SHA256)
- Password reset via email token (10-char expiring token)
- Login lockout after repeated failed attempts (`failed_attempts`, `locked_until` columns)
- Login audit log (`login_logs` table)
- Strong password policy enforced on both frontend and backend

---

## Project Structure

```
DBMS_Project/
│
├── sql/                          # All SQL files, numbered in execution order
│   ├── 01_schema.sql             # DDL: create all tables, sequences, indexes
│   ├── 02_seed_data.sql          # Initial data: grids, areas, consumers, readings, bills
│   ├── 03_triggers.sql           # Triggers: reading validation + auto bill generation
│   ├── 04_queries.sql            # 15 analytical queries (dashboard, reports, analytics)
│   ├── 05_transactions.sql       # Transaction demos (commit, rollback, deadlock, isolation)
│   ├── 06_helpdesk_schema.sql    # Support ticket tables + sample data
│   ├── 07_migrations_auth.sql    # Auth migration: add email + password reset columns
│   ├── 08_migrations_security.sql# Security migration: lockout columns + login_logs table
│   ├── 09_migrations_fk_patch.sql# FK patch: cascade rules + soft-delete for bills
│   └── 10_migrations_bill_patch.sql # Bill patch: payment_method column + due date fix
│
├── gridmind/
│   ├── Backend/
│   │   ├── app.py                # Flask app, all API routes
│   │   ├── dao.py                # Data Access Object — all DB queries
│   │   ├── user_dao.py           # Auth-specific DAO (signup, login lookup)
│   │   ├── database.py           # DB connection factory (psycopg2 + dotenv)
│   │   ├── requirements.txt      # Pinned Python dependencies
│   │   ├── .env.example          # Environment variable template
│   │   └── .env                  # Local secrets — NOT committed
│   │
│   └── Frontend/
│       ├── index.html            # Landing page
│       ├── login-admin.html      # Admin login
│       ├── login-consumer.html   # Consumer login
│       ├── signup.html           # Consumer registration
│       ├── dashboard.html        # Admin dashboard
│       ├── power-grids.html      # Grid management
│       ├── distribution-areas.html
│       ├── consumers.html
│       ├── connections.html
│       ├── meter-readings.html
│       ├── bills.html
│       ├── analytics.html
│       ├── admin-support.html
│       ├── consumer-dashboard.html
│       ├── consumer-bills.html
│       ├── consumer-connections.html
│       ├── consumer-profile.html
│       ├── consumer-support.html
│       ├── js/                   # Page-specific JS modules
│       └── css/styles.css
│
├── erd diagram.jpg               # Entity-Relationship Diagram
├── 39_Task_1.pdf                 # Task 1 report: scope & requirements
├── 39_Task_2_final.pdf           # Task 2 report: conceptual & relational design
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL 14+
- A terminal / pgAdmin

### 1. Set up the database

Run the SQL files in order:

```bash
psql -U postgres -d your_db_name -f sql/01_schema.sql
psql -U postgres -d your_db_name -f sql/02_seed_data.sql
psql -U postgres -d your_db_name -f sql/03_triggers.sql
psql -U postgres -d your_db_name -f sql/06_helpdesk_schema.sql
psql -U postgres -d your_db_name -f sql/07_migrations_auth.sql
psql -U postgres -d your_db_name -f sql/08_migrations_security.sql
psql -U postgres -d your_db_name -f sql/09_migrations_fk_patch.sql
psql -U postgres -d your_db_name -f sql/10_migrations_bill_patch.sql
```

Files `04_queries.sql` and `05_transactions.sql` are for reference/demo — don't run them as setup scripts.

### 2. Configure the backend

```bash
cd gridmind/Backend
cp .env.example .env
# Edit .env with your PostgreSQL credentials
```

### 3. Install dependencies and run

```bash
cd gridmind/Backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS

pip install -r requirements.txt
python app.py
```

The Flask server starts at `http://127.0.0.1:5000`.

### 4. Open the frontend

Open `gridmind/Frontend/index.html` directly in a browser, or serve it with any static file server.

### Default credentials

| Role | Username | Password | Extra |
|---|---|---|---|
| Admin | `admin` | `Admin@123` | — |
| Consumer | `aditri` | `User@123` | Consumer ID required at login |

---

## SQL Files Reference

| File | Purpose |
|---|---|
| `01_schema.sql` | Full DDL — drop + recreate all tables, sequences, indexes, constraints |
| `02_seed_data.sql` | Seed data — 5 grids, 10 areas, 15 consumers, connections, readings, bills |
| `03_triggers.sql` | `trg_validate_reading_continuity` + `trg_generate_bill` (telescopic) |
| `04_queries.sql` | 15 analytical queries used by the admin dashboard and analytics page |
| `05_transactions.sql` | 6 transaction demos: commit, rollback, savepoint, deadlock, isolation levels |
| `06_helpdesk_schema.sql` | `support_ticket` + `ticket_reply` tables with sample data |
| `07_migrations_auth.sql` | Adds `email`, `reset_token`, `token_expiry` to auth tables |
| `08_migrations_security.sql` | Adds `failed_attempts`, `locked_until`, creates `login_logs` |
| `09_migrations_fk_patch.sql` | Fixes cascade rules; bills kept on consumer/connection delete (SET NULL) |
| `10_migrations_bill_patch.sql` | Adds `payment_method`; fixes bill due date to 15th of next month |

---

## API Endpoints

### Auth
| Method | Route | Description |
|---|---|---|
| POST | `/api/login` | Login for admin or consumer |
| POST | `/api/admin/change-password` | Change admin password |
| POST | `/api/consumer/change-password` | Change consumer password |
| POST | `/api/forgot-password` | Request password reset token |
| POST | `/api/reset-password` | Submit new password with token |
| POST | `/api/signup` | Register new consumer |

### Admin — Core Data
| Method | Route | Description |
|---|---|---|
| GET | `/api/grids` | List all power grids |
| POST | `/api/grids` | Add a grid |
| PUT | `/api/grids/<id>` | Update a grid |
| DELETE | `/api/grids/<id>` | Delete a grid |
| GET | `/api/areas` | List all distribution areas |
| POST | `/api/areas` | Add an area |
| PUT | `/api/areas/<id>` | Update an area |
| DELETE | `/api/areas/<id>` | Delete an area |
| GET | `/api/consumers` | List all consumers |
| POST | `/api/consumers` | Add a consumer |
| PUT | `/api/consumers/<id>` | Update a consumer |
| DELETE | `/api/consumers/<id>` | Delete a consumer |
| GET | `/api/connections` | List all connections |
| POST | `/api/connections` | Add a connection |
| PUT | `/api/connections/<id>` | Update a connection |
| DELETE | `/api/connections/<id>` | Delete a connection |

### Meter Readings & Bills
| Method | Route | Description |
|---|---|---|
| GET | `/api/readings` | List all readings |
| POST | `/api/readings` | Add reading (auto-generates bill via trigger) |
| GET | `/api/bills` | List all bills |
| POST | `/api/bills/<id>/pay` | Mark a bill as paid |

### Analytics & Dashboard
| Method | Route | Description |
|---|---|---|
| GET | `/api/dashboard/stats` | Admin dashboard summary counts |
| GET | `/api/analytics/consumption` | Area-wise consumption totals |
| GET | `/api/analytics/loss` | Power loss detection per area per month |

### Consumer Portal
| Method | Route | Description |
|---|---|---|
| GET | `/api/consumer/<id>/dashboard` | Consumer dashboard summary |
| GET | `/api/consumer/<id>/bills` | Consumer's bill history |
| GET | `/api/consumer/<id>/readings` | Consumer's reading history |
| GET | `/api/consumer/<id>/connections` | Consumer's connections |
| GET/PUT | `/api/consumer/<id>/profile` | View / update consumer profile |

### Support Tickets
| Method | Route | Description |
|---|---|---|
| GET | `/api/support/tickets` | All tickets (admin) |
| POST | `/api/support/tickets` | Create a ticket (consumer) |
| GET | `/api/support/tickets/<id>` | Get ticket + replies |
| POST | `/api/support/tickets/<id>/reply` | Reply to a ticket |
| PUT | `/api/support/tickets/<id>/status` | Update ticket status (admin) |

---

## Task Progress

| Task | Description | Status |
|---|---|---|
| 1 | Business scope & requirements | Done |
| 2 | Conceptual & relational design (ERD) | Done |
| 3 | Schema, constraints, indexes & seed data | Done |
| 4 | Analytical SQL queries (15 queries) | Done |
| 5 | Triggers & automated business logic | Done |
| 6 | Transactions & concurrency handling | Done |
| — | Flask REST API backend | Done |
| — | Full HTML/JS frontend (admin + consumer portals) | Done |
