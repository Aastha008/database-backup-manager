# Database Backup Manager

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)

> Automated, client-side encrypted, and policy-driven backup infrastructure for SQLite, PostgreSQL, and MySQL databases.

---

## 1. Problem Statement & Target Audience

### Problem Statement
Managing enterprise database backups using manual dumps and ad-hoc shell scripts frequently introduces silent execution failures, unencrypted data payloads resting on unprotected disks, and unmonitored disk exhaustion caused by stale historical archives. Traditional setups lack verifiable integrity checks, automated rotation strategies, and unified single-command restoration workflows.

### Target Audience
* **Site Reliability Engineers (SREs) & DevOps Engineers**: Operators seeking a reliable, automated daemon for multi-database backup rotation with zero-trust encryption.
* **Database Reliability Engineers (DBREs)**: Administrators needing standardized snapshot generation, policy-based retention (GFS), and atomic single-command recovery.
* **Backend Developers**: Teams managing localized SQLite, PostgreSQL, or MySQL database instances who require local or remote backup pipelines without complex enterprise overhead.

---

## 2. Key Features

* **Multi-Database Engine Support**: Streaming database dumps for SQLite, PostgreSQL (`pg_dump`), and MySQL (`mysqldump`) without writing intermediary temporary files to disk.
* **Streamed Compression & AES-256-GCM Encryption**: Real-time pipeline compression (`zstd` or `gzip`) paired with authenticated client-side payload encryption (`cryptography` AES-256-GCM).
* **Grandfather-Father-Son (GFS) Retention Policy**: Automated pruning engine enforcing configurable daily, weekly, and monthly snapshot rotation rules to prevent disk exhaustion.
* **Rich CLI & Verification Engine**: Interactive terminal UI powered by Typer and Rich featuring dry-run capabilities, integrity verification checks, and single-command restoration routines.
* **Integrated API & Background Daemon**: Lightweight HTTP management endpoints (`src/api.py`) and continuous background scheduling for production deployments.

---

## 3. Architecture & System Design

```
+-----------------------------------------------------------------------------------+
|                            DATABASE BACKUP MANAGER                                |
+-----------------------------------------------------------------------------------+
                                          |
 1. EXTRACTION                            v
+-----------------------------------------------------------------------------------+
|  Database Adapters (src/adapters.py)                                             |
|  [ SQLite Streaming ]    [ PostgreSQL (pg_dump) ]    [ MySQL (mysqldump) ]          |
+-----------------------------------------------------------------------------------+
                                          | (Stdio Stream)
 2. PIPELINE PROCESSING                   v
+-----------------------------------------------------------------------------------+
|  Core Pipeline (src/core.py)                                                       |
|  +------------------------+      +----------------------------------------------+ |
|  | Stream Compression     | ---> | Client-Side Encryption                       | |
|  | (Zstandard / Gzip)     |      | (AES-256-GCM via Cryptography)              | |
|  +------------------------+      +----------------------------------------------+ |
+-----------------------------------------------------------------------------------+
                                          | (Encrypted Archive Payload)
 3. CATALOG & ROTATION                    v
+-----------------------------------------------------------------------------------+
|  Retention & Storage Catalog (src/models.py & src/core.py)                        |
|  +------------------------+      +----------------------------------------------+ |
|  | GFS Pruning Engine     | ---> | Storage Target & Manifest Metadata Catalog   | |
|  | (Daily/Weekly/Monthly) |      | (JSON Manifest + Encrypted File Storage)     | |
|  +------------------------+      +----------------------------------------------+ |
+-----------------------------------------------------------------------------------+
                                          |
 4. CONTROL INTERFACES                    v
+-----------------------------------------------------------------------------------+
|  Control Plane                                                                    |
|  [ CLI Interface (Typer/Rich) ]         [ REST API Server (src/api.py) ]          |
+-----------------------------------------------------------------------------------+
```

### Module Responsibilities

| Module | Responsibility |
| :--- | :--- |
| `src/models.py` | Pydantic schemas defining backup configurations, database targets, retention policies, and manifest structures. |
| `src/core.py` | Core pipeline handling stream compression, AES-256-GCM cipher execution, GFS rotation algorithms, and manifest catalog management. |
| `src/api.py` | HTTP REST endpoints providing status telemetry, manually triggered backups, and verification responses. |
| `src/main.py` | Command-line interface entrypoint handling CLI verbs (run, verify, prune, restore) and daemon loop orchestration. |

---

## 4. Technology Stack

* **Language**: Python 3.10+
* **CLI Framework**: Typer, Rich
* **Data Validation & Schemas**: Pydantic v2
* **Security & Cryptography**: `cryptography` (AES-256-GCM)
* **Compression Protocols**: `zstandard`, `gzip`
* **API Framework**: FastAPI / Starlette (via `src/api.py`)
* **Testing Suite**: `pytest`, `pytest-cov`

---

## 5. Installation & Virtual Environment Setup

### Prerequisites
* Python 3.10 or higher
* Database CLI client tools installed on system path (optional, depending on engine target): `sqlite3`, `pg_dump`/`pg_restore`, `mysqldump`/`mysql`.

### Setup Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-org/database-backup-manager.git
   cd database-backup-manager
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## 6. Environment Variables Configuration

Create a `.env` file in the root of the project directory based on the template below:

```bash
cp .env.example .env
```

### `.env` File Example

```ini
# Core Backup Configuration
BACKUP_STORAGE_PATH=/var/backups/db_manager
ENCRYPTION_KEY=super-secret-32-byte-base64-key-here=
COMPRESSION_ALGORITHM=zstd

# Target Database Settings
DB_ENGINE=postgresql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=production_db
DB_USER=backup_user
DB_PASSWORD=secure_password

# GFS Retention Policy Configuration
RETENTION_DAILY=7
RETENTION_WEEKLY=4
RETENTION_MONTHLY=12

# API Server Settings
API_HOST=0.0.0.0
API_PORT=8000
```

---

## 7. Usage: CLI & API

### CLI Commands (`src/main.py`)

#### 1. Execute an Automated Backup
Run a single database backup pipeline using the configured environment parameters:
```bash
python -m src.main backup run --engine postgresql --db-name production_db
```

#### 2. Run Backup Simulation (Dry-Run)
Validate configuration and stream parameters without writing files or modifying database state:
```bash
python -m src.main backup run --dry-run
```

#### 3. Verify Archives and Metadata Catalog
Check payload hash integrity and test decryption keys across saved manifests:
```bash
python -m src.main backup verify --manifest-id manifest_20231024_0800.json
```

#### 4. Run Retention Policy Pruning
Prune expired backups according to the active Grandfather-Father-Son (GFS) configuration:
```bash
python -m src.main backup prune --dry-run
python -m src.main backup prune --force
```

#### 5. Single-Command Database Restore
Restore an encrypted snapshot directly back to a destination database engine:
```bash
python -m src.main restore --manifest-id manifest_20231024_0800.json --target-db restored_production_db
```

---

### REST API Endpoints (`src/api.py`)

To launch the HTTP monitoring and execution server:
```bash
python -m src.main daemon --port 8000
```

#### `POST /api/v1/backups/trigger`
Triggers an immediate backup routine.

* **Response (202 Accepted)**:
  ```json
  {
    "status": "queued",
    "job_id": "job_984123a1ef",
    "timestamp": "2023-10-24T12:00:00Z"
  }
  ```

#### `GET /api/v1/backups/status`
Returns the status of the backup manager daemon and storage utilization.

* **Response (200 OK)**:
  ```json
  {
    "status": "healthy",
    "storage_used_bytes": 452984120,
    "total_manifests": 23,
    "last_backup_timestamp": "2023-10-24T04:00:00Z"
  }
  ```

#### `GET /api/v1/backups/manifests`
Retrieves a list of all recorded database backup snapshots.

* **Response (200 OK)**:
  ```json
  [
    {
      "manifest_id": "manifest_20231024_0800.json",
      "engine": "postgresql",
      "db_name": "production_db",
      "compression": "zstd",
      "encrypted": true,
      "size_bytes": 1948576,
      "created_at": "2023-10-24T08:00:00Z"
    }
  ]
  ```

---

## 8. Automated Testing Instructions

The project uses `pytest` for unit and integration testing.

### Run Full Test Suite
```bash
pytest
```

### Run Tests with Verbose Output
```bash
pytest -v
```

### Run Specific Test Modules
```bash
# Core pipeline logic tests (Encryption, Compression, GFS Pruning)
pytest tests/test_core.py

# API Endpoint tests
pytest tests/test_api.py
```

### Run Code Coverage Reporting
```bash
pytest --cov=src --cov-report=term-missing
```

---

## 9. Project Structure Tree

```
database-backup-manager/
│
├── .env.example          # Sample environment configuration template
├── .gitignore             # Git exclusion rules
├── requirements.txt       # Project Python dependencies
│
├── src/                   # Source application codebase
│   ├── __init__.py        # Package initialization
│   ├── models.py          # Pydantic schemas & metadata manifest models
│   ├── core.py            # Stream compression, AES-256 encryption & GFS logic
│   ├── api.py             # REST API server endpoints & request handlers
│   └── main.py            # Typer CLI application entrypoint & daemon loop
│
└── tests/                 # Automated test suite
    ├── __init__.py        # Test package initialization
    ├── test_core.py       # Core logic unit tests
    └── test_api.py        # API endpoint integration tests
```

---

## 10. Roadmap & Future Enhancements

- [ ] **Cloud Storage Targets**: Direct streaming integration with AWS S3, Google Cloud Storage, and Azure Blob Storage.
- [ ] **Automated Alerts**: Webhook integrations for Slack, Discord, PagerDuty, and email notifications on backup failure.
- [ ] **Differential & Incremental Backups**: Binary log streaming for MySQL and WAL archiving support for PostgreSQL.
- [ ] **Web Dashboard**: Modern web interface for visual schedule management, storage analytics, and one-click restores.

---

## 11. License

This project is open-source software licensed under the **MIT License**. See below for details:

```text
MIT License

Copyright (c) 2024 Daily Project Factory

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.