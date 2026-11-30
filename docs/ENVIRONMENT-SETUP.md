# ENVIRONMENT SETUP

**Project:** FamilyHub  
**Milestone:** Week 2 - Day 1  
**Document Version:** 1.0  
**Date:** 30 November 2026  
**Status:** Environment Verification Completed

---

## 1. Overview

Dokumen ini mencatat hasil pemeriksaan dan persiapan lingkungan pengembangan lokal FamilyHub sebelum proses inisialisasi aplikasi Laravel.

Lingkungan pengembangan menggunakan Windows dan Laragon sebagai local development environment.

## 2. Development Environment

| Component | Version | Status |
|---|---|---|
| Operating System | Windows 11 | Available |
| Local Development | Laragon | Available |
| PHP | 8.4.14 | Verified |
| Composer | 2.11.3 | Verified |
| Node.js | 22.19.0 | Verified |
| npm | 10.9.3 | Verified |
| Git | 2.51.0 | Verified |
| Apache | 2.4.54 | Running |
| MySQL Server | 8.0.30 | Running |
| MySQL CLI | 8.0.30 | Verified |

## 3. PHP Configuration

PHP executable:

`D:\laragon\bin\php\php-8.4.14-Win32-vs17-x64\php.exe`

PHP version: 8.4.14

Required PHP extensions verified:

- ctype
- curl
- dom
- fileinfo
- mbstring
- openssl
- PDO
- pdo_mysql
- tokenizer
- XML
- zip

The required database connectivity extension `pdo_mysql` is available.

## 4. Composer Configuration

Composer version: 2.11.3

Composer executable successfully updated using Administrator privileges.

Composer diagnostic results:

- Composer version check: OK
- Security vulnerability check: OK
- Platform settings: OK
- Git settings: OK
- Packagist HTTP connectivity: OK
- Packagist HTTPS connectivity: OK
- GitHub rate limit: OK
- Disk space: OK

Additional note:

The PHP zip extension is available. However, standalone unzip and 7-Zip executables were not detected during the diagnostic check.

## 5. JavaScript Environment

Node.js version: 22.19.0

npm version: 10.9.3

Node.js and npm are available for frontend dependency management and asset compilation.

## 6. Database Environment

Database engine: MySQL Community Server

MySQL version: 8.0.30

MySQL CLI verification:

`mysql --version`

Result: MySQL 8.0.30 successfully detected through Laragon Terminal.

MySQL service was confirmed running through Laragon.

## 7. Web Server Environment

Web server: Apache 2.4.54

Local development environment: Laragon

Apache and MySQL services were confirmed running.

## 8. Version Control

Git version: 2.51.0

Repository:

`https://github.com/novaskyy224-ux/family-hub`

Local project directory:

`D:\laragon\www\Family_Hub`

Default branch: main

## 9. Planned Application Technology

The planned application stack is:

- Backend: Laravel 13
- Programming Language: PHP 8.4
- Database: MySQL 8.0
- Frontend: Laravel Blade
- CSS Framework: Tailwind CSS
- JavaScript: Alpine.js
- ORM: Eloquent
- Version Control: Git and GitHub

Laravel 13 is selected as the target framework because its PHP requirements are compatible with the installed PHP 8.4 environment.

The actual framework installation and dependency compatibility will be verified during project initialization.

## 10. Environment Issues and Notes

The following observations were recorded:

1. Composer initially required Administrator privileges for self-update. The update was completed successfully.
2. MySQL CLI was not available in the initial PowerShell session but was successfully detected through Laragon Terminal.
3. Composer diagnostic did not detect standalone unzip or 7-Zip executables. The PHP zip extension is available.
4. No blocking environment issue remains for proceeding to Laravel initialization.

## 11. Conclusion

The local development environment for FamilyHub has passed the primary verification checks.

PHP, Composer, Node.js, npm, Git, Apache, and MySQL are available.

The environment is ready to proceed to the next development milestone: Laravel project initialization.

---

**Document Status:** Completed  
**Milestone:** Week 2 - Day 1  
**Next Milestone:** Week 2 - Day 2 — Laravel Project Initialization