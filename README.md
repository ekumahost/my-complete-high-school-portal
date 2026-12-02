# HISP Cloud School Portal

> A complete, cloud-based school management system for secondary schools, nursery schools and creches.

![Version](https://img.shields.io/badge/free%20version-2.1.8-blue) ![Latest](https://img.shields.io/badge/latest-v4.5-green) ![PHP](https://img.shields.io/badge/PHP-7.3%2B%20%7C%208-777bb4) ![Database](https://img.shields.io/badge/database-MySQL-orange)

---

## 📢 Coming Soon: HISP 2027 Stable Release

The **HISP 2027** stable version is coming soon. Planned for this release:

- **AI improvements:** smarter, AI-assisted tools across the portal.
- **Security fixes:** a full round of security hardening and patches.
- **Stability:** a production-ready release built on everything learned from v4.5.

Watch this repository or visit [hisp.kastechnet.com](https://hisp.kastechnet.com) for announcements.

---

## Table of Contents

- [About](#about)
- [Key Features](#key-features)
- [Technology](#technology)
- [Requirements](#requirements)
- [Installation](#installation)
- [Default Logins](#default-logins)
- [Upgrading to the Latest Patches](#upgrading-to-the-latest-patches)
- [Version History](#version-history)
- [Support](#support)
- [License and Attribution](#license-and-attribution)
- [Authors](#authors)

---

## About

HISP (High School Portal) puts your whole school in the cloud. It has more than 50 features covering every part of a school, from admission to graduation, and it is **UBEB compliant**.

HISP supports schools with **multiple campuses or locations**. Students across different branches or states can all be managed from a single portal.

## Key Features

| Area | Features |
|------|----------|
| **Admissions** | Online admission, admission scratch cards, prospective student management |
| **Academics** | Results, examinations, CBT (computer-based testing), attendance, graduation |
| **Finance** | Online payments and fee management |
| **User roles** | Admins, principals, teachers/staff, students, parents and health attendants, each with their own dashboard |
| **Multi-campus** | Manage several school locations from one installation |
| **Premium** | CCTV integration, parent tracking of students |

See the full feature list at [hisp.kastechnet.com/features](https://hisp.kastechnet.com/features).

## Technology

- **Language:** Raw PHP (no framework)
- **Database:** MySQL
- **Web server:** Apache (tested)

## Requirements

- PHP 7.3.7 or later (tested on PHP 7.3.7; built for PHP 8)
- MySQL
- Apache web server with `.htaccess` support
- **ionCube Loader** enabled on the server
- SMTP account for outgoing email

## Installation

Follow these steps in order.

1. **Create the database.** Create a MySQL database and import one of:
   - `TOOLS/dummy.sql` for a demo setup with sample data, or
   - `TOOLS/fresh_install.sql` for a clean production install.
2. **Database configuration.** Edit `php.files/classes/pdoDB.php` with your database credentials.
3. **Portal URL.** Edit `php.files/classes/private-config.php` and set your portal URL.
4. **Admin configuration.** Edit `control/includes/configuration.php` with your database credentials and any other settings in the config files.
5. **JavaScript configuration.** Edit `myjs/feccukcontroller.js` and set `server_root_dir` to your portal URL.
6. **Directory index.** Set `home.php` as the directory index on your web server. This is already set in `.htaccess`, so you only need to do it if that file is missing.
7. **Live chat.** Edit `home.php` to add your own Tawk.to script.
8. **Database fix.** Run the SQL in `TOOLS/sql_fix.txt` against your database.
9. **Email.** Set your SMTP details and the security alert email address in `php.files/classes/mailing_list.php`.
10. **Enable email sending.** Comment out `$send_mail = true` in the following files. It was used to bypass email sending during development.

    | File | Line |
    |------|------|
    | `staff/register/staff_register_script.php` | 117 |
    | `student/register/student_register_script.php` | 162 |
    | `parents/register/parent_register_script.php` | 80 |

When you are done, open your portal and go to `https://your-portal-url.com/control` to sign in as admin.

## Default Logins

### Fresh install

| Role | URL | Username | Password |
|------|-----|----------|----------|
| Admin | `{PORTAL_URL}/control` | `admin` | `cejine` |

Signing in for the first time opens the **Install list**. Complete those tasks before using the portal.

### Demo data

If you imported `dummy.sql`, these accounts are available:

| Role | URL | Username | Password |
|------|-----|----------|----------|
| Staff | `{PORTAL_URL}` | `staff` | `open` |
| Student | `{PORTAL_URL}` | `student` | `open` |
| Parent | `{PORTAL_URL}` | `parent` | `open` |
| Admin | `{PORTAL_URL}/control` | `admin` | `open` |

> **Note:** The demo data may contain some inconsistencies. A fresh install does not have this issue. Remove the sample records before going live.

> ⚠️ **Security:** Change all default passwords before going live. If you lose the admin password, you can reset it in the `web_users` table. Passwords in this version are stored as MD5 hashes.

## Upgrading to the Latest Patches

If you are running the free version, update the following files from this repository to fix the switch-forward issues and apply the latest security patches:

1. `php.files/classes/kas-framework.php`
2. `php.files/classes/encoder.php`
3. `control/cpanel/switch_session.php`
4. `control/cpanel/installer.php`
5. `control/cpanel/fancyadmin/*` (all files in this folder)

## Version History

| Version | Status | Notes |
|---------|--------|-------|
| **2027** | 🔜 Coming soon | Stable release with AI improvements and security fixes |
| **v4.5** | Released 20 July 2025 | Commercial version. Contact Kastech Network Limited or visit [hisp.kastechnet.com/v4](https://hisp.kastechnet.com/v4) |
| **2.1.8** | Current free version | This repository |

A demo of v4.5 is available on request.

## Support

For help and questions, contact the team through [hisp.kastechnet.com](https://hisp.kastechnet.com).

Before reaching out, please check the code and configuration files first. The portal is designed to be simple to set up, and most issues can be solved by reviewing the installation steps above.

## License and Attribution

This project includes a **"Powered by"** credit. Please do not remove it or replace it with your own name. If you would like to use the portal without the credit, contact the authors first.

## Authors

- **Okokoh** — [ekumaly.com](http://ekumaly.com)
- **Kelvin** — [kelvin.ugbana.com](https://kelvin.ugbana.com)

HISP was first built by the authors while learning programming in school, and has grown into a full school management platform maintained by **Kastech Network Limited**.
