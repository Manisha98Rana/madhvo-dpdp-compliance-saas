# Madhvo â€” DPDP Compliance Management SaaS

Multi-tenant compliance management platform designed for **Indian schools, colleges, universities, and educational groups** to manage operational compliance with the **Digital Personal Data Protection (DPDP) Act, 2023 (India)**.

---

## Features & Modules

- **Multi-Tenancy & Strict Data Isolation**
  - Institution-scoped campuses, departments, users, and compliance records
  - Query-level, middleware-level, and API-level tenant enforcement
  - Multi-institution user switching with cross-tenant access protection
- **Authentication, RBAC & Security**
  - Registration, email verification, login/logout, and password reset workflows
  - Role-based access control (`SUPER_ADMIN`, `CONSULTANT`, `INSTITUTION_ADMIN`, `DEPARTMENT_USER`, `AUDITOR`) with granular database-driven permissions
  - CSRF protection, login rate limiting, secure session cookies, server-side input validation, and security headers
- **Consent Management**
  - Consent purposes, requirements, records, evidence, history, withdrawals, dashboard analytics, and scheduled consent expiry processing (`cron/process_consent_expiry.php`)
- **Personal Data Inventory & Mapping**
  - Data assets, data categories, data sources, data locations, data recipients, processing activities, retention tracking, and data mapping
- **Data Principal Rights (DPR) Management**
  - Request intake, identity verification, SLA tracking, request types, response templates, and resolution workflows
- **Incident & Breach Management**
  - Incident reporting, severity classification, incident types, playbooks, containment actions, CAPA actions, evidence tracking, and closure workflows
- **Audit Trail & Notifications**
  - Immutable audit log tracking actor, institution context, entity, IP address, timestamps, and state diffs
- **Public Marketing & Blog Portal**
  - Public website pages, legal advisory lead capture, inquiry handling, and admin-managed blog with SEO settings

---

## Tech Stack

- **Backend:** Custom modular PSR-4 OOP PHP (PDO with prepared statements)
- **Database:** MySQL 8+ / MariaDB 10.4+ (`utf8mb4`)
- **Frontend:** Server-rendered PHP views, Bootstrap 5, Bootstrap Icons
- **Web Server:** Apache (XAMPP / VirtualHost with `.htaccess` routing)

---

## Directory Structure

```text
madhvo-test/
â”œâ”€â”€ app/            # Controllers, Core framework, Helpers, Middleware, Models, Services
â”œâ”€â”€ bin/            # CLI scripts (migrations, seeders, test runner, utilities)
â”œâ”€â”€ bootstrap/      # Application bootstrap
â”œâ”€â”€ config/         # App and database configuration
â”œâ”€â”€ cron/           # Scheduled jobs (e.g., consent expiry processing)
â”œâ”€â”€ database/       # SQL migrations and seeders
â”œâ”€â”€ docs/           # Architecture, setup, API, and module documentation
â”œâ”€â”€ public/         # Public web entry point and static assets
â”œâ”€â”€ routes/         # Web and API route definitions
â”œâ”€â”€ storage/        # Logs and uploaded runtime files (gitignored)
â”œâ”€â”€ tests/          # Automated security and functional test suites
â”œâ”€â”€ uploads/        # Brand and UI media assets
â”œâ”€â”€ views/          # Public, auth, admin, institution, and tenant views
â”œâ”€â”€ .env.example    # Environment configuration template
â””â”€â”€ .htaccess       # Apache subfolder routing to /public
```

---

## Local Setup (XAMPP / Apache)

1. **Clone the repository** into your web root (e.g. `d:\xamp\htdocs\madhvo-test`):
   ```bash
   git clone https://github.com/Manisha98Rana/madhvo-test.git
   cd madhvo-test
   ```

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and update your database and app settings:
   ```bash
   cp .env.example .env
   ```
   Key defaults in `.env`:
   - `APP_URL=http://localhost/madhvo-test/public`
   - `DB_DATABASE=madhvo_saas`
   - `DB_USERNAME=root`
   - `DB_PASSWORD=`
   - `MAIL_DRIVER=log` *(logs emails to `storage/logs/mail.log` in development; configure SMTP for production)*

3. **Create the MySQL database:**
   Create an empty database named `madhvo_saas` (utf8mb4) in MySQL/phpMyAdmin.

4. **Run database migrations and seeders:**
   ```bash
   php bin/migrate.php
   php bin/seed.php
   ```

5. **Open in browser:**
   - Local XAMPP subfolder: `http://localhost/madhvo-test/`
   - Production: configure your Apache/Nginx VirtualHost document root directly to `/public`.

---

## Running Tests

Execute the automated CLI test suite (authentication, multi-tenant isolation, RBAC, CSRF, rate limiting, and API scoping):

```bash
php bin/run-tests.php
```

---

## Scheduled Jobs (Cron)

To process expiring consents automatically, schedule:

```bash
php cron/process_consent_expiry.php
```

---

## Documentation

Additional documentation is available in the repository:
- [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) â€” Phase progress, acceptance criteria, and test results
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) â€” System architecture overview
- [docs/SETUP.md](docs/SETUP.md) â€” Detailed setup instructions
- [docs/API.md](docs/API.md) â€” REST API documentation
- [docs/phase-6-breach-incident-management.md](docs/phase-6-breach-incident-management.md) â€” Breach & incident management specification
